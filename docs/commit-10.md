#### Local and remote repositories

# Clone repository
git clone hello cloned_hello

# Show logs in cloned repo
git log --oneline

# Show remote information
git remote -v

# List branches
git branch
git branch -r
git branch -a

# Update README in original repo
git add README.md
git commit -m "Update README in original repository"

# Fetch changes in cloned repo
git fetch origin
git log origin/master --oneline

# Merge remote main into local main
git merge origin/master

# Single command equivalent
git pull

# Track remote greet branch
git checkout -b greet origin/greet

# Push branches to remote
git push -u origin master
git push -u origin greet
