# Exercise 6: Changed Your Mind?

## Scenario 1: Reverting Changes Before Staging

### Make unwanted changes to hello.sh

Edit hello.sh and add unwanted comment:
```bash
#!/bin/bash

# This is a bad comment. We want to revert it.
name=${1:-"World"}

echo "Hello, $name"
```

### Check status
```bash
git status
```

### Revert changes (discard modifications)
```bash
# Modern way (Git 2.23+)
git restore hello.sh

# Traditional way
git checkout -- hello.sh
```

### Verify reversion
```bash
cat hello.sh
git status
```

---

## Scenario 2: Staging and Cleaning (Undo After Staging)

### Make unwanted changes

Edit hello.sh:
```bash
#!/bin/bash

# This is an unwanted but staged comment
name=${1:-"World"}

echo "Hello, $name"
```

### Stage the changes
```bash
git add hello.sh
git status
```

### Unstage the changes
```bash
# Modern way (Git 2.23+)
git restore --staged hello.sh

# Traditional way
git reset HEAD hello.sh
```

### Now discard the changes from working directory
```bash
git restore hello.sh
# Or: git checkout -- hello.sh
```

### Verify clean state
```bash
cat hello.sh
git status
```

---

## Scenario 3: Committing and Reverting (Undo After Commit)

### Make unwanted changes

Edit hello.sh:
```bash
#!/bin/bash

# This is an unwanted but committed change
name=${1:-"World"}

echo "Hello, $name"
```

### Stage and commit
```bash
git add hello.sh
git commit -m "Add unwanted comment (oops)"
```

### View the commit
```bash
git log --oneline -3
```

### Revert the commit (creates new commit that undoes it)
```bash
git revert HEAD
# This opens editor - save and close to confirm
```

### Verify the reversion
```bash
cat hello.sh
git log --oneline -4
```

---

## Scenario 4: Tagging and Removing Commits

### Tag the latest commit as "oops"
```bash
git tag oops
```

### View current state
```bash
git log --oneline --decorate
```

### Remove commits after v1 (reset to v1)
```bash
# Move HEAD and branch to v1, discard all commits after it
git reset --hard v1
```

### Verify HEAD points to v1
```bash
git log --oneline --decorate -3
cat hello.sh
```

---

## Scenario 5: Displaying Logs with Deleted Commits

### Show reflog (includes "deleted" commits)
```bash
git reflog
```

### Find the "oops" commit

Look for the commit tagged "oops" in the reflog output.

### View that specific commit
```bash
git show oops
```

---

## Scenario 6: Cleaning Unreferenced Commits

### Current state: oops tag keeps commits alive
```bash
# Verify oops tag exists
git tag
# Shows: oops, v1, v1-beta

# Verify commits are reachable via tag
git log --oneline --all | grep "unwanted"
# Shows the "unwanted" commits
```

### Delete the "oops" tag to make commits unreferenced
```bash
git tag -d oops
```

### Verify tag is deleted
```bash
git tag
# Should only show: v1, v1-beta
```

### Expire reflog entries immediately
```bash
git reflog expire --expire=now --all
```

### Run garbage collection
```bash
git gc --prune=now --aggressive
```

### Try to find the commits in log
```bash
git log --oneline --all | grep "unwanted"
# Should return nothing (commits are gone!)
```

### Try to access the deleted "oops" tag
```bash
git show oops
# Should fail with: "fatal: ambiguous argument 'oops': unknown revision or path"
```

---

## Scenario 7: Adding Author Information

### Add author comment and commit

Edit hello.sh:
```bash
#!/bin/bash

# Default is World
# Author: Jim Weirich
name=${1:-"World"}

echo "Hello, $name"
```
```bash
git add hello.sh
git commit -m "Add author comment"
```

---

## Scenario 8: Amending Last Commit (Add Email)

### Update file with email

Edit hello.sh:
```bash
#!/bin/bash

# Default is World
# Author: Jim Weirich (jim@example.com)
name=${1:-"World"}

echo "Hello, $name"
```

### Amend the previous commit (don't create new one)
```bash
git add hello.sh
git commit --amend -m "Add author information with email"
```

### Verify
```bash
git log --oneline -2
git show HEAD
```

---

## Summary of Undo Commands

| Situation | Command | Effect |
|-----------|---------|--------|
| Changed file, not staged | `git restore <file>` | Discard changes |
| Changed file, already staged | `git restore --staged <file>` then `git restore <file>` | Unstage, then discard |
| Already committed | `git revert HEAD` | Create new commit that undoes it |
| Want to delete commits | `git reset --hard <commit>` | Move branch, delete commits |
| Fix last commit | `git commit --amend` | Replace last commit |

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `git status` | Check repository status |
| `git restore hello.sh` | Discard unstaged changes (modern) |
| `git checkout -- hello.sh` | Discard unstaged changes (traditional) |
| `git add hello.sh` | Stage changes |
| `git restore --staged hello.sh` | Unstage changes (modern) |
| `git reset HEAD hello.sh` | Unstage changes (traditional) |
| `git commit -m "message"` | Commit changes |
| `git log --oneline -3` | View last 3 commits |
| `git revert HEAD` | Revert last commit (creates new commit) |
| `git tag oops` | Tag current commit as oops |
| `git log --oneline --decorate` | View log with tags/branches |
| `git reset --hard v1` | Reset to v1 tag (discard commits) |
| `git reflog` | View reference log (includes deleted commits) |
| `git show oops` | Show commit tagged as oops |
| `git tag -d oops` | Delete oops tag |
| `git reflog expire --expire=now --all` | Expire reflog entries |
| `git gc --prune=now --aggressive` | Run garbage collection |
| `git commit --amend -m "message"` | Amend last commit |

---