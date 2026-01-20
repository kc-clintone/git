````markdown
## Git Setup and Basic Commits

This exercise introduces basic Git setup and commit workflows.

### Setting Up Git
1. Install Git for your operating system from the official Git website.
2. Configure Git with your username and email:
   ```bash
   git config --global user.name "cclinton"
   git config --global user.email "clinton.o.odhiambo@gmail.com"
````

### Creating and Committing Files

1. Create a directory named `hello` inside the working directory.
2. Inside `hello`, create a file called `hello.sh` with the following content:

   ```bash
   echo "Hello, World"
   ```
3. Initialize a Git repository in the `hello` directory.
4. Check the repository status and act accordingly (stage and commit as needed).

### Updating the Script

1. Modify `hello.sh` to:

   ```bash
   #!/bin/bash
   echo "Hello, $1"
   ```
2. Stage the changes and commit them. The working tree should be clean after the commit.

### Multiple Commits Practice

1. Update `hello.sh` to include comments and default behavior:

   ```bash
   #!/bin/bash

   # Default is "World"
   name=${1:-"World"}
   echo "Hello, $name"
   ```
2. Create **two separate commits**:

   * **Commit 1:** Add the comment on line 3.
   * **Commit 2:** Commit the changes to lines 4 and 5.

This exercise reinforces clean commit history and good Git practices.


