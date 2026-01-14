# GitHub & Git Command Guide

This guide covers the essential commands for working with GitHub and Git. It distinguishes between **Git** (the version control system) and **GitHub** (the hosting platform), and includes commands for both the standard `git` CLI and the **GitHub CLI** (`gh`).

## 1. Setup & Configuration
Before using Git, you need to configure your identity.

| Command | Description | Why user it? |
| :--- | :--- | :--- |
| `git config --global user.name "Your Name"` | Sets the name attached to your commits. | Accurate attribution in history. |
| `git config --global user.email "you@example.com"` | Sets the email attached to your commits. | accurate attribution; links to GitHub account. |
| `git config --global -l` | Lists all your configuration settings. | To verify your setup. |

## 2. Getting & Creating Projects
Starting a new repository or getting one from GitHub.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `git init` | Initializes a new local repository in the current folder. | Turns a regular folder into a Git-tracked project. |
| `git clone <url>` | Downloads a project and its entire history from GitHub. | To start working on an existing remote project locally. |

## 3. Basic Snapshotting
Saving changes to the history.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `git status` | Shows the state of your working directory (modified, staged files). | To see what's changed before committing. |
| `git add <file>` | Stages a file (prepares it for commit). | To select specific changes for the next snapshot. |
| `git add .` | Stages all changes in the current directory. | Quick way to include everything. |
| `git commit -m "Message"` | Records the staged changes as a new snapshot in history. | To permanently save your work checkpoint. |
| `git reset <file>` | Unstages a file but keeps changes in working directory. | If you accidentally added a file you didn't mean to commit. |

## 4. Branching & Merging
Working on parallel versions of your code.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `git branch` | Lists local branches. | To see where you are and what creates exist. |
| `git branch <name>` | Creates a new branch. | To start working on a new feature in isolation. |
| `git checkout <name>` | Switches to the specified branch. | To change context to another line of development. |
| `git switch <name>` | (Newer) Switches to the specified branch. | Same as checkout, but dedicated command. |
| `git checkout -b <name>` | Creates and switches to a new branch in one step. | Efficiency. |
| `git merge <branch>` | Combines the specified branch into the current one. | To bring feature changes back into the main branch. |
| `git branch -d <name>` | Deletes a branch. | Cleanup after merging. |

## 5. Sharing & Updating Projects
Interacting with GitHub.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `git remote -v` | Lists connected remote repositories. | To verify where your code is being pushed/pulled. |
| `git remote add origin <url>` | Connects local repo to a GitHub repository. | To link a local project to GitHub. |
| `git fetch` | Downloads new data from GitHub but doesn't integrate it. | To see what others have done without affecting your work. |
| `git pull` | Fetches and merges changes from the remote branch. | To update your local code with the latest from GitHub. |
| `git push origin <branch>` | Uploads your local branch changes to GitHub. | To share your work or save it to the cloud. |

## 6. Inspection & Comparison
Reviewing history and changes.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `git log` | Lists commit history. | To see what happened recently. |
| `git blame <file>` | Shows who modified each line of a file and when. | To find out who wrote specific code or when a bug was introduced. |
| `git diff` | Shows unstaged changes. | To see what you just modified. |
| `git show <commit_id>` | Shows metadata and content changes of a specific commit. | To inspect a specific past change. |

## 7. Advanced / Undo
Fixing mistakes.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `git stash` | Temporarily shelves changes. | To switch branches without committing unfinished work. |
| `git stash pop` | Restores stashed changes. | To bring back your shelved work. |
| `git revert <commit>` | Creates a new commit that undoes the changes of a previous one. | Safe way to undo shared history. |
| `git reset --hard` | Resets everything to the last commit (DESTROYS CHANGES). | To wipe clean a messy working state. |

## 8. GitHub CLI (`gh`)
Official CLI for interacting with GitHub features (Issues, PRs) directly from the terminal.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `gh auth login` | Authenticates with GitHub. | Required to use the CLI. |
| `gh repo create` | Creates a new repository on GitHub. | Create remote repo without leaving terminal. |
| `gh pr create` | Creates a Pull Request from current branch. | Workflow efficiency; no need to open browser. |
| `gh pr list` | Lists Pull Requests in the current repo. | Quick overview of open work. |
| `gh pr checkout <number>` | Checks out a PR branch locally. | Easy way to review someone else's code. |
| `gh issue create` | Creates a new issue. | Reporting bugs or tasks quickly. |

---
**Note**: `git` commands handle the *code history*, while `gh` commands interact with *GitHub features* (Pull Requests, Issues, Actions).
