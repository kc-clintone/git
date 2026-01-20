#### Conflicts, merging and rebasing

# Merge main into greet
git checkout greet
git merge master

# Switch to main and update hello.sh
git checkout master
git add lib/hello.sh
git commit -m "Update hello.sh to ask for user name"

# Merge main into greet (conflict expected)
git checkout greet
git merge master

# Resolve conflict manually
git add lib/hello.sh
git commit -m "Resolve merge conflict"

# Rebase greet onto main
git rebase master

# Merge greet into main
git checkout master
git merge greet
