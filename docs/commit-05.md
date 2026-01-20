#### Changed your mind?

# Revert unstaged changes
git restore hello.sh

# Stage unwanted changes
git add hello.sh

# Unstage staged changes
git restore --staged hello.sh

# Discard working directory changes
git restore hello.sh

# Revert committed changes
git revert HEAD

# Tag the unwanted commit
git tag oops

# Reset repository back to v1
git reset --hard v1

# Show logs including deleted commits
git log --oneline --decorate --all

# Clean unreferenced commits
git gc --prune=now

# Add author info and commit
git add hello.sh
git commit -m "Add author info"

# Amend commit to add missing author email
git commit --amend --author="Clinton Otieno <clinton.o.odhiambo@gmail.com>"
