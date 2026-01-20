## Blobs, Trees, and Commits

This section explores Git’s internal object model and explains how files, directories, and commits are stored and referenced inside the `.git` directory.

### Explore the `.git` Directory

Lists the contents of the `.git` directory to inspect Git’s internal structure.

```bash
ls .git
````

### Get the Latest Commit Hash

Retrieves the hash of the current `HEAD` commit.

```bash
git rev-parse HEAD
```

### Show the Object Type of `HEAD`

Displays the type of Git object referenced by `HEAD`.

```bash
git cat-file -t HEAD
```

### Show the Commit Object Content

Prints the contents of the commit object, including tree reference, parent commit(s), author, and commit message.

```bash
git cat-file -p HEAD
```

### Get the Tree Hash from the Commit

Extracts the tree hash referenced by the commit.

```bash
git cat-file -p HEAD | grep tree
```

### Dump the Directory Tree

Displays the contents of the tree object referenced by the commit.

```bash
git cat-file -p <tree-hash>
```

### Dump the `lib` Directory Tree

Shows the tree object representing the `lib` directory and its contents.

```bash
git cat-file -p <lib-tree-hash>
```

### Dump the `hello.sh` Blob Content

Displays the contents of the blob object corresponding to the `hello.sh` file.

```bash
git cat-file -p <blob-hash>
```
