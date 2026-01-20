#### Blobs, trees and commits

# Explore .git directory
ls .git

# Get latest commit hash
git rev-parse HEAD

# Show object type
git cat-file -t HEAD

# Show commit content
git cat-file -p HEAD

# Get tree hash from commit
git cat-file -p HEAD | grep tree

# Dump directory tree
git cat-file -p <tree-hash>

# Dump lib directory tree
git cat-file -p <lib-tree-hash>

# Dump hello.sh blob content
git cat-file -p <blob-hash>
