# Exercise 9: Branching

## Create and Switch to New Branch

### Create local branch named "greet"
```bash
git branch greet
```

### Switch to the greet branch
```bash
# Method 1: Traditional
git checkout greet

# Method 2: Modern
git switch greet
```

### Or create and switch in one command
```bash
# Traditional
git checkout -b greet

# Modern
git switch -c greet
```

### Verify current branch
```bash
git branch
# Or
git status
```

---

## Create greeter.sh in lib Directory

### Create the file
```bash
cat > lib/greeter.sh << 'EOF'
#!/bin/bash

Greeter() {
    who="$1"
    echo "Hello, $who"
}
EOF
```

### Make it executable (optional but good practice)
```bash
chmod +x lib/greeter.sh
```

### Stage and commit
```bash
git add lib/greeter.sh
git commit -m "Add greeter.sh with Greeter function"
```

---

## Update lib/hello.sh

### Edit lib/hello.sh to use greeter.sh
```bash
cat > lib/hello.sh << 'EOF'
#!/bin/bash

source lib/greeter.sh

name="$1"
if [ -z "$name" ]; then
    name="World"
fi

Greeter "$name"
EOF
```

### Stage and commit
```bash
git add lib/hello.sh
git commit -m "Update hello.sh to use Greeter function"
```

---

## Update Makefile

### Add comment to Makefile
```bash
cat > Makefile << 'EOF'
# Ensure it runs the updated lib/hello.sh file
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
EOF
```

**Remember:** Use TAB before `bash ${TARGET}`

### Stage and commit
```bash
git add Makefile
git commit -m "Add comment to Makefile"
```

---

## Compare Branches

### Switch back to main branch
```bash
git checkout main
# Or
git switch main
```

### Compare files between branches
```bash
# Show differences in Makefile
git diff main greet -- Makefile

# Show differences in hello.sh
git diff main greet -- lib/hello.sh

# Show if greeter.sh exists
git diff main greet -- lib/greeter.sh
```

### View file from greet branch while on main
```bash
git show greet:Makefile
git show greet:lib/hello.sh
git show greet:lib/greeter.sh
```

---

## Create README.md on Main Branch

### Create README.md
```bash
cat > README.md << 'EOF'
This is the Hello World example from the git project.
EOF
```

### Stage and commit
```bash
git add README.md
git commit -m "Add README.md"
```

---

## Draw Commit Tree Diagram

### View commit history with graph
```bash
git log --oneline --graph --all --decorate
```

### Alternative: More detailed view
```bash
git log --graph --all --decorate --oneline
```

### See divergence clearly
```bash
# Show both branches
git log --oneline --graph --all

# Show only last few commits
git log --oneline --graph --all -10
```

---

## Understanding Branches

**Key concepts:**

1. **Branch = movable pointer to a commit**
2. **HEAD = pointer to current branch**
3. **Branches are cheap** (just 41 bytes - a hash + newline!)
4. **Creating branches doesn't copy files**

**Visualization:**
```
main:  [A] → [B] → [C] → [D]
                    ↓
                  greet → [E] → [F] → [G]
```

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `git branch greet` | Create greet branch |
| `git checkout greet` | Switch to greet branch (traditional) |
| `git switch greet` | Switch to greet branch (modern) |
| `git checkout -b greet` | Create and switch to greet (traditional) |
| `git switch -c greet` | Create and switch to greet (modern) |
| `git branch` | List branches |
| `git status` | Check current branch |
| `cat > lib/greeter.sh << 'EOF'` | Create greeter.sh |
| `chmod +x lib/greeter.sh` | Make greeter.sh executable |
| `git add lib/greeter.sh` | Stage greeter.sh |
| `git commit -m "Add greeter.sh with Greeter function"` | Commit greeter.sh |
| `git add lib/hello.sh` | Stage hello.sh |
| `git commit -m "Update hello.sh to use Greeter function"` | Commit hello.sh changes |
| `git add Makefile` | Stage Makefile |
| `git commit -m "Add comment to Makefile"` | Commit Makefile |
| `git diff main greet -- Makefile` | Compare Makefile between branches |
| `git show greet:Makefile` | View Makefile from greet branch |
| `git add README.md` | Stage README.md |
| `git commit -m "Add README.md"` | Commit README.md |
| `git log --oneline --graph --all --decorate` | View commit tree diagram |

---