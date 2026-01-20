#### Move it

# Create lib directory
mkdir -p lib

# Move hello.sh into lib using git
git mv hello.sh lib/hello.sh

# Commit the move
git commit -m "Move hello.sh into lib directory"

# Create Makefile
cat <<EOF > Makefile
TARGET="lib/hello.sh"

run:
	bash \${TARGET}
EOF

# Commit Makefile
git add Makefile
git commit -m "Add Makefile to run hello.sh"
