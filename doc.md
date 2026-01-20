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
├── doc.md       // the root documentation
├── docs/
   └── commit_01.md
   ...

````

---

## Understanding the History

The commit history is structured to show the progression of Git concepts from basic usage to advanced workflows.

To view the full history and branches:

```bash
git log --oneline --graph --all --decorate
```

---

## Purpose

This repository is intended for learning and evaluation purposes. The focus is on **understanding Git**, not building a complex application. The commit history and documentation together demonstrate correct Git usage and concepts.

