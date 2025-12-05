# Exercise 7: Move It

## Move hello.sh to lib Directory

### Create lib directory
```bash
mkdir lib
```

### Move hello.sh using Git (tracks as rename)
```bash
git mv hello.sh lib/hello.sh
```

### Check status
```bash
git status
```

### Commit the move
```bash
git commit -m "Move hello.sh to lib directory"
```

### Verify the move
```bash
ls -la
ls -la lib/
git log --oneline -1
```

---

## Create Makefile in Root Directory

### Create the Makefile
```bash
cat > Makefile << 'EOF'
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
EOF
```

Or create manually with text editor:
```makefile
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
```

**IMPORTANT:** Makefile requires TAB indentation (not spaces) before `bash ${TARGET}`

### Verify Makefile content
```bash
cat Makefile
```

### Test the Makefile
```bash
make run
# Should execute: bash lib/hello.sh
```

### Stage and commit Makefile
```bash
git add Makefile
git commit -m "Add Makefile to run hello.sh script"
```
---

## Understanding git mv

**What git mv does:**
```bash
git mv hello.sh lib/hello.sh
```

**Is equivalent to:**
```bash
mv hello.sh lib/hello.sh
git add lib/hello.sh
git rm hello.sh
```

**Git tracks this as a RENAME, preserving file history!**

---

## Makefile Syntax Notes

- **TARGET variable:** Stores path to script
- **run:** Target name (what you type after `make`)
- **Indentation:** MUST use TAB character (not spaces)
- **${TARGET}:** References the variable
- **To run:** `make run` or just `make` (if run is first target)

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `mkdir lib` | Create lib directory |
| `git mv hello.sh lib/hello.sh` | Move hello.sh to lib (Git tracks as rename) |
| `git status` | Check repository status |
| `git commit -m "Move hello.sh to lib directory"` | Commit the move |
| `ls -la` | List files in current directory |
| `ls -la lib/` | List files in lib directory |
| `git log --oneline -1` | View last commit |
| `cat > Makefile << 'EOF'` | Create Makefile with heredoc |
| `cat Makefile` | View Makefile content |
| `make run` | Execute Makefile run target |
| `git add Makefile` | Stage Makefile |
| `git commit -m "Add Makefile to run hello.sh script"` | Commit Makefile |

---