#### Branching

# Create and switch to greet branch
git checkout -b greet

# Create greeter.sh
git add lib/greeter.sh
git commit -m "Add greeter.sh with Greeter function"

# Update hello.sh to use Greeter
git add lib/hello.sh
git commit -m "Update hello.sh to use Greeter function"

# Update Makefile
git add Makefile
git commit -m "Update Makefile for greet branch"

# Switch back to main
git checkout master

# Compare main and greet branches
git diff master greet -- lib/hello.sh lib/greeter.sh Makefile

# Add README.md
git add README.md
git commit -m "Add README.md"

# Display branch commit tree
git log --oneline --graph --all --decorate
