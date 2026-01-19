# GitHub & Git Command Guide (Deep Dive)

A comprehensive guide covers the essential and advanced commands for Version Control (Git) and Platform Interaction (GitHub).

## 1. Setup & Configuration

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git config` | `git config --global user.name "Name"` | Set identity. | Attribution in commit history. |
| `git config` | `git config --global core.editor "code --wait"` | Set default editor. | Opens VS Code for commit messages instead of Vim. |
| `git config` | `git config --global alias.co checkout` | Create shortcuts. | Speed up typing (`git co`). |

## 2. Advanced Snapshotting & History

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git diff` | `git diff --staged` | Show changes in Staging vs HEAD. | "What am I about to commit?" |
| `git log` | `git log --oneline --graph --all` | ASCII graph of branches. | Visualizing the commit tree structure. |
| `git blame` | `git blame file.py` | Line-by-line authorship. | "Who introduced this bug?" (Use VS Code GitLens extension for this). |
| `git show` | `git show HEAD~1` | details of previous commit. | Inspecting the last change. |

## 3. Advanced Branching & Merging strategies

### Merge vs Rebase
*   **Merge**: `git merge feature` creates a "Merge Commit". Preserves history exactly as it happened. Good for public branches.
*   **Rebase**: `git rebase main` rewrites history. Takes your feature branch commits and "replays" them on top of the latest main.
    *   *Why?* Keeps history linear and clean.
    *   *Danger*: NEVER rebase a shared branch that others have pulled.

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git rebase` | `git rebase -i HEAD~3` | Interactive Rebase. | Squash, Edit, or Reorder last 3 commits. "Squashing WIP commits". |
| `git cherry-pick` | `git cherry-pick <hash>` | Copy a specific commit to current branch. | Applying a hotfix from `main` to a `release` branch. |
| `git checkout` | `git checkout -b new-branch` | Create & Switch. | Starting new work. |
| `git stash` | `git stash push -m "wip"` | Shelve changes. | Switching branches without committing half-finished work. |
| `git stash pop` | `git stash pop` | Restore shelved changes. | Resuming work. |

## 4. Undo & Recovery (The Panic Button)

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git reset` | `git reset --soft HEAD~1` | Undo commit, keep changes staged. | "I made a typo in the last commit message/code." |
| `git reset` | `git reset --hard origin/main` | DESTROY local changes. Match remote. | "Everything is broken, reset to known good state." |
| `git revert` | `git revert <hash>` | Create a *new* commit that undoes changes. | Safe Undo for public history. |
| `git reflog` | `git reflog` | Log of all HEAD movements. | Recovering "lost" commits after a bad rebase. |
| `git clean` | `git clean -fd` | remove untracked files/dirs. | Cleaning up build artifacts. |

## 5. Debugging with Git

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `git bisect` | `git bisect start` -> `bad` -> `good` | Binary Search for bugs. | Automatically finds *which* commit introduced a bug by hopping through history. |

## 6. GitHub CLI (`gh`)
Official tool to automate GitHub from terminal.

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `auth` | `gh auth login` | Authenticate. | Setup. |
| `repo` | `gh repo create` | Create remote repo. | No browser needed. |
| `pr` | `gh pr create --web` | Create PR from current branch. | Workflow speed. |
| `pr` | `gh pr checkout 123` | Pull a PR locally to test it. | Reviewing code. |
| `run` | `gh run list` | List GitHub Actions runs. | Checking Build/Test status. |
| `run` | `gh run watch` | Stream logs of running Action. | Debugging CI/CD. |

---

## 7. GitHub Actions (CI/CD) Basics
Automate workflows (Testing, Deployment) on GitHub events.
*   **File location**: `.github/workflows/main.yml`

### Structure
```yaml
name: CI Pipeline

on: [push, pull_request]  # Trigger

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3     # Clone repo
      - uses: actions/setup-python@v4 # Install Python
        with:
          python-version: '3.10'
      - name: Install Dependencies
        run: pip install -r requirements.txt
      - name: Run Tests
        run: pytest
```

*   **Secrets**: Store keys in `Settings > Secrets` and access via `${{ secrets.API_KEY }}`.
