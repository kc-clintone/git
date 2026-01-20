## Bare Repositories

This section demonstrates how to create and work with **bare repositories** for shared collaboration and how to push and pull changes to/from them.

### Create a Bare Repository

Creates a bare clone of the `hello` repository, which does not have a working directory.

```bash
git clone --bare hello hello.git
````

### Add the Bare Repository as a Remote

Adds the bare repository as a remote named `shared` to the original repository.

```bash
git remote add shared ../hello.git
```

### Update README and Commit

Makes changes to the `README.md` in the original repository and commits them.

```bash
git add README.md
git commit -m "Update README and push to shared repository"
```

### Push Changes to the Bare Repository

Pushes the committed changes from the original repository to the bare repository.

```bash
git push shared master
```

### Pull Changes from Bare Repository in the Cloned Repository

Fetches and integrates changes from the bare repository into a cloned repository.

```bash
git pull ../hello.git master
```
