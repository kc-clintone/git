#### Check it out

# Restore the first snapshot of hello.sh
git checkout $(git rev-list --max-parents=0 HEAD) -- hello.sh
cat hello.sh

# Restore the second most recent snapshot
git checkout HEAD~1 -- hello.sh
cat hello.sh

# Return hello.sh to the latest version on main
git checkout master -- hello.sh
