## Local and Remote Repositories

This section demonstrates how to work with **cloned repositories**, synchronize changes between local and remote repositories, and manage remote branches.

### Clone the Repository

Creates a local copy of the `hello` repository.

```bash
git clone hello cloned_hello
````

### Show Logs in the Cloned Repository

Displays the commit history in the cloned repository.

```bash
git log --oneline
```

### Show Remote Information

Displays the URL and name of the remote repository.

```bash
git remote -v
```

### List Local and Remote Branches

* Local branches:

```bash
git branch
```

* Remote branches:

```bash
git branch -r
```

* All branches:

```bash
git branch -a
```

### Update README in the Original Repository

Makes and commits changes to the original repository.

```bash
git add README.md
git commit -m "Update README in original repository"
```

### Fetch Changes in the Cloned Repository

Fetches updates from the remote repository without merging.

```bash
git fetch origin
git log origin/master --oneline
```

### Merge Remote `main` into Local `main`

Integrates changes fetched from the remote repository into the local branch.

```bash
git merge origin/master
```

> **Single-command equivalent**: Pull updates and merge in one step.

```bash
git pull
```

### Track Remote `greet` Branch

Creates a local branch that tracks the remote `greet` branch.

```bash
git checkout -b greet origin/greet
```

### Push Branches to Remote

Pushes the `master` and `greet` branches to the remote repository and sets upstream tracking.

```bash
git push -u origin master
git push -u origin greet
```
