#### Bare repositories

# Create bare repository
git clone --bare hello hello.git

# Add bare repository as remote
git remote add shared ../hello.git

# Update README and commit
git add README.md
git commit -m "Update README and push to shared repository"

# Push to bare repository
git push shared master

# Pull changes from bare repository in cloned repo
git pull ../hello.git master
