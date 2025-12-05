# Exercise 11: Local and Remote Repositories

## Clone the hello Repository

### Navigate to work directory
```bash
cd ~/work
```

### Clone hello as cloned_hello (local clone)
```bash
git clone hello cloned_hello
```

**Note:** This clones locally, not from a remote server.

### Navigate into cloned repository
```bash
cd cloned_hello
```

---

## Show Logs for Cloned Repository
```bash
git log --oneline -10
```

**Should show same history as original hello repository**

---

## Display Remote Repository Information

### Show remote name
```bash
git remote
```

**Output:** `origin`

### Show more information about remote
```bash
git remote -v
```

**Output:** Shows fetch and push URLs

### Even more detail
```bash
git remote show origin
```

**Shows:** Remote branches, tracking info, push/pull configuration

---

## List All Remote and Local Branches

### List local branches
```bash
git branch
```

### List remote-tracking branches
```bash
git branch -r
```

### List all branches (local and remote)
```bash
git branch -a
```

---

## Make Changes in Original Repository

### Go back to original repository
```bash
cd ~/work/hello
```

### Update README.md
```bash
cat > README.md << 'EOF'
This is the Hello World example from the git project.
(changed in the original)
EOF
```

### Commit the change
```bash
git add README.md
git commit -m "Update README in original repository"
```

---

## Fetch Changes in Cloned Repository

### Navigate to cloned repository
```bash
cd ~/work/cloned_hello
```

### Fetch changes from remote
```bash
git fetch origin
```

### Display logs (includes fetched commits)
```bash
git log --oneline --all -10
```

**You should see the new commit from hello repository!**

### Check current README
```bash
cat README.md
```

**Still shows old version!** Fetch downloads but doesn't merge.

---

## Merge Remote Changes into Local Branch

### Merge origin/main into local main
```bash
git merge origin/main
```

**Or use the tracking branch:**
```bash
git merge
```

### Verify README updated
```bash
cat README.md
```

**Should now show:** `(changed in the original)`

---

## Add Local Branch Tracking Remote Branch

### Check remote branches
```bash
git branch -r
```

**Should show:** `origin/greet` (if greet was pushed)

### Create local greet branch tracking origin/greet
```bash
git branch greet origin/greet
```

**Or create and switch:**
```bash
git checkout -b greet origin/greet
# Or modern way:
git switch -c greet origin/greet
```

### Verify tracking
```bash
git branch -vv
```

**Shows which local branches track which remote branches**

---

## Add Remote and Push Branches

### Go back to original repository
```bash
cd ~/work/hello
```

### Add a remote (we'll create a bare repo later, for now simulate)

**Note:** In real workflow, you'd add GitHub/GitLab URL here.
```bash
# We'll do this properly in next exercise with bare repo
# For now, understand the concept:
git remote add origin <url>
```

### Push main branch
```bash
git push origin main
```

### Push greet branch
```bash
git push origin greet
```

### Push all branches
```bash
git push origin --all
```

---

## Single Command Equivalent

**Question for audit:** What single command does the same as fetch + merge?

**Answer:**
```bash
git pull
```

**Breakdown:**
- `git pull` = `git fetch` + `git merge`
- Fetches changes from remote
- Automatically merges into current branch

**Can also specify:**
```bash
git pull origin main
```

---

## Understanding Remote Tracking

**Local branch** → Can track → **Remote branch**

**Example:**
```
Local main → tracks → origin/main
```

**When tracking is set up:**
- `git pull` knows where to pull from
- `git push` knows where to push to
- `git status` shows if you're ahead/behind

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `cd ~/work` | Navigate to work directory |
| `git clone hello cloned_hello` | Clone hello as cloned_hello |
| `cd cloned_hello` | Navigate to cloned repository |
| `git log --oneline -10` | View commit history |
| `git remote` | Show remote name |
| `git remote -v` | Show remote URLs |
| `git remote show origin` | Show detailed remote info |
| `git branch` | List local branches |
| `git branch -r` | List remote-tracking branches |
| `git branch -a` | List all branches |
| `cd ~/work/hello` | Go to original repository |
| `cat > README.md << 'EOF'` | Update README.md |
| `git add README.md` | Stage README.md |
| `git commit -m "Update README in original repository"` | Commit changes |
| `git fetch origin` | Fetch changes from remote |
| `git log --oneline --all -10` | View all commits |
| `cat README.md` | Check current README |
| `git merge origin/main` | Merge remote changes |
| `git branch greet origin/greet` | Create local branch tracking remote |
| `git checkout -b greet origin/greet` | Create and switch to tracking branch |
| `git switch -c greet origin/greet` | Create and switch (modern) |
| `git branch -vv` | Verify tracking relationships |
| `git pull` | Fetch and merge (equivalent to fetch + merge) |
| `git push origin main` | Push main branch |
| `git push origin greet` | Push greet branch |
| `git push origin --all` | Push all branches |

---