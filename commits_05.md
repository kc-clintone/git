## Changed Your Mind?

This section demonstrates how to undo changes in Git at different stages of the workflow: unstaged, staged, and committed changes. It also covers resetting history, cleaning unreferenced commits, and amending commit metadata.

### Revert Unstaged Changes

Discards changes in the working directory and restores the file to the last committed state.

```bash
git restore hello.sh
````

### Stage Unwanted Changes

Stages changes that will later be undone to demonstrate recovery from the staging area.

```bash
git add hello.sh
```

### Unstage Staged Changes

Removes the file from the staging area without modifying the working directory.

```bash
git restore --staged hello.sh
```

### Discard Working Directory Changes

Reverts the working directory file back to the last committed version.

```bash
git restore hello.sh
```

### Revert Committed Changes

Creates a new commit that undoes the changes introduced by the most recent commit.

```bash
git revert HEAD
```

### Tag the Unwanted Commit

Tags the current commit for reference before modifying history.

```bash
git tag oops
```

### Reset Repository Back to Version `v1`

Moves `HEAD`, the staging area, and the working directory back to the state of the `v1` tag.

```bash
git reset --hard v1
```

### Show Logs Including Deleted Commits

Displays all commits, including those no longer reachable from branches, as long as they are still referenced.

```bash
git log --oneline --decorate --all
```

### Clean Unreferenced Commits

Permanently removes commits that are no longer referenced by any branch or tag.

```bash
git gc --prune=now
```

### Add Author Information and Commit

Stages the file and commits the addition of author information.

```bash
git add hello.sh
git commit -m "Add author info"
```

### Amend Commit to Add Missing Author Email

Updates the most recent commit to correct the author information without creating a new commit.

```bash
git commit --amend --author="Clinton Otieno <clinton.o.odhiambo@gmail.com>"
```
