# Exercise 2: Git Commits to Commit

## Create hello Directory and Navigate
```bash
mkdir hello
cd hello
pwd
```

---

## Create hello.sh with Initial Content
```bash
echo 'echo "Hello, World"' > hello.sh
cat hello.sh
```

---

## Initialize Git Repository
```bash
git init
```

---

## Check Status
```bash
git status
```

---

## Stage the File
```bash
git add hello.sh
```

---

## Check Status Again
```bash
git status
```

---

## First Commit
```bash
git commit -m "Initial commit: Add hello.sh with Hello World message"
```

---

## Verify Clean Working Tree
```bash
git status
```

---

## Modify hello.sh - Add Shebang and Parameter

Edit hello.sh to:
```bash
#!/bin/bash

echo "Hello, $1"
```

---

## Stage and Commit Changes
```bash
git add hello.sh
git commit -m "Add shebang and parameter support to hello.sh"
git status
```

---

## Modify hello.sh - Add Comments and Default Parameter

Edit hello.sh to:
```bash
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

---

## Stage Only the Comment (Line 3) - Interactive Staging
```bash
git add -p hello.sh
# Type 's' to split chunks if needed
# Type 'y' to stage the comment chunk
# Type 'n' to skip other chunks
```

---

## First Commit - Comment Only
```bash
git commit -m "Add default parameter comment"
```

---

## Stage Remaining Changes (Lines 4-5)
```bash
git add hello.sh
```

---

## Second Commit - Variable and Echo Changes
```bash
git commit -m "Update to use default parameter and variable"
```

---

## Verify Clean State
```bash
git status
```

---

## View Commit History
```bash
git log
```

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `mkdir hello` | Create hello directory |
| `cd hello` | Navigate to hello directory |
| `echo 'echo "Hello, World"' > hello.sh` | Create hello.sh with initial content |
| `cat hello.sh` | View file content |
| `git init` | Initialize Git repository |
| `git status` | Check repository status |
| `git add hello.sh` | Stage the file |
| `git commit -m "Initial commit: Add hello.sh with Hello World message"` | First commit |
| `git add -p hello.sh` | Interactive staging (split chunks) |
| `git commit -m "Add default parameter comment"` | Commit comment only |
| `git add hello.sh` | Stage remaining changes |
| `git commit -m "Update to use default parameter and variable"` | Commit variable changes |
| `git log` | View commit history |