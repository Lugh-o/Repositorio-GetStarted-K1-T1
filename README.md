
# 🧠 Git Cheat Sheet

## ⚙️ Setup

> Configuring user information used across all local repositories

| Command | Description |
|--------|-------------|
| `git config --global user.name "[name]"` | Set your name for commits |
| `git config --global user.email "[email]"` | Set your email for commits |
| `git config --global color.ui auto` | Enable colored Git output |

---

## 🏁 Setup & Init

| Command | Description |
|--------|-------------|
| `git init` | Initialize an existing directory as a Git repository |
| `git clone [url]` | Clone a remote Git repository |

---

## 🗂️ Stage & Snapshot

> Working with snapshots and the Git staging area

| Command | Description |
|--------|-------------|
| `git status` | Show modified files in the working directory, staged for your next commit |
| `git add [file]` | Add a file as it looks now to your next commit (stage) |
| `git reset [file]` | Unstage a file while retaining the changes in working directory |
| `git diff` | Show what is changed but not staged |
| `git diff --staged` | Show what is staged but not yet committed |
| `git commit -m "[message]"` | Commit your staged content as a new commit snapshot |

---

## 🌿 Branch & Merge

> Isolate work, change context, and integrate changes

| Command | Description |
|--------|-------------|
| `git branch` | List all branches, with * indicating the current branch |
| `git branch [branch-name]` | Create a new branch |
| `git checkout [branch]` | Switch to a branch |
| `git merge [branch]` | Merge another branch into the current one |
| `git log` | View commit history |

---

## 🔍 Inspect & Compare

| Command | Description |
|--------|-------------|
| `git log` | Show commit history |
| `git log branchB..branchA` | Show commits on A not in B |
| `git log --follow [file]` | Track changes to a file across renames |
| `git diff branchB...branchA` | Show difference between two branches |
| `git show [SHA]` | Show a specific Git object |

---

## 🚧 Tracking Path Changes

| Command | Description |
|--------|-------------|
| `git rm [file]` | Remove a file and stage the removal |
| `git mv [old] [new]` | Rename/move a file and stage the change |
| `git log --stat -M` | Log with rename detection |

---

## 🙈 Ignoring Patterns

> Prevent staging unwanted files

- Create a `.gitignore` file and add patterns like:
  ```
  logs/
  *.notes
  pattern*/
  ```
- Global ignore:  
  `git config --global core.excludesfile [file]`

---

## 🔄 Share & Update

> Sync with a remote repository

| Command | Description |
|--------|-------------|
| `git remote add [alias] [url]` | Add a remote URL as an alias |
| `git fetch [alias]` | Fetch all branches from the remote |
| `git merge [alias]/[branch]` | Merge a remote-tracking branch into current branch |
| `git push [alias] [branch]` | Push commits to the remote repository |
| `git pull` | Fetch and merge from remote repo |

---

## ✍️ Rewrite History

| Command | Description |
|--------|-------------|
| `git rebase [branch]` | Replay current commits on top of another branch |
| `git reset --hard [commit]` | Reset index and working tree to a specific commit |

---

## 🧰 Temporary Commits

| Command | Description |
|--------|-------------|
| `git stash` | Stash current changes |
| `git stash list` | List stashed changes |
| `git stash pop` | Apply and remove top stash |
| `git stash drop` | Remove top stash without applying |

---