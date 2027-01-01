# Proposal: GitKV: a versioned key-value store with secondary indexes, built on Git's object model

| | |
|---|---|
| **Status** | Draft / Request for comments |
| **Date** | 2027-01-01 |
| **Scope** | Storage engine design: data layout, indexing, versioning, API |

> New to Git internals? Start with
> [GitKV explained like you're five](eli5-how-gitkv-stores-your-data.md).

---

## 1. Summary

Git is already a **content-addressed, immutable, versioned database**. Each commit
points to a Merkle tree, and two versions can be compared in time proportional to
*what changed*, not to the size of the data. The comparison skips every subtree whose
hash is the same in both versions.

This proposal describes **GitKV**, a storage service that:

1. Stores **key → value** records, **JSON documents** and **tables** (§4.1–4.2) as Git
   blobs inside a structured tree layout.
2. Keeps **secondary indexes** on typed values (`int64`, `float64`, and later
   strings, timestamps and composite keys) as **additional Git trees in the same
   commit**. Data and indexes are then versioned together, atomically.
3. Uses Git's tree diff to answer **"what changed between version A and B"**
   quickly. This works for the primary data and also *inside an index range*
   ("which records moved into `price ∈ [10, 20)` since yesterday?").
4. Avoids the compression and offset-shift problems of committing a database file
   (e.g. `sqlite.db`) into Git (§2.1).
5. Can be **queried directly on a hosted Git service** (GitHub, GitLab, Gitea, …)
   without running a server of your own (§8.1).
6. Supports **tags and branches** of the whole database, with index-aware merges (§6.4).
7. Stays a **plain Git repository**. You can `git clone`, `git log`, `git show`,
   replicate with `push`/`fetch`, and audit it with standard tooling.

The central idea: **a Git tree is a sorted, persistent, hash-addressed map.** If we
encode index values so that *byte order equals numeric order*, a nested tree becomes
a versioned radix tree (trie) that supports range scans and cheap snapshots, and can
be diffed.

---

## 2. Motivation

| Need | Typical solution | Pain |
|---|---|---|
| Point-in-time reads ("state as of v123") | MVCC DB, temporal tables | Retention is limited; old snapshots are expensive |
| Audit trail / who changed what | Change-data-capture, separate audit log | Log and data can drift apart |
| Fast diff between two versions | Full scan + compare | O(N) cost |
| Branch / experiment on data | Copy the database | O(N) storage and time |
| Replication / offline sync | Custom protocols | Complex |
| Range query by value | Secondary index | Not versioned with the data |

Git already solves the first five. The missing piece is **queries by value**. GitKV
adds that piece with indexes that are *themselves Git trees*, so they get snapshots,
diffs, branches and replication for free.

### Non-goals

- Competing with OLTP databases on write throughput (see §10).
- A general SQL engine. GitKV offers get/put/delete, range scans on indexes, and
  diffs/history. A query layer can be built on top later.
- Storing large binary objects (use Git LFS or external blob storage plus pointers).

### 2.1 Why not just commit `sqlite.db` (or any database file) to Git?

The obvious shortcut is to keep a regular embedded database (SQLite, LevelDB/RocksDB
SSTs, a DuckDB file, …) and commit its file after every change. Git handles this badly.
Git's object model only pays off when the *logical* change maps to a small *physical*
change, and database files break that mapping in two ways:

1. **Already-compressed data defeats Git's compression.** Every Git object is
   zlib-compressed, and packfiles additionally store objects as *deltas* against similar
   objects. If the database file (or its pages) is already compressed (RocksDB/LevelDB
   blocks with Snappy/LZ4/Zstd, DuckDB and Parquet column chunks, encrypted SQLCipher
   pages), then:
   - zlib over compressed bytes gains almost nothing, and costs CPU on every write
     and read;
   - one logical change perturbs every compressed byte after it in that block, so two
     versions look like unrelated random data and **delta compression finds nothing to
     reuse**. Each version costs close to the full size of every touched block.

2. **Data moves between offsets, and the moves are not clean.** Uncompressed formats
   such as SQLite have a different problem. A single `INSERT`/`UPDATE` can trigger a
   B-tree page split or rebalance, freelist reuse, overflow-page changes, or a
   `VACUUM`/auto-vacuum that renumbers pages. Row bytes shift to new offsets and new
   pages. Git's delta encoder can copy blocks from any offset in the base object, so a
   *pure* move would delta reasonably well. In a database file, though, moved content
   is interleaved with rewritten page headers, cell-pointer arrays, child page numbers
   and checksums, so the reusable runs are short and fragmented. On top of that:
   - Deltas are only computed when Git repacks, and only within a limited search
     window (`pack.window`, `pack.depth`). Until then, **every commit stores the entire
     file** as a new loose object.
   - Files above `core.bigFileThreshold` (512 MiB by default) are **never
     delta-compressed at all**, so each commit of a large database stores a full copy.
   - Repacking large, similar binaries is memory- and CPU-hungry (delta search over
     huge windows).

Beyond compression, a committed database file gives up the features this proposal is
after:

| | `sqlite.db` committed to Git | GitKV |
|---|---|---|
| Unit Git sees | One opaque multi-MB/GB blob | Many small blobs and trees, one per record / index bucket |
| Cost of changing 1 row | Whole new file object (until repacked, then an uncertain delta) | 1 blob + O(depth) small trees, exact |
| Dedup across versions | Only what the delta search happens to find | Exact, by content hash, for every unchanged record and subtree |
| `diff(v1, v2)` | Binary diff of the file: no row-level meaning; needs both DBs opened and compared in full | Pruned tree diff: O(changes), yields changed keys |
| Point-in-time read | Check out / extract the whole file, then open it | Walk the tree at that commit; no extraction |
| Merge two branches | Impossible without DB-specific tools (binary conflict) | Per-key three-way merge, indexes recomputed |
| Secondary indexes versioned | Yes, but buried inside the same blob | Yes, as first-class diffable trees |
| Inspect with plain Git | No (`git show` prints binary) | Yes (`git ls-tree`, `git show` a record) |

GitKV avoids both compression problems by design:

- **Records are stored uncompressed at the application layer** (JSON/MessagePack/CBOR),
  so Git's zlib and delta compression work on bytes they can actually compress. Value
  encoding must be deterministic (canonical key order, no embedded timestamps) so
  identical records dedup to the same blob.
- **There are no offsets.** The location of a record is its *name* in a tree, not a
  byte position in a file. An insert never shifts other records; a split moves entries
  between small tree objects whose unchanged children keep their hashes.
- **Granularity is chosen, not inherited.** Each blob is one record and each tree is one
  bounded bucket, so the physical change is always about the size of the logical change.

---

## 3. Background: why Git's tree is a good index substrate

Git has four object types. GitKV uses three:

- **blob**: raw bytes, addressed by `hash(content)`.
- **tree**: a list of `(mode, name, object-id)` entries, **sorted by name**.
- **commit**: points to one root tree plus parent commits, author, time and message.

Properties we rely on:

1. **Structural sharing (persistence).** Changing one leaf rewrites only the trees on
   the path from that leaf to the root: O(depth) new objects. Every other subtree is
   reused by hash. A snapshot costs about the size of the change.
2. **Merkle diff with pruning.** `git diff-tree` compares two trees entry by entry and
   **skips any subtree whose object id is the same on both sides**. Diff cost is
   O(changed entries × depth), independent of the total key count.
3. **Sorted entries.** Tree entries are kept in byte order of their names. (Git adds a
   quirk: a directory compares as if its name ended in `/`. This is irrelevant when all
   sibling names have the same fixed length, which our index layout guarantees.)
4. **Deduplication.** Identical content is stored once. An index entry that points at
   the *same blob* as the primary record costs zero extra blob storage.
5. **Atomic publish.** A ref update (`refs/heads/main: old → new`) is a compare-and-swap.
   Many keys and all their index changes become visible in one step.
6. **Canonical hashes.** When the tree layout is a pure function of the data set, two
   replicas holding the same data have the **same root hash**. Diffs across branches
   and replicas are then as cheap as diffs along history.

Property 6 is the main design constraint for the index layout (§5.3).

---

## 4. Data model

```
Database  = Git repository (bare)
Branch    = independent line of versions (refs/heads/<name>)
Version   = commit id
Record    = key (bytes) → value (typed document or scalar)
Table     = named collection of records with a declared schema (§4.2)
Tag       = named immutable version (refs/tags/<name>)
Index     = (field path, type) → ordered multimap  value → {keys}
```

A value is either:

- a **scalar** (`int64`, `float64`, `string`, `bool`, `bytes`), or
- a **document** (JSON / MessagePack / CBOR map). Indexes are declared on field paths,
  e.g. `$.price` or `$.stats.score`.

Scalar records can be indexed through the pseudo-field `$` (the value itself).

### 4.1 JSON documents

A document can be stored in one of two modes, chosen per collection in the schema:

| Mode | Layout | Good for | Cost |
|---|---|---|---|
| **Whole-blob** (default) | One document = one blob: `data/48/6b/user%3A1001` | Small or medium documents that usually change together | Any edit rewrites the whole document blob |
| **Exploded** | One document = one tree, one blob per leaf field: `data/48/6b/user%3A1001/name`, `…/address/city` | Large documents where single fields change | More objects per document, but you get **field-level diffs** ("only `address.city` changed") and **field-level merges** (two branches editing different fields don't conflict) |

Documents are written in a **canonical serialization**: keys sorted, no insignificant
whitespace, numbers in shortest round-trip form. Identical documents then always hash
to the same blob and are stored once (see also §2.1).

### 4.2 Tables

A table is a named collection with a declared schema. Rows are documents keyed by the
primary key:

```
_meta/tables/orders.json        # columns, types, primary key, indexes, constraints
data/orders/3f/a2/10045         → {"customer":"c-17","id":10045,"total":99.5,"ts":...}
idx/orders/total/...            → bfb8e00000000000_10045
idx/orders/customer,ts/...      → composite index (customer, ts)
```

- **Columns** are top-level document fields. The schema declares their type,
  nullability and default value.
- **Constraints** are checked at commit time, inside the transaction:
  - primary-key and `UNIQUE` constraints, by looking up the unique index;
  - foreign keys, by looking up the referenced table's primary key.
- **Joins** are index lookups. For example, "orders of customer `c-17`" is a
  prefix scan on `idx/orders/customer,ts/`.
- **Schema changes** (adding a column or an index) are ordinary commits. The schema
  lives in the tree, so every version carries its own schema, and a diff can show
  "schema changed and 3 rows changed" together.
- **SQL:** a thin SQL layer can compile `WHERE`, `ORDER BY` and `LIMIT` into index
  range scans. This is out of scope for v1 (see Non-goals).

**Poor fit:** analytical scans (sums or `GROUP BY` over millions of rows). With one
object per row, a columnar format such as Parquet is much faster. Committing such files
to Git brings back the compression problems of §2.1.

---

## 5. Repository layout

Each commit's root tree looks like this:

```
/
├── _meta/
│   ├── schema.json          # index declarations, encoding version
│   └── stats.json           # optional: counts per index (see §5.5)
├── data/                    # primary store: key → record blob
│   ├── 3f/
│   │   └── a2/
│   │       ├── user%3A1001  → blob {"name":"Ann","age":34,"score":7.5}
│   │       └── user%3A2044  → blob {...}
│   └── 9c/...
└── idx/
    ├── age/                 # int64 index on $.age
    │   └── 80/00/00/00/00/00/00/
    │       ├── 22_user%3A1001   → same blob as data/.../user%3A1001
    │       └── 22_user%3A3310   → ...
    └── score/               # float64 index on $.score
        └── bf/f0/...
```

Keeping `schema.json` inside the tree means **index definitions are versioned with the
data**. Checking out an old commit gives you the indexes that were valid at that time.

### 5.1 Primary data tree (`data/`)

- **Key escaping.** Tree entry names cannot contain `/` or NUL, and must not be `.`,
  `..` or `.git`. Keys are percent-encoded (`%XX` for any byte outside
  `[A-Za-z0-9._-]`; `.` is also escaped at the start of a name). The encoding is
  reversible and preserves byte order.
- **Fan-out.** The path prefix comes from `H = sha256(key)`: `data/H[0]/H[1]/<escaped-key>`
  (two levels, 256 × 256 buckets). Git's own `objects/` directory uses the same scheme.
  It spreads keys evenly, keeps each tree small (~N/65536 entries), and is canonical.
  - At about 10⁸ keys, use three levels. The depth is fixed in `schema.json`, and
    changing it is an explicit migration.
- **Primary-key range scans** (e.g. `user:1000…user:2000`) are not served by `data/`,
  because hashing destroys order. Declare a `string` index on the pseudo-field `$key`
  when you need them.

### 5.2 Order-preserving value encoding

Index values are encoded to fixed-width byte strings whose **unsigned lexicographic
order equals the natural order of the values**. We then write them in lowercase hex.
Hex keeps byte order and gives tree-safe names.

**int64** flips the sign bit:

```
enc(x) = uint64(x) XOR 0x8000_0000_0000_0000     (big-endian)

   -1  → 7fffffffffffffff
    0  → 8000000000000000
   42  → 800000000000002a
```

**float64** (IEEE-754) uses the standard total-order trick:

```
b = bits(x)
enc(x) = (b has sign bit set) ? NOT b : b XOR 0x8000_0000_0000_0000

  -1.5 → 4007ffffffffffff
   0.0 → 8000000000000000
   1.5 → bff8000000000000
  +Inf → fff0000000000000
```

Rules:
- `-0.0` is canonicalized to `+0.0` before encoding, so the two zeros cannot produce
  two different entries.
- `NaN` is rejected by default (configurable: store it in a separate `idx/<f>/_nan/`
  bucket).
- Fields that mix types are handled per declared type. A value that doesn't match the
  declared type is skipped and listed in `idx/<f>/_untyped/`, so the index stays total
  and auditable.

**Later types:** `timestamp` (int64 nanoseconds), `bool` (1 byte), `string` (escaped
bytes with a `00` terminator, so prefixes sort first), and **composite** indexes
(concatenated encodings, e.g. `(country, age)`).

### 5.3 Index tree: a canonical bucketed radix trie

A fixed number of levels (for example one directory per byte) breaks down on
**skewed data**. Every small positive integer starts with `80 00 00 00 00 00 …`, so all
such entries would land in one huge bucket.

GitKV instead uses a **canonical bucketed radix trie** over the encoded value bytes:

> A node at prefix `p` is a **leaf bucket** if the number of index entries whose
> encoded value starts with `p` is ≤ `B` (default `B = 256`). Otherwise it is a
> **directory** with one child per distinct next byte, named by 2 hex characters.

This definition depends **only on the set of entries, not on insertion order**. The
tree shape is therefore canonical, and property 6 (same data ⇒ same hash) holds.

- **Leaf entry name:** `<remaining value hex>_<escaped primary key>`. Example: at path
  `idx/age/80/00/00/00/00/00/00/`, the entry `22_user%3A1001` means `age = 34`,
  `key = user:1001`.
  Several keys with the same value sort together, ordered by key.
- **Leaf entry target:** the **same blob id as the primary record**. This makes every
  index a *covering index*: a range scan returns full records without a second lookup,
  and dedup means it costs no extra blob storage.
  (Option: point to the empty blob instead, if a later "value-free" index mode wants
  to avoid coupling index trees to record contents.)
- **Split / merge:** an insert that pushes a bucket above `B` splits it into children.
  A delete that brings a directory's total down to `≤ B` collapses it back into one
  bucket. Both are local, O(B) operations.
- **Optional path compression:** a directory with a single child can store a
  multi-byte name (e.g. `800000000000`) instead of a chain of single-child directories.
  This shortens the depth for clustered data and stays canonical.

**Range scan `lo ≤ v < hi`:** encode both bounds, then walk the trie depth-first in
sorted order. Skip children whose prefix range lies entirely outside `[lo, hi)`. Stream
every child that lies entirely inside without further comparison. Compare only at the
two boundary paths. Cost: O(depth + result size).

**Alternative layout:** *Prolly trees* (hash-chosen chunk boundaries, as used by
Dolt/Noms) are also canonical, and they balance by entry count rather than by value
bytes. They can be encoded as plain Git trees too. §5.7 describes that layout and
compares it with this one. The bucketed radix trie is simpler and is the starting point.

### 5.4 Keeping indexes consistent

Indexes are **derived data**, updated in the same commit as the records:

```
put(key, newValue):
    old = get(key)                             # O(depth) read from data/
    write blob(newValue)
    set data/<fanout>/<key> → blob
    for each index f in schema:
        if old has f:    remove idx/f/<enc(old.f)>_<key>
        if new has f:    insert idx/f/<enc(new.f)>_<key> → blob
    # all changes build one new root tree → one commit
```

If a record's value changes but the indexed field doesn't, the index entry is still
repointed to the new blob id (covering index). Its trie path doesn't change, so the
rewrite is cheap.

A `verify` command rebuilds every index from `data/` and compares root hashes. Because
the layout is canonical, **a correct index has exactly the expected hash**, which makes
consistency checking trivial.

### 5.5 Aggregates (optional)

Git trees store no counts. For fast `COUNT`/`MIN`/`MAX` over ranges, each trie
directory can carry a small `_agg` blob (`count`, `min`, `max`, optionally `sum`). It
is updated along the same O(depth) path. This stays canonical because it is a pure
function of the subtree. It is off by default, since it adds one blob per touched
directory.

### 5.6 Indexing JSON fields and table columns

Any field path, at any depth, or any table column can be indexed. Index declarations
live in `_meta/schema.json` (or `_meta/tables/<name>.json`), so they are versioned
with the data:

```json
{ "indexes": [
  { "field": "$.age",          "type": "int64" },
  { "field": "$.score",        "type": "float64" },
  { "field": "$.address.city", "type": "string" },
  { "field": "$.tags[*]",      "type": "string", "multi": true },
  { "fields": ["$.customer", "$.ts"], "types": ["string", "timestamp"] },
  { "field": "$.email",        "type": "string", "unique": true }
]}
```

On every write, GitKV reads the value at the declared path, encodes it (§5.2), and
writes `idx/<field>/…/<enc(value)>_<key>`. It removes the old entry in the **same
commit** (§5.4), so an index never lags behind its data.

| Kind | Example | Serves |
|---|---|---|
| Single field | `$.age` | `age = 35`, `30 ≤ age < 40`, results ordered by age |
| Nested field | `$.address.city` | `city = "Oslo"`, prefix `city starts with "Os"` |
| Multi-valued (array) | `$.tags[*]` | `"admin" in tags`. Each element gets its own entry; duplicate elements in one array collapse to one entry |
| Composite | `(customer, ts)` | Equality on leading fields plus a range on the last one, e.g. `customer = "c-17"` ordered by `ts` |
| Unique | `$.email` | As above, plus: a commit that would create a second entry with the same encoded value is rejected |
| Table column | `orders.total` | Same as a document field, because a row is a document |

**Edge cases:**
- **Missing field / `null`:** by default the record is left out of that index.
  Enabling `"nulls": true` adds an `idx/<f>/_null/` bucket so `IS NULL` queries work.
- **Wrong type** (e.g. `"age": "thirty"` on an int64 index): the entry goes to
  `idx/<f>/_untyped/` and the write succeeds. With `"strict": true`, the write is
  rejected instead.
- **Mixed int and float** in one field: declare the index as `float64`, or use a
  `number` type that normalizes ints to float64. An int64 index stays exact.
- **Strings:** ordering is by byte (UTF-8), not language-aware. For case-insensitive
  lookup, use an *expression index* on `lower($.name)`.

**Index lifecycle:**
- `CreateIndex` is one commit: it backfills `idx/<field>/` from `data/` and updates
  the schema.
- `DropIndex` removes `idx/<field>/` in one commit. Data is never touched.
- Because the layout is canonical, `Verify` can prove any index correct by rebuilding
  it and comparing a single tree hash.

### 5.7 Alternative layout: Prolly trees encoded as Git trees

The bucketed radix trie (§5.3) splits on **value bytes**, so its shape follows the
distribution of the values. A *Prolly tree* (probabilistic B-tree, from Noms and used by
Dolt; see §12.1) instead splits on **hash-chosen boundaries in the sorted entry
sequence**, so its shape follows the *number* of entries, whatever their values. This
section describes how to build one from ordinary Git trees. The result stays browsable
and diffable with plain `git`, so the "it's just Git" property holds.

#### Structure

```
idx/age/                                   ← root (internal node, a Git tree)
├── 8000000000000001_user%3A0007!/         ← child covering [this name, next name)
│   ├── 8000000000000001_user%3A0007!/     ← internal level (only when needed)
│   │   ├── 8000000000000001_user%3A0007   → blob   ┐
│   │   ├── 8000000000000001_user%3A0912   → blob   │ leaf chunk: ordinary
│   │   └── …                                        ┘ index entries (§5.3)
│   └── 800000000000001c_user%3A4410!/
└── 8000000000000023_user%3A1001!/
    └── …
```

- **Leaf chunks** are Git trees holding ordinary index entries (`<enc value>_<key>` →
  record blob), with the same names as in §5.3.
- **Internal nodes** are Git trees whose entries are sub-trees, each **named after the
  first entry it contains**, plus a terminator (below). Child `i` covers the key range
  `[name_i, name_{i+1})`, so lookups and range scans binary-search the sorted entry
  names at each level.
- Entry modes tell levels apart: a node whose entries are blobs is a leaf, and one whose
  entries are trees is internal. There is no custom node format and no extra metadata
  blob.

**Naming rule (Git sort order).** Git compares a sub-tree's name as if it ended in `/`.
With variable-length names, that reverses byte order whenever one name is a prefix of
another and the next character sorts below `/` (0x2F). The escaped keys use `-`, `.` and
`%`, which all do. Checked with `git mktree`: sub-trees `a` and `a-` are listed `a-`, `a`.
The fix: **every internal child name ends in `!` (0x21)**, and the key escaping (§5.1)
always percent-encodes `!` inside keys. Names become prefix-free, the trailing-`/` rule
never matters, and Git's own order equals the byte order of the keys. With the same
test, `a!` and `a-!` are listed in the correct order.

#### Chunk boundaries

Walk the sorted entries of a level from left to right. An entry **ends a chunk** when:

```
boundary(e) = H(level_seed ‖ name(e)) < threshold(size_so_far)
```

- **Only the entry *name* is hashed, never the blob id it points to.** Repointing a
  covering-index entry to a new record version (§5.4) can therefore never move a
  boundary. Only inserting or deleting an index entry can.
- **Simple rule:** `threshold` is a constant giving probability `1/B` (e.g.
  `B = 256`). Boundaries depend on each entry alone, so an edit only affects its own
  chunk and, rarely, merges or splits it with a neighbour. Chunk sizes are geometrically
  distributed (mean `B`, many small chunks and a long tail).
- **Size-aware rule** (what Dolt does): `threshold` rises with the current chunk
  size. This narrows the size distribution, at the cost of an occasional short *ripple*:
  a boundary change can shift the next few boundaries until the sequence resynchronizes.
  An optional hard maximum (e.g. `4B`) bounds the worst case.
- Internal levels apply the same rule to their child names, with a different
  `level_seed` per level. A level with a single chunk is the root.

Both rules are pure functions of the sorted entry sequence. The tree is therefore
**history-independent**: same entries ⇒ same Git trees ⇒ same root hash, the property
§3 relies on.

#### The same idea for `data/`

A Prolly layout over the escaped primary keys would also replace the hashed fan-out in
`data/` (§5.1). It balances just as well, **and it keeps keys in order**, so primary-key
range scans (`user:1000 … user:2000`) would no longer need a separate `$key` index.

#### Radix trie vs. Prolly tree

| | Bucketed radix trie (§5.3, default) | Prolly tree in Git trees (§5.7) |
|---|---|---|
| Shape depends on | Distribution of value bytes | Number of entries only |
| Skewed or clustered values (small ints, timestamps, sequential ids) | Deep single-child chains; needs path compression | Balanced by construction; depth ≈ log_B(N) |
| Path from value | Derivable from value bytes (bucket depth still needs a walk) | Must binary-search each level |
| Folder names | Value prefixes (`80/00/00/…`) | Full first entry of each chunk (`8000000000000023_user%3A1001!`). Arguably easier to read: "this folder starts at age 35" |
| Cost of one edit | O(depth) trees; a split or merge is local at the B threshold | O(depth) trees; small chance of a boundary change (with a short ripple in the size-aware rule) |
| Logical diff (`gitkv diff`) | Paths align by construction; simple pruned walk | Boundaries may differ between versions; needs a range-aligned walk (compare overlapping chunks, skip equal ids) |
| Plain `git diff` | Entries change path only at splits and merges | Entries change path when a boundary shifts. Logical diff is unaffected, but raw Git output shows moves |
| Name length | Short fixed-width names | Internal names are full keys; long primary keys make long names (Git itself has no limit, but checking out to a filesystem may) |
| Implementation complexity | Low | Medium: boundary maintenance, misaligned diff, ripple handling |

#### Decision

The **radix trie stays the default for P1**. It is simpler, and its diffs align by path.
The Prolly layout is built in **P3** behind the same index interface and is chosen per
index in the schema:

```json
{ "field": "$.ts", "type": "timestamp", "layout": "prolly", "chunk": 256 }
```

Switching an index's layout is a rebuild commit, like `CreateIndex`. P3 benchmarks
compare the two layouts on uniform, Zipf, clustered-timestamp and sequential-id data.
The measures are depth, objects written per update, pack growth, range-scan cost, and
diff cost between versions. Prolly becomes the default if it wins on skewed data
without losing much on uniform data.

---

## 6. Versioning and "find versions between commits"

### 6.1 Snapshot reads

Every read takes an optional `at` (commit id, branch, tag, or timestamp resolved
through the commit-graph):

```
get(key, at=v)         → resolve v → root tree → data/…/key           O(depth)
scan(idx, lo, hi, at)  → resolve v → root tree → idx/<f>/ trie walk   O(depth + k)
```

Old versions are exactly as fast as the latest one. Nothing is rebuilt or replayed.

### 6.2 Diff between two versions

```
diff(v1, v2)                        # all changed keys
diff(v1, v2, index=f, lo, hi)       # changes whose indexed value is in [lo, hi)
```

Both diffs walk the two trees together and **skip any subtree whose id is equal on
both sides**:

- On `data/` this gives the changed keys in O(changes × depth).
- On `idx/f/`, restricted to the `[lo, hi)` prefix range, it yields entries that
  **entered** the range (added), **left** it (removed), or changed within it (same name,
  new blob id). Example: "which products got cheaper than $20 since last week" without
  scanning the catalog.

This is the property the proposal is built around. Git's Merkle tree makes
version-to-version comparison proportional to the change, and putting indexes in the
tree extends that to *value-based* questions.

### 6.3 Key history

"All versions of key K" would be `git log -- data/<fanout>/<K>`. A naive walk is
O(commits). We speed it up with:

- **commit-graph with changed-path Bloom filters**
  (`git commit-graph write --reachable --changed-paths`), which lets most commits be
  skipped without opening their trees, and
- an optional **history side-index** (`refs/gitkv/history`) that maps hot keys to their
  commit list. It is rebuilt incrementally.

### 6.4 Tags, branches and merges

Tags and branches are ordinary Git refs, so they work on a GitKV database exactly as
they do on code. Indexes and schema come along automatically, because they live in the
same tree.

**Tags are named, immutable snapshots:**

```bash
git tag -a v2027.01 -m "Catalog as published on Jan 1" main
```

```text
DB.Get("sku:123", at="v2027.01")
DB.Scan("price", 10, 20, at="v2027.01")
DB.Diff("v2026.12", "v2027.01")
```

- A tag fixes exact data, indexes and schema. Queries at a tag run at full speed.
- Annotated or GPG-signed tags record *who approved this dataset, and when*. On hosted
  services, a tag can become a Release (§8.1).

**Branches are zero-cost forks of the whole database:**

```bash
git branch experiment main       # O(1), copies nothing
```

```text
txn = DB.Begin("experiment"); txn.Put(...); txn.Commit()   # main untouched
DB.Diff("main", "experiment")                               # O(differences)
```

Uses: dev / staging / prod data lines, what-if bulk edits, data changes reviewed
through pull requests, per-tenant or per-region variants of a base dataset.

**Merges must go through GitKV.** Creating refs, checking out, diffing, pushing and
fetching are all safe with plain Git. Merging, rebasing and cherry-picking are not:

- **Why plain `git merge` is unsafe.** It would merge the `idx/` trees as if they were
  text. Suppose one side split an index bucket into sub-trees (§5.3) while the other
  added an entry to the unsplit bucket. Git then produces a file-vs-directory conflict,
  or a non-canonical trie that silently disagrees with `data/`.
- **What `gitkv merge` does:**
  - **Data:** a three-way merge of `data/`, per key. In the exploded document mode
    (§4.1) it merges per field, so edits to different fields don't conflict. A
    conflict occurs only when both sides changed the same key (or field) differently.
    Resolvers are pluggable: last-writer-wins, custom function, or fail.
  - **Indexes are never merged textually.** The index entries of the merged keys are
    recomputed (§5.4). The result is canonical, so it equals a fresh rebuild.
  - **Constraints are re-checked on the merged result.** For example, if each branch
    inserted a *different* record with `email = "a@x.com"`, each branch was valid, but
    the merge violates the unique index. This is reported as a merge conflict, not
    committed.
- **Guardrails** against plain Git merges:
  - A server-side `pre-receive` hook, or a CI job on hosted services, runs
    `gitkv verify` and rejects any commit whose index hashes don't match a rebuild.
  - Protected branches, so `main` only moves through reviewed merges.

**Retention:** deleting a branch or tag makes its unique commits unreachable, and
`git gc` eventually removes them. Tag every snapshot that must be kept.

### 6.5 History and indexes work together

History and indexing do not clash: every commit is a consistent snapshot of **both**
`data/` and `idx/`.

- **Old-version queries use the index as it was then.**
  `Scan(idx, lo, hi, at=C2)` reads C2's index over C2's data, never today's index
  over old data.
- **Key history is unaffected.** `History(key)` follows the key's `data/` path, and
  index entries live under a different path.
- **Index history is a new capability.** A log restricted to an index path range
  answers questions such as "when did `user:1001`'s age first exceed 40?" or "which
  commits touched anything with `price < 20`?".
- **Diffs cover both:** `data/` diffs give changed records, and `idx/` range diffs
  give records that entered or left a value range (§6.2).

Costs, and how to handle them:

| Issue | Effect | Mitigation |
|---|---|---|
| Storage growth | Each commit also writes the index trees it touches, so history grows with the number of indexes | Batch writes into one commit (§7); pack delta compression of similar trees |
| Covering-index noise | An index entry points to the record blob, so changing any field, even an unindexed one, repoints the entry. Index diffs then show "modified" entries whose value didn't change | Filter them out (the entry name, and so the value, is unchanged), or use key-only index entries (§13, question 2) |
| Index created later | Commits before `CreateIndex` have no `idx/<field>/` | Fall back to a scan, or build a temporary index for that commit. It is canonical, so it can be cached by the commit's tree id |
| Large `CreateIndex` commits | History shows thousands of added index entries | Cosmetic only: mark with a `GitKV-Op: create-index` commit trailer, and have log tooling hide it |
| Purging a record from history | The record must disappear from every index at every commit | Index entries point to the same blob, so purge by blob id to remove both |

**Rejected alternative:** keeping indexes on a separate ref (e.g. `refs/gitkv/index`)
to keep data history "clean". Data and index would then update separately, not
atomically, could disagree at a given commit, and would force old-version queries to
rebuild indexes.

---

## 7. Transactions and concurrency

- **Write path:** build new objects in memory (or in a write-ahead object buffer), then
  write one commit and `update-ref <branch> <new> <expected-old>`. The ref CAS is the
  commit point, which gives **serializable snapshots per branch**.
- **Batching:** many puts in one transaction produce one commit. Shared tree paths are
  rewritten once per batch, not once per key. This matters a lot for throughput (§10).
- **Concurrent writers:** optimistic concurrency control. If the CAS fails, re-read the
  new head. If the write sets don't overlap (compare `diff(base, newHead)` with our
  touched keys), rebase our tree edits onto the new head and retry. Otherwise, report a
  conflict.
- **Single-writer mode** (recommended for v1): one process owns each branch and
  serializes writes through a queue. Readers need no locks, because objects are
  immutable.
- **Durability:** objects are fsynced before the ref update (`core.fsync` in modern
  Git, or handled in the library).

---

## 8. API sketch

```text
Open(repoPath) → DB

DB.Begin(branch) → Txn
Txn.Put(key, value)
Txn.Delete(key)
Txn.Commit(message, author) → VersionID        # CAS on branch ref

DB.Get(key, at?) → value | NotFound
DB.Scan(index, lo, hi, at?, limit?, reverse?) → iterator<(value, key, record)>
DB.Count(index, lo, hi, at?)                      # O(depth) if _agg enabled

DB.Diff(v1, v2, index?, lo?, hi?) → iterator<Change{key, kind, old, new}>
DB.History(key, branch?, limit?) → iterator<(VersionID, value)>

DB.CreateIndex(field, type)   # one commit: builds idx/<field>, updates schema.json
DB.DropIndex(field)
DB.Verify(at?)                # rebuild-and-compare-hash check

DB.Tag(name, at, message?)    # = git tag
DB.Branch(name, from)         # = git branch
DB.Merge(into, from, resolver) → VersionID | Conflicts   # data merge + index rebuild + constraint check
```

A service wrapper (gRPC/HTTP) exposes the same operations. Replication uses standard
`git push`/`fetch` between nodes. Read replicas are plain clones.

### 8.1 Serverless mode: query a database on your favourite Git host

Every GitKV database is an ordinary Git repository, so **GitHub, GitLab, Bitbucket,
Gitea/Forgejo or any other Git host can be the database server**. Users don't need
to run GitKV as a service. The GitKV client library talks to the host directly, and
the host provides storage, replication, access control and audit.

Two ways for a client to read:

1. **Git protocol with partial clone** (works with any host that supports protocol v2
   partial clone, including GitHub and GitLab):
   ```bash
   git clone --bare --filter=blob:none https://host/org/db.git
   ```
   This downloads commits and trees (the indexes) but not record blobs. Blobs are
   fetched on demand when a query returns them. `--filter=tree:0` goes further and
   fetches trees lazily too. Queries then run locally against the partial repository.
2. **The host's REST API, with no clone at all.** This suits browsers, serverless
   functions and tiny clients. On GitHub, for example:
   - `GET /repos/{owner}/{repo}/git/trees/{sha}` lists one tree (one index bucket or
     fan-out level). GitKV walks the trie level by level with **non-recursive** calls.
     Bounded bucket sizes (§5.3) keep every response small and well under the API's
     truncation limits for recursive listings.
   - `GET /repos/{owner}/{repo}/git/blobs/{sha}` fetches a record by id. Alternatively,
     fetch the raw file at a ref and path.
   - **Diff** is done client-side with the same pruned tree walk (§6.2), calling the
     tree endpoint only for subtrees whose ids differ.

Writes through the API use the host's low-level Git data endpoints. On GitHub:
`POST /git/blobs` → `POST /git/trees` (with `base_tree`, so only changed paths are
sent) → `POST /git/commits` → `PATCH /git/refs/heads/{branch}` with `force=false`.
The ref update is rejected unless the new commit descends from the current head, so it
acts as the **compare-and-swap** from §7. GitLab's "create commit with multiple
actions" endpoint gives a similar atomic multi-file commit.

**Caching is trivial and safe.** Objects are immutable and named by their hash, so any
tree or blob fetched once can be cached forever (in memory, on disk, in a CDN, in
browser storage). Only the branch → commit lookup ever needs refreshing. A query on
a cached version usually makes **zero** network calls.

What the host gives you for free:

| Concern | Provided by the Git host |
|---|---|
| Authentication / authorization | Repo permissions, deploy keys, fine-grained tokens, org SSO |
| Change notifications | Push webhooks: "the database changed, here are old/new commit ids" → run `Diff` |
| Reviewed data changes | Pull/merge requests on a data branch; branch protection on `main` |
| Integrity checks | CI (e.g. GitHub Actions) runs `gitkv verify` on every push |
| Backups / replication | Host redundancy, plus every clone is a full backup |
| Browsing | The host's web UI shows `data/` and `idx/` as folders of readable files |

**Limits to respect:**
- API rate limits (e.g. GitHub REST: 5,000 requests/hour for an authenticated user).
  A point lookup costs ~depth calls cold and 0–1 warm, so caching is essential.
- Host repository and push size limits, and per-file size limits. GitKV's small blobs
  stay far below per-file limits, but total repository size still matters.
- Latency is one HTTP round trip per uncached tree level. This is fine for
  configuration, catalogs, reference data, datasets and audit-heavy workloads, not for
  high-QPS OLTP.
- Hosts' terms of service. Heavy automated traffic against a free public host may not
  be acceptable. Large deployments should use a self-hosted Gitea/GitLab or a paid
  plan.

---

## 9. Cost model

Let `N` = number of records, `d` = trie depth (typically 3–5), `I` = number of
indexes, `k` = result size, and `Δ` = number of changed entries between two versions.

| Operation | Cost (object reads/writes) |
|---|---|
| `Get(key)` | ~3 tree reads + 1 blob |
| `Put(key)` | 1 blob + ~3 data trees + `I × (d+1)` index trees + 1 commit (writes) |
| `Scan(range)` | O(d + k) |
| `Diff(v1, v2)` | O(Δ × d) regardless of N |
| `Diff` restricted to index range | O(Δ_in_range × d) |
| Snapshot / branch | O(1) |
| Read old version | Same as latest |
| Storage per version | O(Δ × d × I) tree objects (delta-compressed in packs) |

Example: 2 indexes, depth 4. A single-key write creates about 1 blob + 3 + 2×5 + 1 ≈
15 small objects. Batching 1,000 keys into one commit shares the upper levels, so
the cost per key falls to a few objects.

---

## 10. Limitations and risks

| Risk | Mitigation |
|---|---|
| **Write amplification**: each commit rewrites paths | Batch writes into one commit; use group-commit windows (e.g. 10–50 ms); keep `B` tuned so trees stay small |
| **Loose-object explosion** | Write directly into packfiles (libgit2 packbuilder / gitoxide); schedule `git repack`/`gc`; keep a commit-graph |
| **Reading a tree loads the whole tree** | Bounded by fan-out and `B`; LRU cache of decoded trees keyed by object id (immutable, so always valid) |
| **Unbounded history growth** | Retention policy: squash old history into checkpoint commits on an archive branch; shallow clones for replicas |
| **Hot key / hot value buckets** (many records with the same value) | Duplicate values split by primary-key bytes after the value bytes are exhausted, so the trie stays bounded |
| **Pre-compressed or encrypted values** bring back the §2.1 problem at the record level | Store values uncompressed and let Git's pack compression work; if values must be encrypted, expect no cross-version delta savings for them (record-level dedup still applies) |
| **SHA-1** | Use `objectFormat=sha256` repositories where the library supports them |
| **Throughput ceiling** | Target: thousands of records per second with batching on one branch, not OLTP rates. Shard by branch or by repository for more |
| **Secrets / GDPR deletion** | Immutable history means deletes need history rewrites. Document this; support an offline "purge key from history" tool |

---

## 11. Implementation plan

**Language/library:** Go + `go-git` *or* Rust + `gitoxide` (both can write objects and
packs without a working tree). `libgit2` bindings are a fallback. No `git` CLI
subprocess on the hot path. The CLI is used only for maintenance (`gc`,
`commit-graph`).

| Phase | Deliverable |
|---|---|
| **P0: Core KV** | Bare repository, hashed `data/` layout, key escaping, Get/Put/Delete, single-writer transactions, ref CAS |
| **P1: Numeric indexes** | int64/float64 order-preserving encoding, canonical bucketed radix trie, Scan, index maintenance in Put/Delete, `Verify` |
| **P2: Versioning API** | `at=` reads, pruned `Diff` (full and index-range), `History` with changed-path Bloom filters |
| **P3: Operations** | Direct pack writing, tree cache, group commit, `gc` scheduling, metrics, benchmarks vs. SQLite/RocksDB on write and diff workloads; Prolly-tree index layout (§5.7) and radix-vs-Prolly benchmarks on skewed data |
| **P3.5: Hosted backend** | Partial-clone reader; GitHub/GitLab/Gitea REST adapters for read, diff and CAS commit; immutable object cache |
| **P4: Extensions** | String/timestamp/composite/multi-valued/unique indexes, exploded documents, tables with constraints, `_agg` nodes, `gitkv merge` with resolvers + `pre-receive` verify hook, gRPC service, replication |

**Test strategy:**
- Property tests: for random operation sequences, the index root hash must equal the
  hash of a from-scratch rebuild (this checks canonicality and consistency together).
- Encoding tests: `a < b ⇔ enc(a) < enc(b)` for random and edge values (±0, ±Inf,
  min/max int64, subnormals).
- Diff tests: `Diff(v1, v2)` must equal a naive full-scan comparison.
- Compatibility: `git fsck` passes on every produced repository.

---

## 12. Prior art

- **Git's own object store**: hashed two-hex fan-out (`objects/ab/cdef…`).
- **Dolt / Noms**: versioned SQL on Prolly trees (probabilistic B-trees with hash-chosen chunk boundaries).
- **Irmin**: Git-compatible, branchable key-value store (OCaml).
- **Datomic / XTDB**: immutable, time-travel databases with value indexes (not Git-based).

GitKV sits between these. It is Git-native like Irmin, adds typed ordered secondary
indexes with range-restricted diffs, and keeps every layout canonical so hashes can be
compared across branches and replicas. The closest system, Dolt, is compared in
detail below.

### 12.1 GitKV compared with Dolt

[Dolt](https://github.com/dolthub/dolt) is the closest existing system: a SQL database
you can branch, diff, merge and clone like a Git repository. The two projects share the
core idea: a content-addressed Merkle structure that is **history-independent** (same
data ⇒ same structure), so versions can be diffed by skipping equal hashes. They make
opposite choices about *what the stored objects are*.

*Dolt details verified on 2027-01-01 against the Dolt documentation
(`dolthub.com/docs`: Prolly Trees, Remotes, Merge, Conflicts, Secondary Indexes,
Querying History, System Tables, Latency benchmarks) and the `dolthub/dolt` and
`dolthub/doltgresql` READMEs.*

| Dimension | Dolt | GitKV (this proposal) |
|---|---|---|
| **Storage format** | **Prolly trees** ("probabilistic B-trees", a structure from the Noms project) in a content-addressed block store. Chunk boundaries are picked by hashing, so the tree is history-independent. Chunks average ~4 KB, so every edit writes at least ~4 KB × tree depth | **Native Git objects**: one blob per record, Git trees as index buckets, ordinary commits |
| **Is it a Git repository?** | No. It has Git-style *operations*, but its own storage format, and `git` cannot read its tables | Yes. `git clone`, `log`, `show`, `diff`, `fsck` and host web UIs work on the data itself |
| **Git hosts** | **Yes, as a remote.** A Git repository on GitHub, GitLab or any SSH/HTTPS Git server (not Bitbucket) can back a Dolt remote. Dolt stores its *storage files* under a Git ref (default `refs/dolt/data`). That ref's Git history is reset periodically (default every 64 writes); Dolt's own commit history lives inside the storage. The host sees opaque chunks, not rows | **Yes, natively.** Records, indexes and commits *are* the Git history. The host UI shows readable files, and pull-request diffs show changed records (§8.1) |
| **Other remotes** | DoltHub, DoltLab (self-hosted DoltHub), Hosted Dolt; filesystem, AWS (S3 + DynamoDB), S3-compatible, GCS, OCI, SSH, and `sql-server` remotesapi | Any Git remote; partial clone, or the host's REST API with no clone (§8.1) |
| **Query interface** | Full SQL over the MySQL wire protocol (`dolt sql-server`); version control exposed as SQL procedures and system tables. Doltgres is a Postgres-compatible variant. Its status is inconsistent across sources (the Dolt docs page says pre-alpha, the Doltgres README declares 1.0), so check doltgres.com | Library / service API: Get, Put, Scan, Diff, History (§8). SQL is a possible later layer |
| **Data model** | Relational tables, including JSON columns and keyless tables | Key-value, JSON documents and tables (§4); relational features lighter |
| **Secondary indexes** | Prolly maps of index value → primary key, versioned with their table. Historical queries are as fast as current ones, and indexes are merged as part of a Dolt merge | Canonical radix tries of Git trees (§5.3, §5.6) whose leaves point to the record blob; recomputed rather than merged (§6.4) |
| **Diff & history** | Cell-level; system tables `dolt_diff_<table>`, `dolt_history_<table>`, `dolt_log`; `SELECT … AS OF '<commit/branch/HEAD^2>'` | Record-level (field-level with exploded documents, §4.1); index-range diffs (§6.2); `at=` on every read (§6.1, §6.5) |
| **Merge** | Three-way merge at the storage layer. Data merges cell by cell (a conflict only when the same row and column differ). Schema changes to different tables or columns merge cleanly. JSON cells merge by key. Conflicts are surfaced in `dolt_conflicts_<table>`. Merge commits have exactly two parents | `gitkv merge`: per-key or per-field data merge, index rebuild, constraint re-check (§6.4) |
| **Browse without the tool** | Needs Dolt (then any MySQL client), or DoltHub/DoltLab's web UI | Plain `git` and any Git host UI (see the ELI5 guide) |
| **Performance** | Dolt's published Sysbench results (Dolt 2.9.1) show it roughly on par with MySQL: about 10% faster on writes, 5% slower on reads, overall mean multiple 0.96 | Bounded by Git object writes; batching required (§7, §10). Not yet benchmarked |
| **Maturity** | Production system, actively developed, Apache-2.0 | Design proposal, no implementation yet |

**Choose Dolt when** you want a versioned *SQL database* today: MySQL clients,
drivers and ORMs, SQL transactions, cell-level merges with conflicts as tables, and
MySQL-level performance. Dolt can even keep its remote on GitHub or GitLab, if what you
need is "backed up to our Git host".

**Choose GitKV when** the data must be *readable as Git*, not just stored in it:
- reviewers should see changed records in the Git host's own pull-request diff, and
  CI, webhooks and permissions should act on those files;
- anyone must be able to inspect and recover the data with only `git`;
- clients should query straight from the host's API or a partial clone, with no
  database process (§8.1);
- the data is mainly key-value or documents, not heavily relational.

**What GitKV can learn from Dolt:**
- **Prolly trees** are the alternative index layout, encoded as Git trees (§5.7).
  Dolt's choices are reference points: ~4 KB average chunks, size-aware boundaries, and
  a small, bounded chance that an edit shifts a boundary.
- **History views as data**: `dolt_diff_<table>` and `dolt_history_<table>` are a good
  model for a future query layer over `Diff` and `History`.
- **Conflicts as data**: recording merge conflicts in a queryable structure
  (`dolt_conflicts_<table>`) instead of failing the merge, and merging JSON values key
  by key, are patterns to adopt in `gitkv merge`.
- **Bounding storage growth**: Dolt's Git remotes reset the backing ref's history so
  Git can garbage-collect old storage. GitKV can't do that, because its history *is* the
  database history, but the retention and checkpoint policy in §10 addresses the same
  problem.

---

## 13. Open questions

1. Default bucket size `B`: 256 vs. 1024. This trades tree-rewrite cost against depth;
   benchmark it in P3.
2. Covering index (point to the record blob) vs. key-only index (point to the empty
   blob). Covering is faster to read, but it rewrites an index leaf whenever the record
   changes.
3. Should `_meta/stats.json` / `_agg` be part of the canonical tree, or kept in a side
   ref so that enabling aggregates doesn't change data hashes?
4. How should we expose timestamps as versions (commit time vs. a logical clock in
   commit trailers)?
5. Prolly boundaries (§5.7): simple `1/B` rule or size-aware rule? Should `data/`
   also move to a Prolly layout, to get ordered primary keys?
