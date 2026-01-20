## Check It Out

This section demonstrates how to restore previous versions of a file from the Git history and return to the latest version without using explicit commit hashes.

### Restore the First Snapshot of `hello.sh`

Restores the file to its initial version from the first commit in the repository and displays its contents.

```bash
git checkout $(git rev-list --max-parents=0 HEAD) -- hello.sh
cat hello.sh
````

### Restore the Second Most Recent Snapshot

Restores the file to the version from one commit before the current `HEAD` and prints its contents.

```bash
git checkout HEAD~1 -- hello.sh
cat hello.sh
```

### Return to the Latest Version on the Main Branch

Restores `hello.sh` to the most recent committed version on the main branch.

```bash
git checkout master -- hello.sh
```
