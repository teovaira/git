# Exercise 4: Check it Out

## View Current hello.sh Content
```bash
cat hello.sh
```

---

## Restore First Snapshot (Root Commit)
```bash
# First, find the first commit hash
git log --oneline

# Checkout the first commit (replace with your actual hash)
git checkout <first-commit-hash>

# Print the content
cat hello.sh
```

---

## Restore Second Recent Snapshot
```bash
# Find the second-to-last commit hash
git log --oneline

# Checkout that commit (replace with your actual hash)
git checkout <second-to-last-commit-hash>

# Print the content
cat hello.sh
```

---

## Return to Latest Version (Without Using Hash)

### Method 1: Using git checkout (traditional)
```bash
git checkout main

# Print the content to verify
cat hello.sh
```

### Method 2: Using git switch (newer, recommended)
```bash
git switch main

# Print the content to verify
cat hello.sh
```

**Note:** `git switch` was introduced in Git 2.23 (2019) as a clearer alternative to `git checkout` for switching branches. It's more intuitive and safer because it only switches branches, while `git checkout` has multiple purposes.

---

## Alternative Approaches for Checking Out Commits

### Using git checkout (traditional approach)
```bash
# Checkout specific commit by hash
git checkout <commit-hash>

# Return to branch
git checkout main
```

### Using git switch (newer approach)
```bash
# Checkout specific commit by hash (requires --detach flag)
git switch --detach <commit-hash>

# Return to branch
git switch main
```

**Why use git switch?**
- More explicit and less confusing
- Separates branch switching from other checkout operations
- `--detach` flag makes it clear you're entering detached HEAD state
- Recommended for modern Git workflows

---

## Understanding Detached HEAD State

When you checkout a specific commit (not a branch), you enter "detached HEAD" state. This is normal for viewing history. To return to normal, checkout a branch name (like main).

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `cat hello.sh` | View current hello.sh content |
| `git log --oneline` | Find commit hashes |
| `git checkout <first-commit-hash>` | Checkout first commit (traditional) |
| `git switch --detach <first-commit-hash>` | Checkout first commit (modern) |
| `git checkout <second-to-last-commit-hash>` | Checkout second-to-last commit (traditional) |
| `git switch --detach <second-to-last-commit-hash>` | Checkout second-to-last commit (modern) |
| `git checkout main` | Return to latest version (traditional) |
| `git switch main` | Return to latest version (modern, recommended) |

---