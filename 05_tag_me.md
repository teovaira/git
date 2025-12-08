# Exercise 5: TAG Me

## Tag Current Version as v1
```bash
git tag v1
```

---

## Verify Tag Was Created
```bash
git tag
```

---

## Tag Previous Version as v1-beta

### Method 1: Using Relative Reference
```bash
# HEAD~1 means "one commit before HEAD"
git tag v1-beta HEAD~1
```
---

## Navigate Between Tagged Versions

### Switch to v1-beta
```bash
# Using git checkout
git checkout v1-beta

# Or using git switch
git switch --detach v1-beta

```

### Switch to v1
```bash
# Using git checkout
git checkout v1

# Or using git switch
git switch --detach v1

```

### Return to main
```bash
git checkout main
# Or
git switch main
```

---

## List All Tags
```bash
# Simple list
git tag

# List with pattern
git tag -l "v*"

# Show tag details
git show v1
```

---

## Understanding Tags

**Lightweight tags:** Simple pointers to commits (what we're creating)
**Annotated tags:** Include tag name, date, message (for releases)

To create annotated tag:
```bash
git tag -a v1.0 -m "Release version 1.0"
```

---

## Deleting Tags

### Delete Local Tag
```bash
git tag -d tagname
```

### Delete Remote Tag

**Traditional method:**
```bash
git push origin :tagname
```

**Modern method (recommended):**
```bash
git push origin --delete tagname
```

**Note:** The traditional `:tagname` syntax means "push nothing to tagname" on the remote, effectively deleting it. The modern `--delete` flag is more explicit and easier to understand.

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `git tag v1` | Tag current version as v1 |
| `git tag` | List all tags |
| `git tag v1-beta HEAD~1` | Tag previous version as v1-beta |
| `git checkout v1-beta` | Switch to v1-beta (traditional) |
| `git switch --detach v1-beta` | Switch to v1-beta (modern) |
| `git checkout v1` | Switch to v1 (traditional) |
| `git switch --detach v1` | Switch to v1 (modern) |
| `git checkout main` | Return to main (traditional) |
| `git switch main` | Return to main (modern) |
| `git tag -l "v*"` | List tags with pattern |
| `git show v1` | Show tag details |
| `git tag -a v1.0 -m "Release version 1.0"` | Create annotated tag |
| `git tag -d tagname` | Delete local tag |
| `git push origin :tagname` | Delete remote tag (traditional) |
| `git push origin --delete tagname` | Delete remote tag (modern, recommended) |

---