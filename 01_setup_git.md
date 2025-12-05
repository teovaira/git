# Exercise 1: Setting Up Git

## Check Git Installation
```bash
git --version
```

---

## Configure Git Username
```bash
git config --global user.name "tvairakt"
```

---

## Configure Git Email
```bash
git config --global user.email "t.vairaktaris@gmail.com"
```

---

## Configure Default Branch Name
```bash
git config --global init.defaultBranch main
```

---

## Verify Configuration
```bash
# Show all global configuration
git config --global --list

# Show only user and branch settings
git config --global --list | grep -E "user|init.defaultBranch"
```

---

## Verification Results
```
user.name=tvairakt
user.email=t.vairaktaris@gmail.com
init.defaultBranch=main
```

---

## Command Summary Table

| Command | Purpose |
|---------|---------|
| `git --version` | Check Git installation |
| `git config --global user.name "tvairakt"` | Configure Git username |
| `git config --global user.email "t.vairaktaris@gmail.com"` | Configure Git email |
| `git config --global init.defaultBranch main` | Configure default branch name |
| `git config --global --list` | Show all global configuration |
| `git config --global --list \| grep -E "user\|init.defaultBranch"` | Show only user and branch settings |