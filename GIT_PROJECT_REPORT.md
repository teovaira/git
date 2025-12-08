# Git Project - Complete Learning Documentation

**Student:** Theodore Vairaktaris
**Institution:** Zone01 Athens
**Project:** Git Fundamentals 
**Date Started:** December 1, 2025

---

## Overview

This document chronicles my complete journey learning Git fundamentals. Each section documents the process, challenges faced, solutions implemented, and key lessons learned.

**Evaluation Note:** This documentation accompanies the commit history and individual exercise command files.

## Table of Contents

1. [Exercise 1: Setting Up Git](#exercise-1-setting-up-git) → [Commands](01_setup_git.md)
2. [Exercise 2: Git Commits to Commit](#exercise-2-git-commits-to-commit) → [Commands](02_git_commits.md)
3. [Exercise 3: History](#exercise-3-history) → [Commands](03_history.md)
4. [Exercise 4: Check it Out](#exercise-4-check-it-out) → [Commands](04_check_it_out.md)
5. [Exercise 5: TAG Me](#exercise-5-tag-me) → [Commands](05_tag_me.md)
6. [Exercise 6: Changed Your Mind](#exercise-6-changed-your-mind) → [Commands](06_changed_your_mind.md)
7. [Exercise 7: Move It](#exercise-7-move-it) → [Commands](07_move_it.md)
8. [Exercise 8: Blobs, Trees and Commits](#exercise-8-blobs-trees-and-commits) → [Commands](08_blobs_trees_commits.md)
9. [Exercise 9: Branching](#exercise-9-branching) → [Commands](09_branching.md)
10. [Exercise 10: Conflicts, Merging and Rebasing](#exercise-10-conflicts-merging-and-rebasing) → [Commands](10_conflicts_merging_rebasing.md)
11. [Exercise 11: Local and Remote Repositories](#exercise-11-local-and-remote-repositories) → [Commands](11_local_remote_repositories.md)
12. [Exercise 12: Bare Repositories](#exercise-12-bare-repositories) → [Commands](12_bare_repositories.md)

---

## Exercise 1: Setting Up Git

**Reference:** [Detailed Commands](01_setup_git.md)
**Date Completed:** December 1, 2025

### Objective
Install and configure Git with proper username and email for commit attribution.

### Process Followed

1. **Verified Git Installation:**
   - Checked if Git was already installed on my system
   - Confirmed version information

2. **Configured Global User Information:**
   - Set username for commit attribution
   - Set email address for commit identification
   - These settings apply to all repositories on my machine

3. **Configured Default Branch Name:**
   - Changed default branch from "master" to "main"
   - This aligns with modern Git conventions and the project specifications

4. **Verified Configuration:**
   - Listed all global settings
   - Confirmed user information and default branch settings were correct

### Commands Summary
(See detailed commands in `01_setup_git.md`)

### Challenges Faced
- **Challenge 1:** Understanding the difference between global and local configuration
  - **Solution:** Researched Git documentation and learned that `--global` applies system-wide while local config (without --global) applies only to the current repository
  - **Lesson Learned:** Global config is stored in `~/.gitconfig`, while local config is in `.git/config` within each repository

- **Challenge 2:** Deciding on branch naming convention
  - **Solution:** Project specs reference "main" branch, so configured this as default
  - **Lesson Learned:** Industry is moving from "master" to "main" as the default branch name

### Key Concepts Learned

1. **Git Configuration Hierarchy:**
   - System level: Affects all users on the computer
   - Global level: Affects all repositories for current user
   - Local level: Affects only the current repository

2. **Why User Information Matters:**
   - Every commit records who made the change
   - Essential for collaboration and accountability
   - Cannot make commits without this information

3. **Configuration Verification:**
   - Always verify settings after configuration
   - Use `git config --list` to see all settings (local config)
   - Use `git config --global --list` to see all settings (global config)
   - Use `git config <key>` to see specific setting

### Outcome
✅ Git successfully configured and ready for use. All settings verified and documented.

---

## Exercise 2: Git Commits to Commit

**Reference:** [Detailed Commands](02_git_commits.md)
**Date Completed:** December 1, 2025

### Objective
Learn the fundamental Git workflow: initialize a repository, stage changes, make commits, and understand the three-stage architecture (Working Directory → Staging Area → Repository).

### Process Followed

1. **Created Project Structure:**
   - Created `hello` subdirectory within `work`
   - This will contain our Git repository

2. **Created Initial File:**
   - Created `hello.sh` with simple echo command
   - Used command-line to create file quickly

3. **Initialized Git Repository:**
   - Ran `git init` to create `.git` directory
   - Repository starts with "main" branch (due to our global config)

4. **Used git status - First Time:**
   - Saw "Untracked files" - Git sees the file but isn't tracking it
   - This is a critical diagnostic tool I'll use constantly

5. **Staged the File:**
   - Used `git add` to move file to staging area
   - Checked status again to see "Changes to be committed"

6. **Made First Commit:**
   - Used `git commit -m "message"` to save snapshot
   - Verified working tree is clean

7. **Modified File - Second Change:**
   - Added shebang line (`#!/bin/bash`)
   - Added parameter support (`$1`)
   - Staged and committed in one workflow

8. **Modified File - Third Change (Complex):**
   - Added comment and default parameter logic
   - Used interactive staging (`git add -p`) to split changes
   - Made TWO separate commits from ONE file modification

9. **Verified History:**
   - Used `git log` to see all 4 commits
   - Each commit has unique hash, author, date, message

### Commands Summary
(See detailed commands in `02_git_commits.md`)

### Challenges Faced

- **Challenge 1:** Understanding why we need a staging area
  - **Initial Thought:** Why not just commit directly?
  - **Solution:** Researched and realized staging gives control over what goes in each commit
  - **Lesson Learned:** Staging area allows granular commits - you can commit only PART of your changes

- **Challenge 2:** Making two commits from one file modification
  - **Problem:** How to stage only specific lines?
  - **Solution:** Used `git add -p` (patch mode) for interactive staging
  - **Lesson Learned:** This is crucial for clean commit history - each commit should be one logical change

- **Challenge 3:** Understanding what "clean working tree" means
  - **Confusion:** What does this phrase actually mean?
  - **Solution:** It means no uncommitted changes - everything is either committed or untracked
  - **Lesson Learned:** A clean working tree means you're in sync with your last commit

- **Challenge 4:** Writing good commit messages
  - **Initial Approach:** Wrote vague messages like "updated file"
  - **Solution:** Read Git documentation on commit message best practices
  - **Lesson Learned:** Messages should describe WHAT changed and WHY (not how - code shows how)

### Key Concepts Learned

1. **The Three-Stage Architecture:**
```
   Working Directory  →  (git add)  →  Staging Area  →  (git commit)  →  Repository
```
   - **Working Directory:** Your actual files on disk
   - **Staging Area (Index):** Preparation zone - what will go in next commit
   - **Repository (.git):** Permanent history of all commits

2. **Why Three Stages?**
   - Gives you precise control over commits
   - Can work on multiple features but commit them separately
   - Can review exactly what's going in next commit

3. **git status is Your Best Friend:**
   - Use it ALL THE TIME
   - Shows which stage your changes are in
   - Tells you exactly what to do next
   - I now use it after almost every command

4. **Commits are Snapshots, Not Diffs:**
   - Each commit is a complete snapshot of your project
   - Git is smart about storing them efficiently
   - You can jump to any commit and see the complete state

5. **Interactive Staging (`git add -p`):**
   - Allows staging specific chunks of changes
   - Essential for clean, logical commits
   - Can split large changes into multiple commits

6. **Commit Messages Matter:**
   - Future you (and others) will read these
   - Should be clear and descriptive
   - First line should be concise (<50 chars ideally)

7. **The .git Directory:**
   - Hidden directory created by `git init`
   - Contains entire repository history
   - Delete it = lose all history (working files remain)

### Bash Concepts Learned

- **`$1` Parameter:** First command-line argument passed to script
- **`${1:-"World"}` Syntax:** Default parameter - if `$1` is empty, use "World"
- **Shebang (`#!/bin/bash`):** Tells system which interpreter to use

### Outcome
✅ Successfully created repository with 4 commits demonstrating understanding of Git's three-stage workflow and commit granularity. Working tree clean. Ready to explore history in next exercise.

---

## Exercise 3: History

**Reference:** [Detailed Commands](03_history.md)
**Date Completed:** December 1, 2025

### Objective
Learn to view and navigate commit history using various `git log` options. Understand how to filter commits by count, time range, and customize output format.

### Process Followed

1. **Basic Log Command:**
   - Used `git log` to see full commit history
   - Observed default format: hash, author, date, message
   - Learned to exit with 'q'

2. **One-Line Format:**
   - Used `git log --oneline` for condensed view
   - Easier to scan many commits quickly
   - Shows abbreviated hash and message only

3. **Limiting Output by Count:**
   - Used `-n` or `-<number>` to limit entries
   - Useful when you only need recent commits
   - Prevents overwhelming output

4. **Limiting Output by Time:**
   - Used `--since` and `--after` for time-based filtering
   - Can use natural language like "5 minutes ago"
   - Useful for tracking recent work

5. **Custom Format:**
   - Created personalized log format using `--pretty=format`
   - Learned format placeholders (%h, %ad, %s, %d, %an)
   - Made output match specific requirements

### Commands Summary
(See detailed commands in `03_history.md`)

### Challenges Faced

- **Challenge 1:** Understanding format placeholders
  - **Problem:** The `%h`, `%ad`, etc. seemed cryptic at first
  - **Solution:** Found Git documentation on pretty formats
  - **Lesson Learned:** Each placeholder represents specific commit metadata
    - `%h` = short hash
    - `%H` = full hash
    - `%an` = author name
    - `%ae` = author email
    - `%ad` = author date
    - `%s` = subject (commit message)
    - `%d` = ref names (branches/tags)

- **Challenge 2:** Date formatting options
  - **Problem:** Default date format was too verbose
  - **Solution:** Used `--date=short` for YYYY-MM-DD format
  - **Lesson Learned:** Multiple date format options available:
    - `--date=short` → 2025-12-01
    - `--date=relative` → 2 hours ago
    - `--date=iso` → 2025-12-01 14:30:00 +0200

- **Challenge 3:** Understanding time filters
  - **Problem:** Wasn't sure about time syntax
  - **Solution:** Git accepts natural language
  - **Lesson Learned:** Can use "5 minutes ago", "2 days ago", "yesterday", specific dates like "2025-12-01"

- **Challenge 4:** Too much information in default log
  - **Problem:** Full log output is overwhelming
  - **Solution:** Use `--oneline` for quick overview, detailed format when needed
  - **Lesson Learned:** Different formats serve different purposes - use the right tool for the task

### Key Concepts Learned

1. **Git Log is Flexible:**
   - Many options to customize output
   - Can combine multiple flags
   - Essential tool for understanding project history

2. **Commit History is Chronological:**
   - Most recent commits shown first by default
   - Each commit builds on previous one
   - Forms a timeline of project evolution

3. **Abbreviated vs Full Hashes:**
   - Full hash: 40 characters (e.g., a1b2c3d4e5f6...)
   - Abbreviated: First 7 characters (e.g., a1b2c3d)
   - Abbreviated is usually sufficient for identification

4. **Pretty Format Power:**
   - Can create custom output matching any requirement
   - Useful for scripting and automation
   - Professional teams often have standard formats

5. **Time-based Filtering:**
   - `--since` / `--after`: Commits after specified time
   - `--until` / `--before`: Commits before specified time
   - Can combine both for time ranges

6. **HEAD Pointer:**
   - Shows up in log as `(HEAD -> main)`
   - Points to current commit
   - Moves as you make new commits or checkout different ones

### Practical Use Cases

- **Quick overview:** `git log --oneline` before starting work
- **Recent activity:** `git log --since="yesterday"` to see what changed
- **Finding specific commit:** Search through history for keywords
- **Team updates:** `git log --since="last week" --author="teammate"` to see their work
- **Debugging:** `git log --oneline` to find when bug was introduced

### Outcome
✅ Mastered various ways to view commit history. Can now efficiently navigate and search through project timeline. Understand format customization for different needs.

---

## Exercise 4: Check it Out

**Reference:** [Detailed Commands](04_check_it_out.md)
**Date Completed:** December 2, 2025

### Objective
Learn to navigate between commits using `git checkout` or `git switch`. Understand how to restore previous snapshots of the project and return to the latest version.

### Process Followed

1. **Identified Commits:**
   - Used `git log --oneline` to see all commits with hashes
   - Noted the first (oldest) and second-to-last commit hashes

2. **Checked Out First Commit:**
   - Used `git checkout <hash>` to travel to first snapshot
   - Git warned about "detached HEAD" state
   - Viewed file content with `cat hello.sh`
   - Saw the original simple version

3. **Checked Out Second-to-Last Commit:**
   - Used another `git checkout <hash>`
   - Viewed intermediate version of the file
   - Understood I can jump to any commit

4. **Returned to Latest Version:**
   - Used `git checkout main` or `git switch main` (branch name, not hash)
   - `git switch` is the newer, recommended command (introduced in Git 2.23)
   - Returned to normal state (HEAD attached to main)
   - File restored to latest version

### Commands Summary
(See detailed commands in `04_check_it_out.md`)

### Challenges Faced

- **Challenge 1:** Understanding "detached HEAD" warning
  - **Problem:** Git showed scary-looking message about detached HEAD
  - **Solution:** Researched what this means
  - **Lesson Learned:** 
    - HEAD normally points to a branch (like main)
    - When checking out a commit by hash, HEAD points directly to that commit
    - "Detached" just means not attached to a branch
    - This is SAFE for viewing history
    - Just checkout a branch name to "reattach"

- **Challenge 2:** Finding the right commit hashes
  - **Problem:** How to identify which commit is "first" and "second-to-last"?
  - **Solution:** Used `git log --oneline` and counted
  - **Lesson Learned:** 
    - Log shows newest first (top)
    - First commit is at the BOTTOM
    - Second-to-last is second from the BOTTOM (or second from top if counting backwards)

- **Challenge 3:** Understanding what "restore" means
  - **Problem:** Are we changing the files permanently?
  - **Solution:** No! Checkout just changes what we SEE in working directory
  - **Lesson Learned:**
    - Commits are immutable (never change)
    - Checkout switches which commit we're looking at
    - Like flipping through pages in a history book
    - Original commits are still there, untouched

- **Challenge 4:** Knowing when to use hash vs branch name
  - **Problem:** Sometimes we use hash, sometimes branch name
  - **Solution:** Depends on what you want to do
  - **Lesson Learned:**
    - Use hash to view specific historical commit
    - Use branch name to work on that branch
    - Branch names are easier to remember than hashes

### Key Concepts Learned

1. **Git Checkout vs Git Switch:**
   - **git checkout:** Traditional command with multiple purposes (switch branches, restore files)
   - **git switch:** Newer command (Git 2.23+) specifically for switching branches/commits
   - `git switch` is more intuitive and recommended for modern workflows
   - `git switch --detach <hash>` makes detached HEAD state explicit
   - Both change what's in your working directory
   - Neither destroys or modifies commits

2. **HEAD Pointer:**
   - HEAD = "You are here" marker
   - Usually points to a branch (e.g., main)
   - That branch points to a commit
   - Chain: HEAD → main → latest commit

3. **Detached HEAD State:**
   - Happens when HEAD points directly to a commit (not through a branch)
   - Completely safe for viewing history
   - Git warns because if you make commits here, they might get lost
   - Exit by: `git checkout <branch-name>`

4. **Commits are Permanent:**
   - Checking out doesn't delete or change commits
   - All commits remain in repository
   - You're just changing your "view"
   - Like time-traveling without changing history

5. **Working Directory vs Repository:**
   - Repository (.git/) contains all commits
   - Working directory shows files from current checkout
   - Checkout updates working directory to match a commit

6. **Two Ways to Reference Commits:**
   - By hash: `git checkout a1b2c3d` or `git switch --detach a1b2c3d` (specific commit)
   - By branch: `git checkout main` or `git switch main` (latest commit on branch)
   - By tag: `git checkout v1.0` or `git switch --detach v1.0` (we'll learn this next!)

### Visual Understanding
```
Repository contains all commits:
[A] → [B] → [C] → [D] (main)

When I checkout B:
[A] → [B] ← HEAD (detached)
      [C] → [D] (main)

My working directory shows files from commit B

When I checkout main:
[A] → [B] → [C] → [D] ← main ← HEAD

My working directory shows files from commit D
```

### Practical Use Cases

- **Debugging:** "This feature worked yesterday, let me check that version"
- **Reviewing:** "What did the code look like before that big refactor?"
- **Comparing:** "How is this file different from last week?"
- **Learning:** "How did this feature evolve over time?"

### Important Safety Notes

- **Don't make commits in detached HEAD** (unless you know what you're doing)
- **Always return to a branch** when done viewing history
- **Working directory changes** when you checkout - save any work first!

### Outcome
✅ Successfully navigated between commits, understood detached HEAD state, and safely returned to the latest version. Can now time-travel through project history!

---

## Exercise 5: TAG Me

**Reference:** [Detailed Commands](05_tag_me.md)  
**Date Completed:** December 3, 2025

### Objective
Learn to create and use Git tags to mark important points in project history. Understand the difference between lightweight and annotated tags, and how to navigate between tagged versions.

### Process Followed

1. **Created Tag for Current Version:**
   - Tagged the latest commit (HEAD) as v1
   - Used simple `git tag v1` command
   - This creates a lightweight tag

2. **Tagged Previous Version:**
   - Needed to tag the commit before current one
   - Used `HEAD~1` notation (one commit before HEAD)
   - Tagged it as v1-beta
   - Avoided using commit hashes as required by specs

3. **Navigated Between Tagged Versions:**
   - Checked out v1-beta to see that version
   - Checked out v1 to see the latest version
   - Returned to main branch

4. **Listed All Tags:**
   - Used `git tag` to see all tags in repository
   - Verified both v1 and v1-beta were created

### Commands Summary
See detailed commands in [05_tag_me.md](05_tag_me.md)

### Challenges Faced

- **Challenge 1:** Understanding what tags actually are
  - **Problem:** How are tags different from branches?
  - **Solution:** Researched Git documentation
  - **Lesson Learned:**
    - Tags are fixed pointers to specific commits (don't move)
    - Branches are moving pointers (move forward with new commits)
    - Tags are for marking milestones (releases, versions)
    - Branches are for ongoing work

- **Challenge 2:** Understanding HEAD~1 notation
  - **Problem:** What does `HEAD~1` mean?
  - **Solution:** Learned relative commit references
  - **Lesson Learned:**
    - `HEAD` = current commit
    - `HEAD~1` = one commit before HEAD (parent)
    - `HEAD~2` = two commits before HEAD (grandparent)
    - `HEAD~n` = n commits before HEAD
    - This is called "ancestry reference"

- **Challenge 3:** Lightweight vs Annotated tags
  - **Problem:** Saw mention of two types of tags
  - **Solution:** Researched the differences
  - **Lesson Learned:**
    - **Lightweight tag:** Just a name pointing to a commit (like a bookmark)
    - **Annotated tag:** Contains tagger info, date, message (like a signed document)
    - Lightweight: `git tag v1`
    - Annotated: `git tag -a v1 -m "message"`
    - Use lightweight for temporary/local markers
    - Use annotated for releases/public versions

- **Challenge 4:** Checking out tags enters detached HEAD
  - **Problem:** Checking out a tag detaches HEAD
  - **Solution:** This is expected behavior
  - **Lesson Learned:**
    - Tags point to commits, not branches
    - Checking out a tag = checking out that specific commit
    - Same detached HEAD as checking out commit hash
    - Tags make it easier (names vs hashes)

### Key Concepts Learned

1. **What Are Tags?**
   - Named references to specific commits
   - Don't move (unlike branches)
   - Easy to remember (v1.0 vs a1b2c3d4...)
   - Used for marking important points (releases, milestones)

2. **Tag Types:**
   - **Lightweight:** Just a pointer (no extra info)
   - **Annotated:** Includes metadata (who, when, why)
   - Both point to commits, but annotated has more info

3. **Relative Commit References:**
   - `HEAD` = current commit
   - `HEAD~1` = parent (one back)
   - `HEAD~2` = grandparent (two back)
   - `HEAD~n` = n commits back
   - Can use with any command: `git show HEAD~2`, `git tag v1 HEAD~1`

4. **Tags vs Branches:**
```
   Branch (moves):
   Time 1: main → [A] → [B] → [C]
   Time 2: main → [A] → [B] → [C] → [D] (branch moved!)
   
   Tag (fixed):
   Time 1: v1.0 → [C]
   Time 2: v1.0 → [C] (still points to C!)
```

5. **Tags Are Local by Default:**
   - Created locally in your repository
   - Must be explicitly pushed to share with others
   - `git push origin v1` to share a tag
   - `git push --tags` to push all tags

6. **Common Tag Naming Conventions:**
   - Semantic versioning: `v1.0.0`, `v2.1.3`
   - Release names: `release-2024-12-01`
   - Beta/alpha versions: `v1.0-beta`, `v2.0-alpha`
   - Milestone markers: `milestone-1`, `stable`

### Practical Use Cases

- **Releases:** `git tag v1.0.0` when deploying to production
- **Milestones:** `git tag milestone-user-auth` when completing a major feature
- **Stable points:** `git tag last-known-good` before risky changes
- **Finding bugs:** "This worked in v1.2, broke in v1.3" - easy to compare
- **Deployment:** "Deploy tag v2.1.0 to production" - everyone knows exact version

### Visual Understanding
```
Commits:
[A] → [B] → [C] → [D] ← main ← HEAD
      ↑      ↑
      v1-beta v1 (tags)

Tags are like sticky notes on specific commits!

When I checkout v1-beta:
[A] → [B] ← HEAD (detached)
      ↑
      v1-beta

When I checkout v1:
[A] → [B] → [C] ← HEAD (detached)
              ↑
              v1
```

### Important Notes

- **Tags don't move:** Once created, they stay on that commit forever (unless deleted)
- **Deleting tags:**
  - Local: `git tag -d tagname`
  - Remote (traditional): `git push origin :tagname`
  - Remote (modern): `git push origin --delete tagname` (recommended)
  - The `:tagname` syntax means "push nothing to tagname", effectively deleting it
  - The `--delete` flag is more explicit and easier to understand
- **Listing tags:** `git tag` (all), `git tag -l "v1.*"` (pattern match)
- **Tag info:** `git show v1` shows the tagged commit details

### Outcome
✅ Successfully created tags for important commits, navigated between tagged versions, and understood the difference between tags and branches. Can now use memorable names instead of commit hashes!

---

## Exercise 6: Changed Your Mind?

**Reference:** [Detailed Commands](06_changed_your_mind.md)  
**Date Completed:** December 4, 2025

### Objective
Learn Git's undo operations at different stages: before staging, after staging, after committing, and how to completely remove commits. Understand the difference between reverting and resetting, and how references (tags, branches) keep commits alive.

### Process Followed

1. **Reverted Unstaged Changes:**
   - Made unwanted changes to file
   - Used `git restore` to discard changes
   - File returned to last committed state

2. **Reverted Staged Changes:**
   - Made changes and staged them
   - Used `git restore --staged` to unstage
   - Then `git restore` to discard changes

3. **Reverted Committed Changes:**
   - Made changes, staged, and committed
   - Used `git revert` to create opposite commit
   - This KEEPS history but undoes the change

4. **Removed Commits Entirely:**
   - Tagged unwanted commit as "oops"
   - Used `git reset --hard v1` to move branch back
   - Commits after v1 disappeared from branch log (but still exist!)

5. **Viewed Deleted Commits:**
   - Used `git reflog` to see all HEAD movements
   - Found "deleted" commits still accessible
   - Used `git log --oneline --all` to see commits kept alive by "oops" tag

6. **Cleaned Unreferenced Commits:**
   - **Key realization:** Commits were still referenced by "oops" tag!
   - Deleted the "oops" tag to make commits truly unreferenced
   - Expired reflog entries
   - Ran garbage collection
   - Commits truly removed - no longer in log, tag access fails

7. **Added Author Information:**
   - Made commit with author comment
   - Learned about proper attribution in code

8. **Amended Commit:**
   - Realized author email was missing
   - Used `git commit --amend` to fix without creating new commit
   - Updated last commit to include complete author information

### Commands Summary
See detailed commands in [06_changed_your_mind.md](06_changed_your_mind.md)

### Challenges Faced

- **Challenge 1:** Understanding git restore vs git checkout
  - **Problem:** Two commands seem to do the same thing
  - **Solution:** `git restore` is newer, clearer version
  - **Lesson Learned:**
    - `git restore <file>` - Discard working directory changes
    - `git restore --staged <file>` - Unstage changes
    - `git checkout -- <file>` - Old way to discard changes
    - `git restore` is more intuitive (staged flag makes sense)

- **Challenge 2:** git revert vs git reset
  - **Problem:** Both "undo" commits, what's the difference?
  - **Solution:** They work completely differently!
  - **Lesson Learned:**
    - **git revert:** Creates NEW commit that undoes changes (safe, keeps history)
    - **git reset:** Moves branch pointer backwards (dangerous, rewrites history)
    - Use revert for public/shared commits
    - Use reset only for local, unpushed commits

- **Challenge 3:** Understanding git reset modes
  - **Problem:** Saw `--hard`, `--soft`, `--mixed` options
  - **Solution:** They differ in what they keep
  - **Lesson Learned:**
    - `--soft`: Move branch pointer, keep changes staged
    - `--mixed` (default): Move branch, unstage changes, keep in working directory
    - `--hard`: Move branch, discard all changes (DANGEROUS!)

- **Challenge 4:** Reflog and garbage collection
  - **Problem:** Where do "deleted" commits go?
  - **Solution:** They stay in reflog temporarily
  - **Lesson Learned:**
    - Reflog records all HEAD movements (30+ days by default)
    - "Deleted" commits are only unreferenced, not gone
    - `git gc` removes truly unreferenced commits
    - Tags and branches are references that keep commits alive

- **Challenge 5:** Understanding references and garbage collection
  - **Problem:** After `git reset --hard v1` and `git gc`, commits still appeared in log
  - **Critical Discovery:** The "oops" tag was keeping them alive!
  - **Solution:** Must delete ALL references (including tags) to truly remove commits
  - **Lesson Learned:**
    - Tags are references just like branches
    - ANY reference keeps a commit alive during garbage collection
    - `git reset` moves branches, but NOT tags
    - To truly delete commits: remove ALL references first
    - This is a safety feature - prevents accidental data loss

- **Challenge 6:** git commit --amend
  - **Problem:** How to fix last commit without creating new one?
  - **Solution:** `--amend` flag replaces last commit
  - **Lesson Learned:**
    - Amend changes the commit hash (creates new commit object)
    - Only amend commits that haven't been pushed!
    - Good for fixing typos, adding forgotten files
    - Can change message and/or content


### Key Concepts Learned

1. **The Three Undo Scenarios:**
```
   Working Directory → (git restore) → Last commit
   Staged → (git restore --staged) → Working Directory → (git restore) → Last commit  
   Committed → (git revert or reset) → Various outcomes
```

2. **git restore (Modern Approach):**
   - Introduced in Git 2.23 (2019)
   - Clearer than `git checkout` for file operations
   - `git restore <file>` - Discard working changes
   - `git restore --staged <file>` - Unstage
   - Doesn't switch branches (that's `git switch`)

3. **git revert vs git reset:**
   
   **git revert:**
   - Creates new commit that undoes changes
   - Keeps history intact
   - Safe for shared/public branches
   - Example: `[A] → [B] → [C] → [D (reverts C)]`
   
   **git reset:**
   - Moves branch pointer
   - Rewrites history
   - Only for local, unpushed commits
   - Example: `[A] → [B] → [C]` becomes `[A] → [B]` (C disappears from branch)

4. **git reset Modes:**
   
   Starting point: `[A] → [B] → [C]` (HEAD), you run `git reset B`:
   
   - `--soft`: Branch→B, changes staged, working directory unchanged
   - `--mixed`: Branch→B, changes unstaged, working directory unchanged
   - `--hard`: Branch→B, all changes discarded, clean working directory

5. **The Reflog (Safety Net):**
   - Records every HEAD position change
   - Survives resets and rebases
   - Kept for 30+ days by default
   - Access with: `git reflog`
   - Recover "lost" commits: `git checkout <reflog-hash>`
   - Can be expired manually for cleanup

6. **Garbage Collection:**
   - Git eventually removes unreferenced commits
   - `git gc` triggers cleanup
   - Commits referenced by tags/branches never removed
   - Reflog keeps commits alive temporarily
   - Process: `git reflog expire` → `git gc --prune`

7. **git commit --amend:**
   - Replaces last commit entirely
   - Changes commit hash (creates new commit object)
   - Useful for:
     - Fixing typos in commit message
     - Adding forgotten files
     - Updating last commit content
   - **NEVER amend pushed commits!** (others have them)

8. **References Keep Commits Alive (CRITICAL CONCEPT):**
   - **References:** Branches, tags, HEAD, reflog entries
   - Branches point to commits and move forward
   - Tags point to commits and stay fixed
   - Reflog entries point to commits temporarily
   - **Garbage collection rule:** Only delete commits with ZERO references
   - **To truly delete commits:**
     1. Remove from branch: `git reset --hard <commit>`
     2. Delete any tags: `git tag -d <tagname>`
     3. Expire reflog: `git reflog expire --expire=now --all`
     4. Run garbage collection: `git gc --prune=now`


### Visual Understanding

**Revert vs Reset:**
```
Original:
[A] → [B] → [C] → [D] ← main

After git revert C:
[A] → [B] → [C] → [D] → [E (reverses C)] ← main
                         ↑ New commit, history intact

After git reset --hard B:
[A] → [B] ← main
     (C and D "floating" if no other references)
```

**References Keeping Commits Alive:**
```
After git reset --hard v1:
[v1] ← main, HEAD
      
[unwanted] → [revert] ← oops tag (keeps them alive!)
3c79aaa      7269680

After git tag -d oops:
[v1] ← main, HEAD
      
[unwanted] → [revert] (unreferenced, will be deleted by gc)
3c79aaa      7269680
```

**Amend:**
```
Before:
[A] → [B] → [C (old commit)] ← main

After git commit --amend:
[A] → [B] → [C' (new commit, different hash)] ← main
             (old C in reflog temporarily)
```

### Practical Use Cases

- **Small mistake in file:** `git restore <file>` before staging
- **Staged wrong file:** `git restore --staged <file>`
- **Fix last commit message:** `git commit --amend -m "correct message"`
- **Forgot file in commit:** `git add forgotten.txt && git commit --amend --no-edit`
- **Undo public commit:** `git revert <commit>` (safe for shared branches)
- **Remove local experimental commits:** `git reset --hard <commit>` (only if not pushed!)
- **Recover "deleted" commit:** Check `git reflog`, then `git checkout <hash>`
- **Truly delete commits:** Remove all references, expire reflog, run gc

### Important Safety Rules

1. **NEVER rewrite history that's been pushed/shared**
   - Don't reset commits others have
   - Don't amend commits others have
   - Use revert instead for public branches

2. **git reset --hard is DANGEROUS**
   - Permanently discards changes
   - Can't undo without reflog
   - Double-check before using

3. **Reflog is your safety net**
   - Check it if you lose commits
   - But it's temporary (30 days default)
   - Don't rely on it forever

4. **When in doubt, create a backup branch**
```bash
   git branch backup  # Safety copy before risky operation
```

5. **References are not just branches**
   - Remember tags also keep commits alive
   - Check all references before assuming commits are deleted
   - Use `git log --oneline --all` to see everything

### Outcome
✅ Mastered undoing changes at all stages of Git workflow. Understand the critical difference between revert (safe) and reset (dangerous). Learned that references (branches, tags, reflog) keep commits alive during garbage collection. Can fix mistakes confidently while preserving history when needed. 

---

## Exercise 7: Move It

**Reference:** [Detailed Commands](07_move_it.md)  
**Date Completed:** December 4, 2025

### Objective
Learn to move files using Git commands while preserving history. Understand the difference between `git mv` and regular `mv` command. Create a Makefile to automate script execution.

### Process Followed

1. **Created lib Directory:**
   - Organized project structure
   - Prepared to move hello.sh into subdirectory

2. **Moved hello.sh Using git mv:**
   - Used `git mv hello.sh lib/hello.sh`
   - Git tracks this as a rename, preserving file history
   - Staged automatically (hello.sh is already in staging area)

3. **Committed the Move:**
   - Committed with descriptive message
   - Verified file is in new location

4. **Created Makefile:**
   - Created Makefile in repository root
   - Defined TARGET variable pointing to lib/hello.sh
   - Created `run` target to execute script
   - Used proper TAB indentation (required by Make)

5. **Tested Makefile:**
   - Ran `make run` to verify it works
   - Script executed successfully from new location

6. **Committed Makefile:**
   - Staged and committed Makefile
   - Repository now has organized structure

### Commands Summary
See detailed commands in [07_move_it.md](07_move_it.md)

### Challenges Faced

- **Challenge 1:** Understanding git mv vs regular mv
  - **Problem:** What's the difference between `git mv` and just `mv`?
  - **Solution:** Researched Git documentation
  - **Lesson Learned:**
    - `git mv` is a convenience command
    - Equivalent to: `mv` + `git add` + `git rm`
    - Git detects renames and preserves file history
    - Using `git mv` makes intent explicit

- **Challenge 2:** Git tracking renames
  - **Problem:** How does Git know a file was moved vs deleted and created?
  - **Solution:** Git uses similarity detection
  - **Lesson Learned:**
    - Git doesn't explicitly track renames in commits
    - It detects renames by comparing file content similarity
    - If content is >50% similar, Git shows it as a rename
    - This is why `git log --follow` can track file across renames

- **Challenge 3:** Makefile TAB vs spaces
  - **Problem:** Makefile didn't work - syntax error
  - **Solution:** Realized Make requires TAB indentation
  - **Lesson Learned:**
    - Makefile recipes MUST use TAB character
    - Spaces look identical but don't work!
    - Most editors can show whitespace characters
    - Can configure editor to insert tabs for Makefiles

- **Challenge 4:** Testing Makefile execution
  - **Problem:** How to verify Makefile works correctly?
  - **Solution:** Run `make run` and check output
  - **Lesson Learned:**
    - Always test before committing
    - Makefile is code - treat it like any other code
    - Good practice to test with different inputs

### Key Concepts Learned

1. **git mv Command:**
   - Syntax: `git mv <source> <destination>`
   - Moves/renames files while preserving Git history
   - Automatically stages the change
   - Three operations in one: move, add, remove

2. **Git Rename Detection:**
   - Git doesn't store renames explicitly
   - Detects renames by content similarity
   - Threshold: typically >50% similar content
   - `git log --follow <file>` tracks file across renames
   - `git log --stat -M` shows rename detection

3. **Why Use git mv:**
   - Makes intent explicit (this is a move, not delete+create)
   - Automatically stages both operations
   - Cleaner than manual `mv` + `git add` + `git rm`
   - Less error-prone

4. **File Organization:**
   - Organizing code into directories is good practice
   - `lib/` directory convention for library/utility files
   - Keeps repository root clean
   - Makes larger projects manageable

5. **Makefile Basics:**
   - Automates repetitive commands
   - Syntax: `target: dependencies` followed by recipe
   - Recipe lines MUST start with TAB
   - Variables: `VAR=value` and `${VAR}` to use
   - Run with: `make <target>`

6. **Makefile Structure:**
```makefile
   VARIABLE="value"
   
   target:
   	command ${VARIABLE}
```
   - Target: what you want to make
   - Recipe: how to make it (indented with TAB)
   - Variables: reusable values

### Visual Understanding

**Before move:**
```
work/hello/
├── .git/
├── hello.sh ← File here
└── (no lib directory)
```

**After move:**
```
work/hello/
├── .git/
├── lib/
│   └── hello.sh ← File moved here
└── Makefile ← New file
```

**Git's view of the move:**
```
commit abc1234
Author: You
Date: Today

    Move hello.sh to lib directory
    
    renamed: hello.sh -> lib/hello.sh
```

### Practical Use Cases

- **Reorganizing project:** Moving files into proper directory structure
- **Refactoring:** Moving files as you reorganize code
- **Preserving history:** Using `git mv` instead of `mv` keeps blame and log intact
- **Automation:** Makefile for common tasks (run, test, build, clean)

### Alternative to git mv

**Manual method (equivalent to git mv):**
```bash
mv hello.sh lib/hello.sh
git add lib/hello.sh
git rm hello.sh
```

**Git will still detect as rename if content is similar enough!**

### Makefile Tips

- **Check for tabs:** `cat -A Makefile` shows `^I` for tabs
- **Default target:** First target in file runs with just `make`
- **Multiple targets:** Can have run, test, clean, etc.
- **Phony targets:** Add `.PHONY: run` for targets that aren't files

### Outcome
✅ Successfully moved hello.sh to lib/ directory while preserving Git history. Created working Makefile to automate script execution. Understand how Git tracks renames and the importance of using `git mv` over regular `mv`.

---

## Exercise 8: Blobs, Trees and Commits

**Reference:** [Detailed Commands](08_blobs_trees_commits.md)  
**Date Completed:** December 4, 2025

### Objective
Understand Git's internal object model. Learn how Git stores files (blobs), directories (trees), and commits. Explore the .git directory structure and use low-level Git commands to examine objects.

### Process Followed

1. **Explored .git/ Directory:**
   - Navigated to `.git/` and examined structure
   - Identified key subdirectories: objects, refs, hooks, logs
   - Viewed HEAD file and config file

2. **Found Latest Commit Object:**
   - Used `git rev-parse HEAD` to get full commit hash
   - Used `git cat-file -t` to verify object type (commit)
   - Used `git cat-file -p` to view commit contents

3. **Examined Tree Objects:**
   - Extracted tree hash from commit object
   - Used `git ls-tree` to view tree contents
   - Saw how trees reference blobs and other trees

4. **Explored lib/ Directory Tree:**
   - Used `git ls-tree HEAD:lib` to view lib directory
   - Saw blob entry for hello.sh with its hash

5. **Viewed File Contents as Blob:**
   - Used `git show HEAD:lib/hello.sh` to view file
   - Used `git cat-file -p` with blob hash
   - Understood that blobs store content without filenames

### Commands Summary
See detailed commands in [08_blobs_trees_commits.md](08_blobs_trees_commits.md)

### Challenges Faced

- **Challenge 1:** Understanding what "blob" means
  - **Problem:** Strange term, what does it stand for?
  - **Solution:** Researched Git internals
  - **Lesson Learned:**
    - "Blob" = Binary Large OBject
    - Just raw file content (no metadata)
    - Same content = same blob hash (deduplication!)
    - Filename stored in tree, not blob

- **Challenge 2:** Understanding the object database structure
  - **Problem:** How are objects organized in `.git/objects/`?
  - **Solution:** Examined directory structure
  - **Lesson Learned:**
    - Hash like `abc123456...` stored as `.git/objects/ab/c123456...`
    - First 2 chars = subdirectory (for filesystem efficiency)
    - Remaining 38 chars = filename
    - This prevents having millions of files in one directory

- **Challenge 3:** Understanding trees vs commits
  - **Problem:** Both seem to represent snapshots?
  - **Solution:** Visualized the relationship
  - **Lesson Learned:**
    - Tree = directory structure snapshot (what files/dirs exist)
    - Commit = pointer to tree + metadata (who, when, why, parent)
    - Commit adds meaning to tree snapshot

- **Challenge 4:** Following object references
  - **Problem:** How to navigate from commit → tree → blob?
  - **Solution:** Used git cat-file -p repeatedly
  - **Lesson Learned:**
    - Commit contains tree hash
    - Tree contains blob/tree hashes
    - Follow hashes like following pointers
    - Each object is immutable and content-addressable

- **Challenge 5:** Missing tags in refs directory
  - **Problem:** `ls .git/refs/tags/` showed nothing, but `git tag` showed tags exist
  - **Solution:** Found tags in `.git/packed-refs` file
  - **Lesson Learned:**
    - After `git gc`, Git packs references for efficiency
    - Individual ref files replaced with single packed-refs file
    - Reduces filesystem overhead (fewer files)
    - Git transparently handles both packed and unpacked refs
    - View with: `cat .git/packed-refs` or `git show-ref`

### Key Concepts Learned

1. **The Four Git Object Types:**
   
   **blob (Binary Large OBject):**
   - Stores file content only
   - No filename, no metadata
   - Identified by SHA-1 hash of content
   - Same content = same hash (deduplication)
   
   **tree (Directory):**
   - Stores directory structure
   - Lists: mode, type, hash, filename
   - References blobs (files) and trees (subdirectories)
   - Like a directory listing
   
   **commit (Snapshot):**
   - Points to a tree (root directory)
   - Contains metadata: author, date, message
   - Points to parent commit(s)
   - Forms the commit history chain
   
   **tag (annotated only):**
   - Points to a commit
   - Contains tagger info, message
   - Lightweight tags aren't objects (just refs)

2. **Content-Addressable Storage:**
   - Objects named by SHA-1 hash of their content
   - Hash = unique fingerprint
   - Same content always produces same hash
   - Impossible to change object without changing hash
   - This ensures data integrity

3. **Object Storage Structure:**
```
   .git/objects/
   ├── ab/
   │   └── c123456789... (object file)
   ├── cd/
   │   └── ef1234567890... (object file)
   └── pack/ (compressed object packs)
```
   - First 2 hex chars = directory name
   - Remaining 38 = filename
   - Prevents filesystem issues with too many files

4. **The .git Directory Structure:**
   
   **objects/** - Object database (all content)
   **refs/** - References (branches, tags)
   - `refs/heads/` - local branches
   - `refs/tags/` - tags (may be empty if packed)
   - `refs/remotes/` - remote branches
   
   **packed-refs** - Packed references file (after git gc)
   **HEAD** - Current branch/commit pointer
   **index** - Staging area (binary)
   **config** - Repository configuration
   **hooks/** - Event scripts
   **logs/** - Reflog data
   **info/** - Auxiliary info
   **description** - Repository description

5. **How Git Stores a Commit:**
```
   Commit Object:
   tree <tree-hash>
   parent <parent-commit-hash>
   author Name <email> timestamp
   committer Name <email> timestamp
   
   Commit message here
```
   
   The tree hash points to the root directory snapshot.

6. **How Trees Work:**
```
   Tree Object:
   100644 blob abc123... Makefile
   040000 tree def456... lib
```
   
   - `100644` = file mode (regular file, rw-r--r--)
   - `040000` = directory mode
   - `blob`/`tree` = object type
   - Hash = reference to the object
   - Name = filename

7. **Immutability:**
   - Objects NEVER change once created
   - Changing content = new object with new hash
   - Old objects remain (garbage collection eventual)
   - This is why Git is safe - no data corruption

8. **Deduplication:**
   - Same file content = one blob (even across commits)
   - Git stores content, not files
   - Multiple files with same content = same blob
   - Saves massive amounts of space

9. **Packed References:**
   - After `git gc`, refs packed into `.git/packed-refs`
   - One file instead of many individual ref files
   - Performance optimization for many refs
   - Git handles transparently

### Visual Understanding

**Object Relationships:**
```
Commit (abc123)
├─ tree (def456)  ← Root directory
│  ├─ blob (789abc) - Makefile
│  └─ tree (012def) - lib/
│     └─ blob (345678) - hello.sh
├─ parent (previous-commit-hash)
├─ author (Your Name)
└─ message ("Add Makefile...")
```

**Following the chain:**
```
HEAD → refs/heads/main → commit abc123 → tree def456 → blob 789abc (Makefile)
                                        → tree 012def → blob 345678 (hello.sh)
```

**Object Storage:**
```
.git/objects/ab/c123... (commit object)
.git/objects/de/f456... (tree object - root)
.git/objects/01/2def... (tree object - lib/)
.git/objects/78/9abc... (blob object - Makefile)
.git/objects/34/5678... (blob object - hello.sh)
```

### Practical Understanding

**Example: Two commits with same file**
```
Commit 1:
tree abc → blob 123 (hello.sh: "Hello World")

Commit 2:
tree def → blob 123 (hello.sh: "Hello World") ← Same blob!

Git doesn't duplicate the file content!
```

**Example: Finding an object**
```
Hash: abc1234567890abcdef1234567890abcdef1234

Storage location:
.git/objects/ab/c1234567890abcdef1234567890abcdef1234
               ↑↑ ↑────────────────────────────────────
               First 2   Remaining 38 characters
               chars
```

### Low-Level Git Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `git cat-file -t <hash>` | Show object type | `git cat-file -t HEAD` |
| `git cat-file -p <hash>` | Pretty-print object | `git cat-file -p HEAD` |
| `git ls-tree <tree-ish>` | List tree contents | `git ls-tree HEAD` |
| `git rev-parse <ref>` | Get hash from ref | `git rev-parse HEAD` |
| `git show <ref>:<path>` | Show file content | `git show HEAD:Makefile` |
| `git hash-object <file>` | Compute object hash | `git hash-object Makefile` |

### Why This Matters

**Understanding Git internals helps with:**
- **Debugging:** Know where to look when things go wrong
- **Data recovery:** Understand how to find "lost" commits
- **Performance:** Understand why some operations are fast/slow
- **Confidence:** Git is less "magical" and more predictable
- **Advanced features:** Concepts like rebase, cherry-pick make more sense

### Interesting Facts

1. **Git is a content-addressable filesystem:**
   - You can store any content and get a unique key
   - The key is the SHA-1 hash
   - It's like a key-value database

2. **Commits are tiny:**
   - Commit objects are usually <1 KB
   - They just point to trees
   - Multiple commits can share the same tree (no changes)

3. **Trees can be shared:**
   - If a subdirectory doesn't change between commits
   - Both commits point to the same tree object
   - Massive space savings!

4. **Blobs don't know their names:**
   - The blob just has content
   - Trees store the filenames
   - Same blob can have different names in different trees

### Outcome
✅ Deeply understand Git's object model. Can navigate the object database using low-level commands. Know how Git achieves efficiency through content-addressable storage and deduplication. The "magic" of Git is demystified!

---

## Exercise 9: Branching

**Reference:** [Detailed Commands](09_branching.md)  
**Date Completed:** December 4, 2025

### Objective
Learn to create and use branches for parallel development. Understand how branches enable working on multiple features simultaneously without interference. Create a divergent commit history.

### Process Followed

1. **Created greet Branch:**
   - Used `git branch greet` to create branch
   - Used `git switch greet` to switch to it
   - Verified with `git branch` and `git status`

2. **Created greeter.sh:**
   - Created new file in lib/ directory
   - Defined Greeter function
   - Committed to greet branch

3. **Updated hello.sh:**
   - Modified to source greeter.sh
   - Added conditional logic for name parameter
   - Called Greeter function
   - Committed changes

4. **Updated Makefile:**
   - Added explanatory comment
   - Committed change

5. **Compared Branches:**
   - Switched back to main
   - Used `git diff` to see differences
   - Saw that greet branch has changes main doesn't

6. **Created README on Main:**
   - Switched to main branch
   - Created README.md
   - Committed to main branch
   - Now branches have diverged!

7. **Visualized Branch History:**
   - Used `git log --graph --all` to see divergence
   - Saw parallel development paths clearly

### Commands Summary
See detailed commands in [09_branching.md](09_branching.md)

### Challenges Faced

- **Challenge 1:** Understanding what a branch actually is
  - **Problem:** Is it a copy of all files?
  - **Solution:** Researched Git internals
  - **Lesson Learned:**
    - Branch is just a pointer (reference) to a commit
    - Stored as a file containing commit hash
    - Creating branch is instant (just write 41 bytes)
    - No files are copied!

- **Challenge 2:** Understanding HEAD vs branch pointer
  - **Problem:** What's the difference between HEAD and a branch?
  - **Solution:** Visualized the relationship
  - **Lesson Learned:**
    - Branch = pointer to a specific commit
    - HEAD = pointer to current branch (or commit if detached)
    - HEAD moves with new commits
    - Branch pointer moves with HEAD when committing

- **Challenge 3:** Comparing branches
  - **Problem:** How to see what's different between branches?
  - **Solution:** Used `git diff` with branch names
  - **Lesson Learned:**
    - `git diff main greet` shows differences
    - `git diff main greet -- file` for specific file
    - Can view files from other branches without switching
    - `git show branch:file` displays file content

- **Challenge 4:** Understanding divergent branches
  - **Problem:** What happens when both branches have new commits?
  - **Solution:** Created commits on both branches
  - **Lesson Learned:**
    - Branches can diverge (both move forward independently)
    - Common ancestor is where they split
    - This enables parallel feature development
    - Eventually need merging or rebasing to reunite

### Key Concepts Learned

1. **What is a Branch?**
   - Lightweight movable pointer to a commit
   - Just a reference (41 bytes: 40-char hash + newline)
   - Stored in `.git/refs/heads/`
   - Creating branches is instant and cheap

2. **How Branches Work:**
```
   Initial:
   [A] → [B] → [C] ← main, HEAD
   
   After git branch greet:
   [A] → [B] → [C] ← main, greet, HEAD
   
   After git switch greet:
   [A] → [B] → [C] ← main
                 ↑
               greet, HEAD
   
   After commit on greet:
   [A] → [B] → [C] ← main
                 ↓
                [D] ← greet, HEAD
```

3. **HEAD Pointer:**
   - Points to current branch (usually)
   - Stored in `.git/HEAD`
   - When you commit, HEAD's branch moves forward

4. **Branch Creation Commands:**
   - `git branch <name>` - Create branch (don't switch)
   - `git checkout -b <name>` - Create and switch (old way)
   - `git switch -c <name>` - Create and switch (new way)
   - `git checkout <name>` - Switch to existing (old way)
   - `git switch <name>` - Switch to existing (new way)

5. **Why Branches are Powerful:**
   - Work on features independently
   - Experiment without affecting main code
   - Multiple developers work in parallel
   - Easy to create, switch, merge, delete
   - Enables modern workflows (feature branches, GitFlow)

6. **Branch Divergence:**
   - Branches can have different commits
   - Common ancestor = commit where they split
   - Each branch evolves independently
   - Eventually merge or rebase to reunite

7. **Comparing Branches:**
   - `git diff branch1 branch2` - Show all differences
   - `git diff branch1 branch2 -- file` - Specific file
   - `git show branch:file` - View file from specific branch
   - `git log branch1..branch2` - Commits in branch2 not in branch1

8. **Visualizing Branches:**
   - `git log --graph --all` - See branch structure
   - `--oneline` - Condensed view
   - `--decorate` - Show branch/tag names
   - Essential for understanding repository state

### Visual Understanding

**Branch Creation and Divergence:**
```
Step 1: On main, create greet branch
main:  [A] → [B] → [C] ← main, greet (both point here)

Step 2: Switch to greet, make commits
main:  [A] → [B] → [C] ← main
                    ↓
                  [D] → [E] → [F] ← greet

Step 3: Switch to main, make commit
main:  [A] → [B] → [C] → [G] ← main
                    ↓
                  [D] → [E] → [F] ← greet

Branches have DIVERGED!
```

**HEAD Movement:**
```
On main:
HEAD → main → [commit]

On greet:
HEAD → greet → [commit]

Detached HEAD:
HEAD → [commit] (no branch)
```

### Practical Use Cases

- **Feature Development:** Create feature branch, develop, merge when done
- **Bug Fixes:** Create hotfix branch from production, fix, merge back
- **Experimentation:** Try risky changes on branch, delete if unsuccessful
- **Collaboration:** Each developer works on their own branch
- **Release Management:** Maintain release branches for versions

### Common Branching Workflows

**Feature Branch Workflow:**
```bash
git switch -c feature-login
# ... develop login feature ...
git switch main
git merge feature-login
```

**Hotfix Workflow:**
```bash
git switch -c hotfix-security
# ... fix security issue ...
git switch main
git merge hotfix-security
```

### Branch Naming Conventions

- `main` or `master` - Production-ready code
- `develop` - Integration branch
- `feature/feature-name` - New features
- `bugfix/bug-description` - Bug fixes
- `hotfix/critical-fix` - Urgent production fixes
- `release/v1.2.0` - Release preparation

### Outcome
✅ Successfully created and worked with branches. Understand that branches are lightweight pointers. Can switch between branches and compare differences. Created divergent commit history simulating parallel development. Ready to learn merging and rebasing!

---

## Exercise 10: Conflicts, Merging and Rebasing

**Reference:** [Detailed Commands](10_conflicts_merging_rebasing.md)  
**Date Completed:** December 4, 2025

### Objective
Learn to integrate divergent branches using merge and rebase. Understand how to resolve conflicts when the same file is modified differently. Learn the critical differences between merging and rebasing and when to use each.

### Process Followed

1. **First Merge (Main into Greet):**
   - Switched to greet branch
   - Merged main branch in
   - Should succeed (no conflicts yet)
   - README.md now exists on greet!

2. **Created Conflict:**
   - Switched to main
   - Completely rewrote lib/hello.sh to interactive version
   - Committed the change
   - Now hello.sh is different on both branches!

3. **Attempted Second Merge (Conflict):**
   - Switched to greet
   - Tried to merge main
   - Git detected conflict in lib/hello.sh
   - Merge stopped, asked us to resolve

4. **Resolved Conflict:**
   - Viewed conflict markers in file
   - Chose to accept main's version
   - Staged the resolved file
   - Completed merge with commit

5. **Reset to Before First Merge:**
   - Used git log to find commit before merge
   - Used git reset --hard to go back
   - This undid the merges to try rebasing instead

6. **Rebased Greet onto Main:**
   - Ran git rebase main from greet branch
   - Git replayed greet's commits on top of main
   - Hit conflict on lib/hello.sh
   - Resolved conflict, staged, continued rebase
   - Result: Linear history with greet's commits after main's

7. **Merged Greet into Main:**
   - Switched to main
   - Merged greet
   - Fast-forward merge (no merge commit needed!)
   - Linear history maintained

### Commands Summary
See detailed commands in [10_conflicts_merging_rebasing.md](10_conflicts_merging_rebasing.md)

### Challenges Faced

- **Challenge 1:** Understanding merge conflicts
  - **Problem:** What are the conflict markers?
  - **Solution:** Learned the syntax
  - **Lesson Learned:**
    - `<<<<<<< HEAD` = Current branch's version
    - `=======` = Separator
    - `>>>>>>> branch-name` = Incoming branch's version
    - Must manually choose which to keep
    - Remove conflict markers before committing

- **Challenge 2:** Merge vs Rebase confusion
  - **Problem:** Both integrate branches, what's the difference?
  - **Solution:** Drew diagrams and experimented
  - **Lesson Learned:**
    - **Merge:** Preserves history, creates merge commit
    - **Rebase:** Rewrites history, makes it linear
    - Merge = safe for public branches
    - Rebase = only for local/private branches

- **Challenge 3:** Fast-forward merge
  - **Problem:** Why no merge commit sometimes?
  - **Solution:** Understood fast-forward concept
  - **Lesson Learned:**
    - When target branch hasn't diverged, Git just moves pointer forward
    - No merge commit needed
    - Happens after rebase (linear history)
    - Can force merge commit with `--no-ff`

- **Challenge 4:** Resolving conflicts during rebase
  - **Problem:** Rebase stopped at conflict, what now?
  - **Solution:** Learned the rebase workflow
  - **Lesson Learned:**
    - Resolve conflict in file
    - `git add` the resolved file
    - `git rebase --continue` to continue
    - May have multiple conflicts if multiple commits
    - Can abort with `git rebase --abort`

- **Challenge 5:** Understanding commit hash changes
  - **Problem:** After rebase, commit hashes changed!
  - **Solution:** Realized rebase creates new commits
  - **Lesson Learned:**
    - Rebase doesn't move commits, it recreates them
    - New commits with new hashes
    - This is why you can't rebase public branches
    - Others would have the old commits

### Key Concepts Learned

1. **Merge Commits:**
   - Special commit with two parents
   - Combines changes from both branches
   - Preserves complete history
   - Shows when integration happened
   - Command: `git merge <branch>`

2. **Fast-Forward Merge:**
   - No merge commit created
   - Just moves branch pointer forward
   - Happens when no divergence
   - Linear history maintained
   - Git says: "Fast-forward"

3. **Merge Conflicts:**
   - Occur when same part of file changed differently
   - Git can't automatically decide which to keep
   - Requires manual resolution
   - Conflict markers show both versions
   - Must stage resolved file and commit

4. **Conflict Markers:**
```
   <<<<<<< HEAD
   Your current branch's version
   =======
   The incoming branch's version
   >>>>>>> branch-name
```
   - Must remove these markers
   - Choose one version or combine both
   - Stage and commit to complete merge

5. **Rebasing:**
   - Replays commits on new base
   - Creates linear history
   - Changes commit hashes
   - Like "moving" the branch's starting point
   - Command: `git rebase <base-branch>`

6. **Rebase Process:**
```
   1. Find common ancestor
   2. Save commits from current branch
   3. Reset current branch to base
   4. Replay saved commits one by one
   5. Each commit gets new hash
```

7. **Merge vs Rebase:**
   
   **Merge:**
```
   [A] → [B] → [D] → [M] ← merge commit
          ↓         ↗
         [C] ← greet
```
   - Preserves true history
   - Shows divergence and convergence
   - Safe for shared branches
   - Non-linear history
   
   **Rebase:**
```
   [A] → [B] → [C'] → [D'] ← greet (new commits)
```
   - Linear history
   - Cleaner log
   - Rewrites history
   - Only for private branches

8. **The Golden Rule of Rebasing:**
   > **NEVER rebase commits that exist outside your repository or that people may have based work on!**
   
   - Rebasing changes commit hashes
   - Others working on same branch will have issues
   - Their history won't match yours
   - Causes major collaboration problems

9. **When to Use Each:**
   
   **Use Merge when:**
   - Integrating feature into main
   - Working on public/shared branches
   - Want to preserve exact history
   - Multiple people on same branch
   
   **Use Rebase when:**
   - Updating feature branch with main's changes
   - Cleaning up local commits before sharing
   - Want clean, linear history
   - Working alone on a branch

### Visual Understanding

**Merge Example:**
```
Before merge:
main:  [A] → [B] → [D]
              ↓
            greet → [C]

After git merge greet (on main):
main:  [A] → [B] → [D] → [M]
              ↓         ↗
            greet → [C]

M = merge commit with two parents
```

**Rebase Example:**
```
Before rebase:
main:  [A] → [B] → [D]
              ↓
            greet → [C]

After git rebase main (on greet):
main:  [A] → [B] → [D]
                     ↓
                   greet → [C']

C' = new commit (same changes, different hash)
```

**Fast-Forward Merge:**
```
Before:
main:  [A] → [B]
              ↓
            greet → [C] → [D]

After git merge greet (on main):
main, greet:  [A] → [B] → [C] → [D]

No merge commit needed!
```

### Practical Workflow Examples

**Feature Branch Workflow (Merge):**
```bash
# Create feature branch
git switch -c feature-login
# ... make commits ...

# Merge into main when done
git switch main
git merge feature-login
```

**Keep Feature Updated (Rebase):**
```bash
# On feature branch
git switch feature-login

# Get latest main changes
git rebase main

# Now feature has main's changes
# Continue working...
```

### Conflict Resolution Strategy

1. **Identify conflicted files:** `git status`
2. **Open file and find markers:** `<<<<<<<`, `=======`, `>>>>>>>`
3. **Decide what to keep:**
   - Current branch's version
   - Incoming branch's version
   - Combination of both
   - Completely new version
4. **Remove conflict markers**
5. **Test if needed:** Make sure code still works
6. **Stage resolved file:** `git add <file>`
7. **Complete merge:** `git commit` (or `git rebase --continue`)

### Aborting Operations

**If stuck in merge:**
```bash
git merge --abort
```

**If stuck in rebase:**
```bash
git rebase --abort
```

**These restore you to state before merge/rebase!**

### Outcome
✅ Successfully merged and rebased branches. Resolved merge conflicts. Deeply understand the difference between merge and rebase. Know when to use each approach. Understand fast-forward merges. Can handle conflicts confidently.

---

## Exercise 11: Local and Remote Repositories

**Reference:** [Detailed Commands](11_local_remote_repositories.md)  
**Date Completed:** December 5,2025

### Objective
Learn to work with remote repositories. Understand cloning, fetching, pulling, pushing, and remote tracking branches. Simulate collaboration between multiple repository copies.

### Process Followed

1. **Cloned hello Repository:**
   - Used `git clone hello cloned_hello`
   - Created local copy of repository
   - Automatic remote named "origin" created

2. **Examined Cloned Repository:**
   - Checked commit history (identical to original)
   - Viewed remote configuration
   - Listed remote-tracking branches

3. **Made Changes in Original:**
   - Modified README.md in hello repository
   - Committed the change
   - Now original ahead of clone

4. **Fetched Changes in Clone:**
   - Used `git fetch origin`
   - Downloaded new commits but didn't merge
   - Verified commits visible in log
   - Local files unchanged until merge

5. **Merged Fetched Changes:**
   - Used `git merge origin/main`
   - Applied remote changes to local branch
   - README now updated

6. **Created Tracking Branch:**
   - Created local greet branch tracking origin/greet
   - Set up automatic push/pull relationship

7. **Understood git pull:**
   - Learned `git pull` = `git fetch` + `git merge`
   - Single command for common workflow

### Commands Summary
See detailed commands in [11_local_remote_repositories.md](11_local_remote_repositories.md)

### Challenges Faced

- **Challenge 1:** Understanding clone vs copy
  - **Problem:** How is clone different from copying directory?
  - **Solution:** Clone sets up remote tracking automatically
  - **Lesson Learned:**
    - Clone creates remote named "origin"
    - Sets up tracking branches
    - Maintains connection to source
    - Regular copy has no Git relationship

- **Challenge 2:** Fetch vs Pull confusion
  - **Problem:** What's the difference?
  - **Solution:** Fetch downloads, pull downloads + merges
  - **Lesson Learned:**
    - `git fetch` = download only (safe)
    - `git pull` = download + merge (convenience)
    - Fetch lets you review before merging
    - Pull is faster but less control

- **Challenge 3:** Understanding remote-tracking branches
  - **Problem:** What is origin/main vs main?
  - **Solution:** Different types of branches
  - **Lesson Learned:**
    - `main` = local branch (you work here)
    - `origin/main` = remote-tracking branch (read-only snapshot)
    - Remote-tracking updated by fetch/pull
    - Shows state of remote repository

- **Challenge 4:** Setting up tracking branches
  - **Problem:** How to link local branch to remote?
  - **Solution:** Multiple ways to set up tracking
  - **Lesson Learned:**
    - `git checkout -b local origin/remote` (creates and tracks)
    - `git branch --set-upstream-to=origin/branch`
    - Tracking enables `git pull` and `git push` without arguments
    - `git branch -vv` shows tracking relationships

### Key Concepts Learned

1. **What is a Remote?**
   - Named reference to another repository
   - Usually on different machine (GitHub, GitLab)
   - Can be local (for learning/testing)
   - Default remote name: "origin"
   - Stored in `.git/config`

2. **Cloning:**
   - Creates complete copy of repository
   - Sets up "origin" remote automatically
   - Creates remote-tracking branches
   - Checks out main branch (or default)
   - Command: `git clone <source> <destination>`

3. **Remote-Tracking Branches:**
   - Local references to remote branches
   - Read-only (can't commit directly)
   - Named: `remote/branch` (e.g., `origin/main`)
   - Updated by `git fetch` or `git pull`
   - Show state of remote at last fetch

4. **Fetching:**
   - Downloads commits from remote
   - Updates remote-tracking branches
   - Does NOT modify local branches
   - Safe operation (can't break anything)
   - Command: `git fetch origin`

5. **Pulling:**
   - Fetch + Merge in one command
   - Downloads and applies changes
   - Convenient but less control
   - Can cause merge conflicts
   - Command: `git pull origin main`
   - Equivalent to: `git fetch origin && git merge origin/main`

6. **Pushing:**
   - Uploads local commits to remote
   - Updates remote branch
   - Requires write permissions
   - Can be rejected if remote has new commits
   - Command: `git push origin main`

7. **Branch Tracking:**
   - Links local branch to remote branch
   - Enables push/pull without arguments
   - `git status` shows ahead/behind info
   - Set during clone automatically
   - Can be set manually later

8. **The Three Types of Branches:**
```
   Local branch:           main
   Remote-tracking branch: origin/main  
   Remote branch:          (on remote server)
```

### Visual Understanding

**Repository Relationships:**
```
Original (hello)              Clone (cloned_hello)
├── main                      ├── main (local)
├── greet                     ├── origin/main (remote-tracking)
└── .git/                     ├── origin/greet (remote-tracking)
                              └── .git/
                                  └── config (has remote "origin")
```

**Fetch vs Pull:**
```
git fetch:
Remote → origin/main (updated) ✓
         main (unchanged) ✗

git pull:
Remote → origin/main (updated) ✓
      →  main (merged) ✓
```

**Workflow:**
```
1. Original: Make change → commit
2. Clone: git fetch → see changes in origin/main
3. Clone: git merge origin/main → apply changes to main
4. (Or) Clone: git pull → fetch + merge in one step
```

### Tracking Branch Setup

**Check tracking:**
```bash
git branch -vv
```

**Output example:**
```
* main  abc1234 [origin/main] Latest commit
  greet def5678 [origin/greet: ahead 2] Latest commit
```

**Meaning:**
- `main` tracks `origin/main`, up to date
- `greet` tracks `origin/greet`, 2 commits ahead (need to push)

### Common Remote Commands

| Command | Purpose |
|---------|---------|
| `git remote` | List remotes |
| `git remote -v` | List remotes with URLs |
| `git remote add <name> <url>` | Add new remote |
| `git remote show <name>` | Detailed remote info |
| `git remote remove <name>` | Remove remote |
| `git remote rename <old> <new>` | Rename remote |

### Common Fetch/Pull/Push Commands

| Command | Purpose |
|---------|---------|
| `git fetch origin` | Fetch all branches from origin |
| `git fetch origin main` | Fetch only main branch |
| `git pull` | Fetch and merge (tracking branch) |
| `git pull origin main` | Fetch and merge specific branch |
| `git push origin main` | Push main to origin |
| `git push origin --all` | Push all branches |
| `git push -u origin main` | Push and set tracking |

### Basic Collaboration Workflow

**Most common daily workflow:**
```bash
# Start of day: Get latest changes
git pull

# Work on feature
git checkout -b feature-branch
# ... make changes ...
git commit -m "Add feature"

# Push your work
git push origin feature-branch
```

### Advanced Workflow (with Rebase)

**For teams that use rebase workflow (advanced, not standard):**
```bash
# Start of day: Get latest changes
git pull

# Work on feature
git checkout -b feature-branch
# ... make changes ...
git commit -m "Add feature"

# Update with latest main before pushing (ADVANCED)
git checkout main
git pull
git checkout feature-branch
git rebase main  # Advanced: Creates linear history

# Push your work
git push origin feature-branch
```

**Note:** The rebase step is **not** part of a basic workflow. Most developers use `git merge` instead of `git rebase` for integrating changes. Rebase is an advanced technique used by some teams to maintain linear history, but it's optional and requires understanding of Git internals.

### Practical Use Cases

- **Team collaboration:** Everyone clones central repository, pushes/pulls changes
- **Backup:** Push to remote server (GitHub) for backup
- **Multiple machines:** Work on laptop, push, pull on desktop
- **Code review:** Push branch, create pull request
- **Open source:** Fork repository, clone fork, contribute

### Important Notes

1. **origin is just a name:**
   - Convention for primary remote
   - Could be named anything
   - Can have multiple remotes (origin, upstream, etc.)

2. **Fetch is safe:**
   - Never changes local branches
   - Always safe to run
   - Good to fetch regularly

3. **Pull can conflict:**
   - If remote and local both changed same file
   - Resolve like merge conflicts
   - Consider fetching first to review

4. **Push can be rejected:**
   - If remote has commits you don't have
   - Solution: Pull first, then push
   - Never force push on shared branches

### Outcome
✅ Successfully cloned repository and set up remote tracking. Understand the difference between fetch and pull. Can work with remote-tracking branches. Ready to learn about bare repositories and proper remote workflow!

---

## Exercise 12: Bare Repositories

**Reference:** [Detailed Commands](12_bare_repositories.md)  
**Date Completed:** December 5, 2025

### Objective
Understand bare repositories and their role in collaboration. Create a central bare repository and use it as a hub for multiple working repositories. Complete the full push/pull workflow.

### Process Followed

1. **Created Bare Repository:**
   - Used `git clone --bare hello hello.git`
   - Created repository with no working directory
   - Contains only Git database

2. **Added Bare Repo as Remote:**
   - Added hello.git as remote named "shared" in hello
   - Verified remote configuration

3. **Pushed to Bare Repository:**
   - Modified README in hello
   - Committed change
   - Pushed to shared (bare repository)

4. **Pulled from Bare Repository:**
   - Added shared remote in cloned_hello
   - Fetched from shared
   - Merged changes
   - Verified README updated

5. **Understood the Workflow:**
   - Bare repo acts as central hub
   - Multiple developers push/pull from it
   - Simulates real-world GitHub workflow

### Commands Summary
See detailed commands in [12_bare_repositories.md](12_bare_repositories.md)

### Challenges Faced

- **Challenge 1:** Understanding what "bare" means
  - **Problem:** Why no working directory?
  - **Solution:** Researched purpose of bare repos
  - **Lesson Learned:**
    - Bare = database only
    - Can't edit files directly
    - Prevents working directory confusion
    - Used for central/shared repositories

- **Challenge 2:** Why not push to regular repository?
  - **Problem:** Can't we just push to hello directly?
  - **Solution:** Tried to understand the issue
  - **Lesson Learned:**
    - Pushing to non-bare repo updates Git history
    - But doesn't update working directory
    - Working directory becomes out of sync
    - Causes confusion about current state
    - Bare repos avoid this entirely

- **Challenge 3:** Bare repository structure
  - **Problem:** What's inside a bare repository?
  - **Solution:** Examined hello.git directory
  - **Lesson Learned:**
    - Contains what's normally in .git/
    - No working directory files
    - Same objects, refs, config
    - Just organized differently

- **Challenge 4:** Multiple remotes
  - **Problem:** Can one repository have multiple remotes?
  - **Solution:** Added both origin and shared
  - **Lesson Learned:**
    - Can have unlimited remotes
    - Common: origin (fork), upstream (original)
    - Each remote is just a name + URL
    - Choose which to push/pull from

### Key Concepts Learned

1. **Bare Repository:**
   - Repository with NO working directory
   - Contains only Git database
   - Created with: `git clone --bare` or `git init --bare`
   - Convention: named with .git extension
   - Cannot make commits directly
   - Used as central hub

2. **Bare vs Non-Bare:**
   
   **Non-bare (normal):**
```
   my-project/
   ├── .git/ (Git database)
   ├── file1.txt (working files)
   └── file2.txt
```
   
   **Bare:**
```
   my-project.git/
   ├── HEAD (Git database contents)
   ├── config
   ├── objects/
   └── refs/
```

3. **Why Bare Repositories:**
   - Safe to push to (no working directory to conflict)
   - Central collaboration point
   - What GitHub/GitLab use
   - Multiple developers can push/pull safely
   - No confusion about working directory state

4. **The Problem with Non-Bare:**
```
   If you push to non-bare repository:
   - Git history updated ✓
   - Working directory unchanged ✗
   - Files don't match what's committed
   - Developer sees old files but Git has new commits
   - Very confusing!
```

5. **Central Repository Workflow:**
```
   Developer A (working) → Push → Bare Repo → Pull ← Developer B (working)
   
   Everyone:
   - Works in their own repository
   - Pushes finished work to bare repo
   - Pulls others' work from bare repo
```

6. **Multiple Remotes:**
   - One repository can have many remotes
   - Each is just a name + URL
   - Common patterns:
     - `origin` - where you cloned from
     - `upstream` - original project (for forks)
     - `shared` - team's central repository

7. **Bare Repository Operations:**
   - **Can do:** Clone, fetch, push, pull
   - **Cannot do:** Checkout, commit directly, edit files
   - **Purpose:** Storage and coordination only

8. **Real-World Analogy:**
```
   Bare Repository = Library
   - Stores all books (commits)
   - People check out books (pull)
   - People return books (push)
   - Library doesn't "use" the books

   Working Repository = Your Desk
   - You read and edit here
   - You have working copies
   - You do actual work
```

### Visual Understanding

**Repository Structure:**
```
work/
├── hello/                    ← Working repository
│   ├── .git/                 ← Git database
│   ├── lib/hello.sh          ← Working files
│   └── README.md
│
├── hello.git/                ← Bare repository
│   ├── HEAD                  ← Git database (exposed)
│   ├── config
│   ├── objects/
│   └── refs/
│   (no working files!)
│
└── cloned_hello/             ← Another working repository
    ├── .git/
    ├── lib/hello.sh
    └── README.md
```

**Collaboration Flow:**
```
┌─────────────┐
│   hello     │ (Developer 1)
│  (working)  │
└──────┬──────┘
       │ push
       ↓
┌─────────────┐
│  hello.git  │ (Central/Bare)
│   (bare)    │
└──────┬──────┘
       │ pull
       ↓
┌─────────────┐
│cloned_hello │ (Developer 2)
│  (working)  │
└─────────────┘
```

**GitHub Workflow (Real World):**
```
Your Laptop              GitHub                Teammate's Laptop
┌──────────┐            ┌────────┐            ┌──────────┐
│ my-repo  │  push →    │  bare  │  ← pull   │ my-repo  │
│(working) │            │  repo  │            │(working) │
└──────────┘            └────────┘            └──────────┘
```

### Practical Workflow Example

**Setup:**
```bash
# On server (or GitHub)
git init --bare project.git

# Developer 1
git clone server:project.git
cd project
# ... make changes ...
git push origin main

# Developer 2
git clone server:project.git
cd project
git pull origin main
# ... sees Developer 1's changes!
```

### Common Bare Repository Use Cases

1. **Team Collaboration:**
   - Central server with bare repo
   - All team members push/pull from it

2. **Backup:**
   - Bare repo on backup server
   - Push for safe storage

3. **CI/CD:**
   - Bare repo triggers build pipelines
   - Pull for testing/deployment

4. **GitHub/GitLab:**
   - When you push to GitHub, you're pushing to a bare repo
   - When you clone, you're cloning from a bare repo

### Commands Comparison

| Operation | Working Repo | Bare Repo |
|-----------|-------------|-----------|
| Edit files | ✅ Yes | ❌ No |
| Commit | ✅ Yes | ❌ No |
| Push to | ⚠️ Problematic | ✅ Perfect |
| Pull from | ✅ Yes | ✅ Yes |
| Clone from | ✅ Yes | ✅ Yes |

### Creating Bare Repository - Two Methods

**Method 1: Clone existing repository**
```bash
git clone --bare existing-repo repo.git
```

**Method 2: Initialize from scratch**
```bash
mkdir repo.git
cd repo.git
git init --bare
```

### Outcome
✅ Understand bare repositories and their purpose. Successfully created central bare repository and used it as collaboration hub. Completed full Git workflow: clone, modify, commit, push, fetch, merge. Understand how GitHub/GitLab work internally. **PROJECT COMPLETE!**
