# Exercise 3: History

## Show History of Working Directory
```bash
cd ~/work/hello
git log
```

---

## Show One-Line History (Condensed View)
```bash
git log --oneline
```

---

## Controlled Entries - Last 2 Entries
```bash
git log -n 2
```

Or:
```bash
git log -2
```

---

## Controlled Entries - Commits from Last 5 Minutes
```bash
git log --since="5 minutes ago"
```

Or:
```bash
git log --after="5 minutes ago"
```

---

## Personalized Format
```bash
git log --pretty=format:"%h %ad | %s%d [%an]" --date=short
```

Expected output format:
```
* e4e3645 2023-06-10 | Added a comment (HEAD -> main) [John Doe]
```

Breaking down the format:
- `%h` = Abbreviated commit hash
- `%ad` = Author date
- `%s` = Commit subject (message)
- `%d` = Ref names (branches, tags)
- `%an` = Author name
- `--date=short` = Date in YYYY-MM-DD format

---

## Alternative: Graph View with Decorations
```bash
git log --oneline --decorate --graph --all
```

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `git log` | Show full commit history |
| `git log --oneline` | Show condensed one-line history |
| `git log -n 2` | Show last 2 commits |
| `git log -2` | Show last 2 commits (alternative) |
| `git log --since="5 minutes ago"` | Show commits from last 5 minutes |
| `git log --after="5 minutes ago"` | Show commits after specified time |
| `git log --pretty=format:"%h %ad \| %s%d [%an]" --date=short` | Show personalized format |
| `git log --oneline --decorate --graph --all` | Show graph view with decorations |

---