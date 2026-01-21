## Branching

This section demonstrates how to use Git branches to isolate new features, compare changes between branches, and visualize branch history.

### Create and Switch to the `greet` Branch

Creates a new branch named `greet` and switches to it.

```bash
git checkout -b greet
````

### Create `greeter.sh`

Adds a new script containing reusable greeting logic and commits it to the `greet` branch.

```bash
git add lib/greeter.sh
git commit -m "Add greeter.sh with Greeter function"
```

### Update `hello.sh` to Use the Greeter

Modifies `hello.sh` to use the newly added `Greeter` function and commits the changes.

```bash
git add lib/hello.sh
git commit -m "Update hello.sh to use Greeter function"
```

### Update the Makefile

Updates the Makefile to reflect changes made on the `greet` branch and commits the update.

```bash
git add Makefile
git commit -m "Update Makefile for greet branch"
```

### Switch Back to the Main Branch

Returns to the main development branch.

```bash
git checkout master
```

> Note: If your default branch is named `main`, replace `master` with `main`.

### Compare the `master` and `greet` Branches

Shows the differences between the two branches for the specified files.

```bash
git diff master greet -- lib/hello.sh lib/greeter.sh Makefile
```

### Add Project README

Adds the project README file and commits it to the repository.

```bash
git add README.md
git commit -m "Add README.md"
```

### Display the Branch Commit Tree

Visualizes the complete commit history and branch structure.

```bash
git log --oneline --graph --all --decorate
```
#### Here is a sample output from my working directory before merging:
```bash
* c4d3b2 (HEAD -> greet) Update Makefile comment
* b3a2f1 Update hello.sh to use Greeter
* a2b1c0 Add greeter.sh
| * 9f8e7d (main) Add README.md
| * 8d7c6b Move hello.sh into lib/
|/
* 7c6b5a Initial commit
```