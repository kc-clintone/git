## TAG Me

This section demonstrates how to create Git tags to mark specific versions of the repository and how to navigate between tagged versions.

### Tag the Current Version

Creates a tag named `v1` that references the current commit.

```bash
git tag v1
````

### Tag the Previous Version Without Using a Commit Hash

Creates a tag named `v1-beta` pointing to the commit immediately before the current one.

```bash
git tag v1-beta HEAD~1
```

### Check Out the `v1-beta` Version

Restores `hello.sh` from the `v1-beta` tagged version and displays its contents.

```bash
git checkout v1-beta -- hello.sh
cat hello.sh
```

### Check Out the `v1` Version

Restores `hello.sh` from the `v1` tagged version and displays its contents.

```bash
git checkout v1 -- hello.sh
cat hello.sh
```

### List All Tags

Displays all tags present in the repository.

```bash
git tag
```
