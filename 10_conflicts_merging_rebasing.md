# Exercise 10: Conflicts, Merging and Rebasing

## Merge Main into Greet Branch

### Switch to greet branch
```bash
git switch greet
```

### Merge main into greet
```bash
git merge main
```

**Expected:** Fast-forward or merge commit (should succeed without conflicts)

### Verify the merge
```bash
git log --oneline --graph --all -5
```

---

## Create Conflict: Modify hello.sh on Main

### Switch to main branch
```bash
git switch main
```

### Modify lib/hello.sh on main
```bash
cat > lib/hello.sh << 'EOF'
#!/bin/bash

echo "What's your name"
read my_name

echo "Hello, $my_name"
EOF
```

### Stage and commit
```bash
git add lib/hello.sh
git commit -m "Change hello.sh to interactive version"
```

---

## Attempt to Merge Main into Greet (Conflict!)

### Switch to greet branch
```bash
git switch greet
```

### Attempt merge (will conflict!)
```bash
git merge main
```

**Expected output:**
```
Auto-merging lib/hello.sh
CONFLICT (content): Merge conflict in lib/hello.sh
Automatic merge failed; fix conflicts and then commit the result.
```

### Check status
```bash
git status
```

---

## Resolve the Conflict - Accept Main Branch Changes

### View the conflict
```bash
cat lib/hello.sh
```

**You'll see conflict markers:**
```
<<<<<<< HEAD
(greet branch version)
=======
(main branch version)
>>>>>>> main
```

### Resolve by accepting main branch version

**Edit lib/hello.sh to keep only main's version:**
```bash
cat > lib/hello.sh << 'EOF'
#!/bin/bash

echo "What's your name"
read my_name

echo "Hello, $my_name"
EOF
```

### Stage the resolved file
```bash
git add lib/hello.sh
```

### Check status
```bash
git status
```

### Complete the merge
```bash
git commit -m "Merge main into greet, accept main's hello.sh changes"
```

---

## Go Back Before Initial Merge

### Find the commit before merge
```bash
git log --oneline --graph --all
```

Find the commit on greet BEFORE the first merge from main.

### Reset greet to before merge
```bash
# Find the commit hash before the merge
git reset --hard <commit-hash-before-first-merge>
```

**Or use reflog to find it:**
```bash
git reflog
# Find: "commit: Add comment to Makefile" or similar
git reset --hard <hash>
```

---

## Rebase Greet Branch onto Main

### Ensure you're on greet
```bash
git switch greet
```

### Rebase greet onto main
```bash
git rebase main
```

**Expected:** Conflict on lib/hello.sh

### Check status during rebase
```bash
git status
```

### Resolve conflict (accept main's version)
```bash
cat > lib/hello.sh << 'EOF'
#!/bin/bash

echo "What's your name"
read my_name

echo "Hello, $my_name"
EOF
```

### Stage the resolved file
```bash
git add lib/hello.sh
```

### Continue the rebase
```bash
git rebase --continue
```

**Repeat resolve/stage/continue for each conflicting commit if needed**

### View the result
```bash
git log --oneline --graph --all
```

---

## Merge Greet into Main

### Switch to main
```bash
git switch main
```

### Merge greet into main
```bash
git merge greet
```

**Expected:** Fast-forward merge (because greet is ahead and linear)

### Verify
```bash
git log --oneline --graph --all -10
```

---

## Understanding Fast-Forwarding

**Fast-forward merge:**
- Happens when target branch hasn't diverged
- Just moves branch pointer forward
- No merge commit created
- Linear history maintained

**Example:**
```
Before:
main:  [A] → [B]
              ↓
            greet → [C] → [D]

After git merge greet (on main):
main, greet:  [A] → [B] → [C] → [D]
```

---

## Merging vs Rebasing

### Merge:
- Creates merge commit
- Preserves complete history
- Shows when branches were integrated
- Non-linear history (shows divergence)
- Safe for public/shared branches

**Structure:**
```
[A] → [B] → [D] ← main
       ↓     ↗
      [C] ← greet
```

### Rebase:
- Rewrites commit history
- Creates linear history
- Replays commits on new base
- Changes commit hashes
- **NEVER rebase public/shared branches!**

**Structure:**
```
[A] → [B] → [C'] → [D'] ← greet
      ↑
    main
```

---

## When to Use Each

**Use Merge:**
- Integrating feature branches into main
- Working with public/shared branches
- Want to preserve exact history
- Multiple people working on same branch

**Use Rebase:**
- Updating feature branch with main's changes
- Cleaning up local commit history
- Want linear, clean history
- Working on private branches only

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `git switch greet` | Switch to greet branch |
| `git merge main` | Merge main into greet |
| `git log --oneline --graph --all -5` | View merge result |
| `git switch main` | Switch to main branch |
| `cat > lib/hello.sh << 'EOF'` | Modify hello.sh |
| `git add lib/hello.sh` | Stage hello.sh |
| `git commit -m "Change hello.sh to interactive version"` | Commit changes |
| `git status` | Check conflict status |
| `cat lib/hello.sh` | View conflict markers |
| `git add lib/hello.sh` | Stage resolved file |
| `git commit -m "Merge main into greet, accept main's hello.sh changes"` | Complete merge |
| `git reflog` | View reflog to find commits |
| `git reset --hard <commit-hash>` | Reset to specific commit |
| `git rebase main` | Rebase greet onto main |
| `git rebase --continue` | Continue rebase after resolving |
| `git rebase --abort` | Abort rebase operation |
| `git merge greet` | Merge greet into main (fast-forward) |

---