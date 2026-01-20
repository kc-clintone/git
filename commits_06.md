## Move It

This section demonstrates how to move files within a Git repository while preserving history, and how to add supporting build automation using a Makefile.

### Create the `lib` Directory

Creates a directory to better organize project files.

```bash
mkdir -p lib
````

### Move `hello.sh` into the `lib` Directory Using Git

Moves the file while allowing Git to properly track the rename instead of treating it as a deletion and a new file.

```bash
git mv hello.sh lib/hello.sh
```

### Commit the File Move

Commits the file relocation to the repository.

```bash
git commit -m "Move hello.sh into lib directory"
```

### Create a Makefile

Adds a Makefile in the root of the repository to provide a simple way to run the script.

```makefile
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
```

### Commit the Makefile

Stages and commits the Makefile to the repository.

```bash
git add Makefile
git commit -m "Add Makefile to run hello.sh"
```
