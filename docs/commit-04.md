#### TAG me

# Tag the current version
git tag v1

# Tag the previous version without using commit hash
git tag v1-beta HEAD~1

# Checkout v1-beta version
git checkout v1-beta -- hello.sh
cat hello.sh

# Checkout v1 version
git checkout v1 -- hello.sh
cat hello.sh

# List all tags
git tag
