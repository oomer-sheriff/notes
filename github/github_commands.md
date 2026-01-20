# GitHub & Git Command Guide (Comprehensive)

A comprehensive guide covering essential, intermediate, and advanced commands for Version Control (Git) and Platform Interaction (GitHub).

## 1. Setup & Configuration

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git config` | `git config --global user.name "Name"` | Set identity. | Attribution in commit history. |
| `git config` | `git config --global core.editor "code --wait"` | Set default editor. | Opens VS Code for commit messages instead of Vim. |
| `git config` | `git config --global alias.co checkout` | Create shortcuts. | Speed up typing (`git co`). |
| `git init` | `git init` | Initialize a repo. | Start tracking a project. |
| `git clone` | `git clone <url>` | Download a repo. | Get code from GitHub. |

## 2. Basic Workflow (Daily Use)

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git status` | `git status` | Check repo state. | "What files did I change?" |
| `git add` | `git add .` | Stage changes. | Prepare files for commit. |
| `git commit` | `git commit -m "msg"` | Save changes. | Create a checkpoint in history. |
| `git push` | `git push origin main` | Upload commits. | Send code to GitHub. |
| `git pull` | `git pull origin main` | Download & Merge. | Get team's changes. |
| `git fetch` | `git fetch --all` | Download only. | "See" changes without merging them yet. |

## 3. Branches & Tags

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git branch` | `git branch` | List branches. | See where you are (`* main`). |
| `git checkout` | `git checkout -b feature`| Create & Switch. | Start new work isolated from main. |
| `git switch` | `git switch -c feature` | Modern syntax for checkout. | clearer intent than `checkout`. |
| `git tag` | `git tag v1.0.0` | Create a tag. | Mark a release point. |
| `git push --tags`| `git push origin --tags` | Upload tags. | Push releases to GitHub. |

## 4. Advanced Snapshotting & History

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git diff` | `git diff --staged` | Show changes in Staging vs HEAD. | "What am I about to commit?" |
| `git log` | `git log --oneline --graph --all` | ASCII graph of branches. | Visualizing the commit tree structure. |
| `git blame` | `git blame file.py` | Line-by-line authorship. | "Who introduced this bug?" |
| `git show` | `git show HEAD~1` | details of previous commit. | Inspecting the last change. |

## 5. Advanced Merging & Rebasing

### Merge vs Rebase
*   **Merge**: `git merge feature` creates a "Merge Commit". Preserves history exactly as it happened. Good for public branches.
*   **Rebase**: `git rebase main` rewrites history. Takes your feature branch commits and "replays" them on top of the latest main.
    *   *Danger*: NEVER rebase a shared branch that others have pulled.

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git merge` | `git merge feature` | Combine branches. | Bringing finished feature into main. |
| `git rebase` | `git rebase -i HEAD~3` | Interactive Rebase. | Squash, Edit, or Reorder last 3 commits. |
| `git cherry-pick` | `git cherry-pick <hash>` | Copy specific commit. | Applying a hotfix from `main` to `release`. |
| `git stash` | `git stash push -m "wip"` | Shelve changes. | Switching branches without committing. |
| `git stash pop` | `git stash pop` | Restore shelved changes. | Resuming work. |

## 6. Undo & Recovery (The Panic Button)

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git reset` | `git reset --soft HEAD~1` | Undo commit, keep changes. | "I made a typo in the last commit message." |
| `git reset` | `git reset --hard origin/main` | DESTROY local changes. | "Everything is broken, reset to remote." |
| `git revert` | `git revert <hash>` | Create undo commit. | Safe Undo for public history. |
| `git reflog` | `git reflog` | Log of all HEAD movements. | Recovering "lost" commits. |
| `git clean` | `git clean -fd` | remove untracked files. | Cleaning up build artifacts. |

## 7. GitHub CLI (`gh`)

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `auth` | `gh auth login` | Authenticate. | Setup. |
| `repo` | `gh repo create` | Create remote repo. | No browser needed. |
| `pr` | `gh pr create --web` | Create PR. | Workflow speed. |
| `run` | `gh run watch` | Watch CI/CD. | Debugging Actions. |

---

## 8. GitHub Actions Basics
Automate workflows in `.github/workflows/main.yml`.

```yaml
name: CI
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: echo "Hello World"
```
