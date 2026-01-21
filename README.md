# Hello World – Git Fundamentals Project

## Overview

This project demonstrates core **Git version control concepts** through a simple Hello World application. It is designed as a hands-on learning exercise covering both basic and advanced Git workflows commonly used in collaborative development.

---

## What This Project Covers

- Repository initialization and commits
- Viewing and customizing commit history
- Restoring previous file versions
- Tagging releases
- Reverting unstaged, staged, and committed changes
- Moving and tracking files
- Git internals (blobs, trees, commits)
- Branching, merging, and rebasing
- Handling merge conflicts
- Working with local, remote, and bare repositories

All steps are reflected in the commit history and documented in accompanying `docs/commit_XX.md` files.

---

## Project Structure

```

hello/
├── lib/
│   ├── hello.sh
│   └── greeter.sh
├── Makefile
├── README.md
├── commit_01.md
├── commit_02.md
├── commit_03.md
├── commit_04.md
├── commit_05.md
   ...

````

---

## Understanding the History

The commit history is structured to show the progression of Git concepts from basic usage to advanced workflows.

To view the full history and branches:

```bash
git log --oneline --graph --all --decorate
```

The output will be as follows:

```bash
0ad4351 (HEAD -> master, origin/master) restructuring the documentation
2d035f7 Add commits_11.md -- 'Bare Repositories'
80ce55b Add commits_10.md -- 'Local and Remote Repositories'
d1d0dc3 Add commits_09.md -- 'Conflicts, Merging, and Rebasing'
5e9a028 Add commits_08.md -- 'Branching'
8707c64 Add commits_07.md -- 'Blobs, trees and commits'
cc95fa5 Add commits_06.md -- 'move it'
6bd46c4 Add commits_05.md -- 'changed your mind'
280594f Add commits_04.md -- 'Tag me'
0b173c9 Add commits_03.md -- 'check it out'
8e75264 Add commits_02.md -- 'history'
2347cc4 Add commits_01.md -- git setup and 'git commits to commit'
14f2a28 Update README -- add updated information on the project
eb3eebd Add documentation
491aa16 (shared/master) Update README.md and push to shared bare repository
b40ed0e Update README.md in original repository
002495b (origin/greet, greet) Update Makefile comment for new hello.sh
c500718 Update hello.sh to use Greeter function
c487799 Add greeter.sh with Greeter function
836e7a1 Prompt user for name in hello.sh
a79604b Add README.md for Hello World project
dd41bea Add Makefile to run lib/hello.sh
a3f3935 Move hello.sh into lib/ directory
81545bd Add author info
586413a (tag: v1) Add commit for lines 4 & 5'
ccf8602 (tag: v1-beta) Committed comment for default name on line 3
d61a67d Modified the file hello.sh to accept an argument
9f351af Add initial file hello.sh
```

---

## Purpose

This repository is intended for learning and evaluation purposes. The focus is on **understanding Git**, not building a complex application. The commit history and documentation together demonstrate correct Git usage and concepts.
