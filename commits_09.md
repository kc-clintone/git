## Conflicts, Merging, and Rebasing

This section demonstrates how Git handles conflicting changes, how to resolve merge conflicts, and the difference between merging and rebasing branches.

### Merge `main` into `greet`

Switches to the `greet` branch and merges changes from the `main` branch.

```bash
git checkout greet
git merge master
````

### Switch to `main` and Modify `hello.sh`

Moves back to the `main` branch, updates `hello.sh`, and commits the changes.

```bash
git checkout master
git add lib/hello.sh
git commit -m "Update hello.sh to ask for user name"
```

### Merge `main` into `greet` (Conflict Expected)

Attempts to merge `main` into `greet` again, resulting in a merge conflict due to overlapping changes.

```bash
git checkout greet
git merge master
```

### Resolve the Merge Conflict

Manually resolves the conflict in `hello.sh`, stages the resolved file, and commits the resolution.

```bash
git add lib/hello.sh
git commit -m "Resolve merge conflict"
```

### Rebase `greet` onto `main`

Rewrites the `greet` branch history by replaying its commits on top of the latest `main` branch.

```bash
git rebase master
```

### Merge `greet` into `main`

Merges the rebased `greet` branch back into `main`, typically resulting in a fast-forward merge.

```bash
git checkout master
git merge greet
```
