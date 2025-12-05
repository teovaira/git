# Exercise 8: Blobs, Trees and Commits

## Exploring .git/ Directory

### Navigate to .git directory
```bash
cd ~/work/hello
ls -la .git/
```

### Examine subdirectories
```bash
# View objects directory (where Git stores everything)
ls -la .git/objects/

# View refs directory (branches and tags)
ls -la .git/refs/

# View HEAD file (current position)
cat .git/HEAD

# View config file (repository configuration)
cat .git/config
```

---

## Understanding .git/ Structure

**Key directories and files:**

- **objects/** - Git's object database (blobs, trees, commits)
- **refs/** - References (branches, tags)
  - **refs/heads/** - Local branches
  - **refs/tags/** - Tags
- **HEAD** - Points to current branch or commit
- **config** - Repository-specific configuration
- **index** - Staging area (binary file)
- **hooks/** - Scripts for Git events
- **info/** - Additional repository information
- **logs/** - Reflog data

---

## Find Latest Object Hash

### Get the latest commit hash
```bash
git log --oneline -1
# Shows: <hash> <message>
```

### Or get the hash directly
```bash
git rev-parse HEAD
```

### View the commit object type
```bash
git cat-file -t HEAD
# Output: commit
```

### View the commit object content
```bash
git cat-file -p HEAD
```

---

## Dump Directory Tree

### Get the tree hash from commit
```bash
# The commit shows a tree hash
git cat-file -p HEAD
# Look for: tree <hash>
```

### View the tree object
```bash
# Use the tree hash from above
git cat-file -p <tree-hash>
```

### Or view tree directly
```bash
git ls-tree HEAD
```

---

## Dump lib/ Directory Contents

### View lib directory tree
```bash
git ls-tree HEAD:lib
```

### Or using cat-file
```bash
# Get tree hash for lib/ from main tree
git cat-file -p HEAD | grep tree
# Then: git cat-file -p <main-tree-hash>
# Find the lib entry and its hash
# Then: git cat-file -p <lib-tree-hash>
```

---

## Dump hello.sh File Contents

### View hello.sh blob
```bash
git show HEAD:lib/hello.sh
```

### Or using cat-file
```bash
# Get blob hash from lib tree
git ls-tree HEAD:lib
# Look for hello.sh and its hash
# Then: git cat-file -p <blob-hash>
```

---

## Understanding Git Objects

### The Four Object Types

1. **blob** - File content (no filename, just data)
2. **tree** - Directory listing (filenames + blob/tree hashes)
3. **commit** - Snapshot pointer (tree hash + metadata)
4. **tag** - Named reference to commit (annotated tags only)

### Object Naming

- Objects identified by SHA-1 hash (40 hex characters)
- Stored in `.git/objects/`
- First 2 characters = subdirectory name
- Remaining 38 = filename
- Example: `abc123...` stored as `.git/objects/ab/c123...`

### Finding Object Location
```bash
# For commit abc1234567...
ls .git/objects/ab/c1234567...
```

---

## Useful Commands Summary

| Command | Purpose |
|---------|---------|
| `git cat-file -t <hash>` | Show object type |
| `git cat-file -p <hash>` | Show object content (pretty-print) |
| `git ls-tree <tree-ish>` | List tree contents |
| `git rev-parse <ref>` | Get hash for reference |
| `git show <ref>:<path>` | Show file at commit |

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `cd ~/work/hello` | Navigate to hello repository |
| `ls -la .git/` | List .git directory contents |
| `ls -la .git/objects/` | View objects directory |
| `ls -la .git/refs/` | View refs directory |
| `cat .git/HEAD` | View HEAD file |
| `cat .git/config` | View config file |
| `git log --oneline -1` | View last commit |
| `git rev-parse HEAD` | Get latest commit hash |
| `git cat-file -t HEAD` | Show object type of HEAD |
| `git cat-file -p HEAD` | Show object content of HEAD |
| `git cat-file -p <tree-hash>` | View tree object |
| `git ls-tree HEAD` | View tree directly |
| `git ls-tree HEAD:lib` | View lib directory tree |
| `git show HEAD:lib/hello.sh` | View hello.sh blob |

---