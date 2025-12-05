# Exercise 12: Bare Repositories

## What is a Bare Repository?

A bare repository:
- Contains ONLY Git database (no working directory)
- Cannot make commits directly (no files to edit)
- Used as central repository for collaboration
- Convention: named with .git extension
- What GitHub/GitLab/Bitbucket use internally

**Purpose:** Central storage and sharing point

---

## Why Bare Repositories are Needed

**Problem with pushing to non-bare repository:**
- If you push to a repository with working directory
- The working directory becomes out of sync
- Files don't match what's in Git
- Very confusing!

**Solution:**
- Use bare repository as central hub
- Everyone pushes to bare repo
- Everyone pulls from bare repo
- Bare repo never has working directory to get out of sync

---

## Create Bare Repository

### Navigate to work directory
```bash
cd ~/work
```

### Create bare repository from hello
```bash
git clone --bare hello hello.git
```

**Alternative method:**
```bash
mkdir hello.git
cd hello.git
git init --bare
cd ..
```

### Verify bare repository
```bash
ls hello.git/
```

**Should see Git internals directly (no working files):**
- `HEAD`, `config`, `objects/`, `refs/`, etc.

---

## Add Bare Repository as Remote

### Navigate to original hello repository
```bash
cd ~/work/hello
```

### Add bare repository as remote named "shared"
```bash
git remote add shared ~/work/hello.git
```

**Or with full path:**
```bash
git remote add shared /home/yourname/work/hello.git
```

### Verify remote added
```bash
git remote -v
```

**Should show:**
```
shared  /home/yourname/work/hello.git (fetch)
shared  /home/yourname/work/hello.git (push)
```

---

## Update README and Push to Shared

### Modify README.md
```bash
cat > README.md << 'EOF'
This is the Hello World example from the git project.
(Changed in the original and pushed to shared)
EOF
```

### Commit the change
```bash
git add README.md
git commit -m "Update README for shared repository"
```

### Push to shared repository
```bash
git push shared main
```

**If prompted, push greet too:**
```bash
git push shared greet
```

**Or push all branches:**
```bash
git push shared --all
```

---

## Pull Changes in Cloned Repository

### Navigate to cloned_hello
```bash
cd ~/work/cloned_hello
```

### Add shared repository as remote
```bash
git remote add shared ~/work/hello.git
```

### Fetch from shared
```bash
git fetch shared
```

### View what was fetched
```bash
git log --oneline --all -10
```

### Merge shared/main into main
```bash
git merge shared/main
```

### Verify README updated
```bash
cat README.md
```

**Should show:** `(Changed in the original and pushed to shared)`

---

## Understanding the Workflow

**Three repositories:**

1. **hello** (original, with working directory)
   - Can edit files
   - Pushes to shared

2. **hello.git** (bare, central)
   - No working directory
   - Receives pushes
   - Source for pulls

3. **cloned_hello** (clone, with working directory)
   - Can edit files
   - Pulls from shared

**Workflow:**
```
hello → (push) → hello.git ← (pull) ← cloned_hello
```

---

## Verify in Bare Repository

### Navigate to bare repository
```bash
cd ~/work/hello.git
```

### Try to see working files
```bash
ls
```

**No hello.sh, no Makefile!** Just Git internals!

### View commits in bare repository
```bash
git log --oneline -10
```

**Shows all commits!** The history is there, just no working directory.

---

## Practical Bare Repository Commands

### Clone from bare repository
```bash
cd ~/work
git clone hello.git another_clone
```

### Push to bare repository
```bash
cd hello
git push shared main
```

### Pull from bare repository
```bash
cd cloned_hello
git pull shared main
```

---

## Real-World Equivalent

**What you just built locally:**
```
Developer 1 (hello)
     ↓ push
Central Server (hello.git) ← GitHub/GitLab is essentially this
     ↑ pull
Developer 2 (cloned_hello)
```

**In real world:**
```
Your laptop
     ↓ git push
GitHub (bare repository)
     ↑ git pull
Teammate's laptop
```

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `cd ~/work` | Navigate to work directory |
| `git clone --bare hello hello.git` | Create bare repository from hello |
| `ls hello.git/` | View bare repository contents |
| `cd ~/work/hello` | Navigate to original hello repository |
| `git remote add shared ~/work/hello.git` | Add bare repo as remote named shared |
| `git remote -v` | Verify remote added |
| `cat > README.md << 'EOF'` | Modify README.md |
| `git add README.md` | Stage README.md |
| `git commit -m "Update README for shared repository"` | Commit changes |
| `git push shared main` | Push main to shared |
| `git push shared greet` | Push greet to shared |
| `git push shared --all` | Push all branches to shared |
| `cd ~/work/cloned_hello` | Navigate to cloned_hello |
| `git remote add shared ~/work/hello.git` | Add shared remote |
| `git fetch shared` | Fetch from shared |
| `git log --oneline --all -10` | View fetched commits |
| `git merge shared/main` | Merge shared/main into main |
| `cat README.md` | Verify README updated |
| `cd ~/work/hello.git` | Navigate to bare repository |
| `ls` | Try to see working files (none!) |
| `git log --oneline -10` | View commits in bare repo |
| `git clone hello.git another_clone` | Clone from bare repository |

---