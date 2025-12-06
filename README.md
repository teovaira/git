# Git Learning Project

A comprehensive hands-on guide to learning Git fundamentals through practical exercises, covering everything from basic commands to advanced concepts like branching, merging, rebasing, and repository management.

## About This Project

This project contains 12 progressive exercises that teach Git version control from the ground up. Each exercise builds upon previous knowledge and includes detailed documentation with command examples, explanations, and a comprehensive project report.

## Project Structure

```
work/
├── README.md                              # This file
├── GIT_PROJECT_REPORT.md                  # Comprehensive project report
├── 01_setup_git.md                        # Exercise 1: Git installation and configuration
├── 02_git_commits.md                      # Exercise 2: Creating commits
├── 03_history.md                          # Exercise 3: Viewing commit history
├── 04_check_it_out.md                     # Exercise 4: Navigating commits
├── 05_tag_me.md                           # Exercise 5: Tagging versions
├── 06_changed_your_mind.md                # Exercise 6: Undoing changes
├── 07_move_it.md                          # Exercise 7: Moving files with Git
├── 08_blobs_trees_commits.md              # Exercise 8: Git internals
├── 09_branching.md                        # Exercise 9: Creating and managing branches
├── 10_conflicts_merging_rebasing.md       # Exercise 10: Resolving conflicts
├── 11_local_remote_repositories.md        # Exercise 11: Working with remotes
├── 12_bare_repositories.md                # Exercise 12: Bare repositories
├── hello/                                 # Practice repository (submodule)
├── hello.git/                             # Bare repository
└── cloned_hello/                          # Cloned practice repository (submodule)
```

## Prerequisites

- Git version 2.23 or higher
- Basic command line knowledge
- A terminal/shell application

## Installation

### Install Git

**Linux (Debian/Ubuntu):**
```bash
sudo apt-get update
sudo apt-get install git
```

**macOS:**
```bash
brew install git
```

**Windows:**
Download from [git-scm.com](https://git-scm.com/download/win)

### Verify Installation

```bash
git --version
```

## Getting Started

### Clone This Repository

```bash
git clone https://platform.zone01.gr/git/tvairakt/git.git
cd git
```

### Initialize and Update Submodules

**Important:** This project uses Git submodules for the practice repositories. After cloning, you must initialize and update the submodules to access the full commit histories:

```bash
git submodule init
git submodule update
```

Alternatively, you can clone with submodules in one step:

```bash
git clone --recurse-submodules https://platform.zone01.gr/git/tvairakt/git.git
```

### Explore the Exercises

Each exercise file (01-12) contains:
- Clear objectives
- Step-by-step commands
- Expected outputs
- Explanations of concepts
- Command summary tables

Start with `01_setup_git.md` and progress sequentially through the exercises.

## Learning Path

1. **Basics (Exercises 1-3)**: Setup, commits, and history
2. **Navigation (Exercises 4-5)**: Checking out commits and tagging
3. **Changes Management (Exercises 6-7)**: Undoing changes and moving files
4. **Internals (Exercise 8)**: Understanding Git's internal structure
5. **Branching (Exercises 9-10)**: Creating branches and resolving conflicts
6. **Collaboration (Exercises 11-12)**: Remote repositories and bare repos

## Key Concepts Covered

- Git configuration and setup
- Staging and committing changes
- Viewing and navigating history
- Tagging releases
- Reverting and amending changes
- Git internals (blobs, trees, commits)
- Branching and merging
- Conflict resolution
- Rebasing vs merging
- Remote repositories
- Bare repositories
- Submodules

## Documentation

- **[GIT_PROJECT_REPORT.md](GIT_PROJECT_REPORT.md)**: Detailed report covering all exercises, challenges faced, and lessons learned
- **Individual exercise files**: Step-by-step guides for each topic

## Contributing

This is a personal learning project. Feel free to use it as a reference for your own Git learning journey!

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

This project was created as part of the Zone01 Git learning curriculum.

---

**Happy Learning!** 🚀
