# GitKV explained like you're five: what's inside `.git`, and why your data isn't spaghetti

You may use Git every day (`add`, `commit`, `push`) without ever looking inside the
`.git` folder. This page explains, in plain words, what is in there and how GitKV uses
it, including tables, branches and tags. It also shows that your records stay **readable and recoverable with ordinary Git
commands**, even without GitKV installed.

For the full design, see
[`proposal-git-indexed-kv-store.md`](proposal-git-indexed-kv-store.md).

---

## 1. The toy-box picture

Imagine a giant toy box with three kinds of things in it:

| Git name | Toy-box picture | What it really is |
|---|---|---|
| **blob** | A **card** with something written on it | The exact contents of one file, byte for byte |
| **tree** | A **folder** that lists cards and other folders, in alphabetical order | A directory listing: name → card or folder |
| **commit** | A **photo** of the top folder, with a note: who, when, why, and "the photo before this one" | A snapshot of everything, linked to its previous snapshot |

And one magic rule:

> **Every card, folder and photo is labelled by a fingerprint of what's inside it.**
> (That fingerprint is the long hash like `b534d84f…`.)

Because of that rule:

- **Same content → same label → stored once.** If two folders contain the same card,
  the card isn't copied. Both folders just point to it.
- **Nothing is ever changed in place.** When you change a card, Git writes a *new*
  card with a new label. The old one stays, which is how old versions never get lost.
- **If a folder's label didn't change, nothing inside it changed.** Git can skip that
  whole folder without opening it. This is why comparing two versions is fast.

Finally, **refs** (`refs/heads/main`, a branch) are **sticky notes that say "the
latest photo is this one."** Publishing a new version just moves the sticky note.

---

## 2. What's actually in the `.git` folder

```
.git/
├── objects/     ← the toy box: every blob, tree and commit (compressed)
├── refs/        ← sticky notes: branches and tags → a commit label
├── HEAD         ← which sticky note you're "on"
├── config       ← settings
├── index        ← Git's *staging area* (see the warning below)
├── logs/        ← history of where sticky notes pointed (reflog)
└── hooks/, info/, description, …
```

That's it. There is no hidden database engine or secret format. `objects/` holds
compressed cards, folders and photos; `refs/` holds the sticky notes.

> ⚠️ **Two different "indexes".** Git has a file literally called `.git/index`. It is
> the *staging area* (what `git add` fills up), **not** a search index, and GitKV does
> not use it. GitKV's *indexes* are ordinary folders (trees) inside your commits, as
> shown below. GitKV works on a *bare* repository, one without a checked-out working
> folder, so the staging area is not involved at all.

---

## 3. What GitKV puts in the toy box

Say you store two users:

```
put("user:1001", {"age": 34, "name": "Ann"})
put("user:2044", {"age": 29, "name": "Bob"})
```

Then Ann has a birthday: `put("user:1001", {"age": 35, "name": "Ann"})`.

Here is **real output** from a small example repository with that layout, read with
plain Git, no GitKV involved:

```console
$ git ls-tree HEAD                    # the top folder of the latest photo
040000 tree 24cd0b05…   _meta
040000 tree aa420cb9…   data
040000 tree 70ffae3b…   idx

$ git ls-tree -r HEAD                 # every card, with its full path
100644 blob d5ef677e…   _meta/schema.json
100644 blob b534d84f…   data/48/6b/user%3A1001
100644 blob 6c527703…   data/b7/65/user%3A2044
100644 blob 6c527703…   idx/age/800000000000001d_user%3A2044
100644 blob b534d84f…   idx/age/8000000000000023_user%3A1001
```

How to read it:

- **`data/`** is the drawer of records. Each record is **one card, one file**:
  `user%3A1001` is just `user:1001` with the `:` written safely as `%3A`. The `48/6b/`
  part is a pair of sub-drawers, picked by the key's fingerprint, so no single drawer
  gets too full. (Git's own `objects/` folder uses the same trick.)
- **`idx/age/`** is the "sorted by age" drawer. The name
  `8000000000000023_user%3A1001` means *age 35 (hex `23`), belongs to `user:1001`*. The
  `80000…` prefix is a small trick that makes negative numbers sort before positive
  ones, so alphabetical order is number order. To find "everyone aged 30–40", GitKV
  opens this drawer and reads the names between two bounds.
- **Look at the labels.** `data/48/6b/user%3A1001` and
  `idx/age/8000000000000023_user%3A1001` both point to blob `b534d84f…`. **It is the same
  card, stored once.** The index is a second way to *find* the card, not a second copy
  of your data.
- **`_meta/schema.json`** is a note saying which fields are indexed. It lives in the
  photo, so old photos remember the indexes they had.

Reading a record is just reading a file:

```console
$ git show HEAD:data/48/6b/user%3A1001       # Ann now
{"age":35,"name":"Ann"}

$ git show HEAD~1:data/48/6b/user%3A1001     # Ann one version ago
{"age":34,"name":"Ann"}
```

And "what changed between these versions?" is a normal Git diff:

```console
$ git diff --name-status HEAD~1 HEAD
M   data/48/6b/user%3A1001                   ← Ann's record changed
D   idx/age/8000000000000022_user%3A1001     ← removed from "age 34"
A   idx/age/8000000000000023_user%3A1001     ← added to "age 35"
```

Bob's card and drawers were never opened. Git saw their labels were unchanged and
skipped them.

When a drawer in `idx/` gets too full (more than a few hundred cards), GitKV splits
it into sub-drawers by the next two hex digits, e.g. `idx/age/80/00/…`. The rule for
splitting depends only on *what* is in the drawer, never on the order you added things.
Two copies of the same data therefore always look exactly alike.

---

## 4. Tables: one drawer per table

A table is a labelled drawer of records, plus a note describing its columns.
Here is real output from the same example repository, after adding an `orders` table:

```console
$ git ls-tree -r main -- _meta/tables data/orders idx/orders
100644 blob 4824b560…   _meta/tables/orders.json
100644 blob 13a92dc5…   data/orders/3f/a2/10045
100644 blob 3a4c6357…   data/orders/9c/10/10046
100644 blob 3a4c6357…   idx/orders/total/c028000000000000_10046
100644 blob 13a92dc5…   idx/orders/total/c058e00000000000_10045

$ git show main:_meta/tables/orders.json
{"columns":{"id":"int64","customer":"string","total":"float64"},"primary_key":"id","indexes":[{"field":"$.total","type":"float64"}]}

$ git show main:data/orders/9c/10/10046
{"customer":"c-21","id":10046,"total":12}
```

How to read it:

- **`_meta/tables/orders.json`** is the note on the drawer: the columns, their types,
  the primary key (`id`) and which columns are indexed.
- **Each row is one card**, named by its primary key (`10045`, `10046`) and written as
  plain JSON. A table is not a special binary format. It's a drawer of readable cards
  with a schema note attached.
- **`idx/orders/total/`** is the "sorted by total" drawer. `c028000000000000` is `12.0`
  and `c058e00000000000` is `99.5`, encoded so that alphabetical order is number
  order. So `12.0` comes before `99.5`, just as in the listing. Again, each index entry
  points to **the same card** as the row (`3a4c6357…`, `13a92dc5…`). It is not a copy.
- **JSON documents** work the same way. A record can be a whole nested document, and
  you can index any field inside it, such as `address.city` or every element of a
  `tags` list.

---

## 5. Branches and tags: copies and bookmarks for the whole database

A **branch** is a second sticky note pointing at the same photo. Nothing is copied.
You can keep taking new photos on that branch while the other one stays exactly as it
was. A **tag** is a sticky note that is *never moved*: a permanent bookmark on one
photo.

Here is real output: tag the current state as `v1`, create an `experiment` branch,
and give order 10046 a 10% discount *only on the experiment*:

```console
$ git tag -a v1 -m "first published snapshot"
$ git branch experiment
  … (on experiment: total 12 → 10.8, committed) …

$ git branch
  experiment
* main
$ git tag
v1

$ git show main:data/orders/9c/10/10046          # main is untouched
{"customer":"c-21","id":10046,"total":12}
$ git show experiment:data/orders/9c/10/10046    # only the experiment changed
{"customer":"c-21","id":10046,"total":10.8}
$ git show v1:data/orders/9c/10/10046            # the bookmark never moves
{"customer":"c-21","id":10046,"total":12}

$ git diff --name-status main experiment         # exactly what the experiment did
M   data/orders/9c/10/10046
A   idx/orders/total/c02599999999999a_10046      ← now filed under 10.8
D   idx/orders/total/c028000000000000_10046      ← no longer under 12.0
```

What this means for you:

- **Creating a branch or tag is instant and free,** however big the database is.
  Only the cards you change on a branch are new. Everything else is shared.
- **Each branch has its own matching indexes.** The sorted drawer on `experiment`
  already says 10.8, while `main`'s still says 12. You never get one branch's index
  over another branch's data.
- **Tags are for "the version we shipped".** Query `at="v1"` any time later and you
  get exactly that data, indexes and schema.
- **Comparing branches is a normal diff.** That also means data changes can be
  reviewed in a pull request, just like code.

> ⚠️ **One rule: merge with GitKV, not plain `git merge`.** Looking, branching,
> tagging, diffing, pushing and fetching are all fine with plain Git. But a plain
> `git merge` treats the sorted drawers in `idx/` as ordinary files, and it can
> combine them wrongly, for example when one branch has split a drawer into
> sub-drawers and the other hasn't. `gitkv merge` merges the records, then re-files
> the index cards from scratch and re-checks rules such as "no two users with the
> same email". Repositories can add a server check that rejects pushes whose indexes
> don't match the data, so a wrong merge can't sneak in.

> 🗑️ **Deleting a branch or tag** lets Git eventually clean up photos that nothing
> else points to. Tag any version you want to keep forever.

---

## 6. "Is my data being turned into spaghetti?" No. Here's why.

**Spaghetti** would mean your data ends up in a tangled, private binary format that
only one program can untangle. GitKV avoids that on purpose:

| Worry | What actually happens |
|---|---|
| "My records are hidden in some binary blob." | Each record is **one file** holding your value as written (JSON/MessagePack/CBOR). `git show` prints it. |
| "I can't get my data out without GitKV." | `git clone` gives you everything. `git archive HEAD data/ \| tar -x` or `git checkout` gives you a normal folder of files. |
| "Indexes will mangle or duplicate my data." | Indexes only hold **names** that point to the **same** record card. Delete `idx/` and your data is untouched; GitKV can rebuild it. |
| "An update will overwrite my old data." | Nothing is overwritten. Every version is a photo you can go back to: `git show <commit>:data/…`. |
| "Corruption could spread silently." | Every object is labelled by its own fingerprint, so damage is detectable: `git fsck` checks all of it. GitKV's `verify` rebuilds the indexes and checks they match exactly. |
| "It only works on one computer / with one vendor." | It's a standard Git repository. Any Git tool or host (GitHub, GitLab, Gitea, a USB stick) can store, copy and read it. |
| "Tables must be some binary format." | A table is a drawer of JSON cards plus a readable schema note (`_meta/tables/<name>.json`). |
| "Branching the database will copy or tangle it." | A branch copies nothing; each branch has its own consistent data and indexes. Merges go through GitKV so the indexes stay correct. |
| "Who changed this, and when?" | Every photo records author, time and message: `git log`. |

One honest caveat: the `data/48/6b/` sub-drawer names come from a fingerprint, so
you can't guess a record's path by eye. You can still find it with
`git ls-tree -r HEAD | grep user%3A1001`, or ask GitKV. The file itself stays plain.

---

## 7. Try it yourself (safe, read-only commands)

```bash
git ls-tree HEAD
```

```bash
git ls-tree -r HEAD -- data/
```

```bash
git show HEAD:_meta/schema.json
```

```bash
git log --oneline -- data/48/6b/user%3A1001
```

```bash
git diff --stat HEAD~10 HEAD
```

```bash
git cat-file -p HEAD
```

```bash
git branch -a
```

```bash
git tag -n
```

```bash
git diff --name-status main experiment
```

```bash
git show HEAD:_meta/tables/orders.json
```

```bash
git fsck
```

None of these change anything. They only let you look inside the toy box.
