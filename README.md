# 📘 Git Commands – Complete Reference

Git is a **distributed version control system** that helps developers track changes, collaborate, and maintain project history.
This document consolidates **all essential Git commands** into one place for quick reference.

---

## 🔧 Setup & Configuration

```bash
git config --global user.name "Your Name"      # Set author name for commits
git config --global user.email "you@example.com"  # Set author email
git config --list                              # Show all Git configs
git config --global alias.co checkout          # Create an alias
git config --global core.editor nano           # Set default editor
```

---

## 📂 Repository Initialization

```bash
git init [project-name]      # Initialize a new repo
git clone <url>              # Clone an existing repo
git clone -b <branch> <url>  # Clone specific branch
git clone <url> <dir>        # Clone into a directory
```

---

## 📄 Staging & Committing

```bash
git status                   # Show working/staged/untracked files
git add <file>               # Stage a file
git add .                    # Stage all changes
git rm <file>                # Remove a file
git mv <old> <new>           # Rename/move a file

git commit -m "msg"          # Commit staged changes
git commit -am "msg"         # Stage + commit tracked files
git commit --amend           # Edit the last commit
git commit -p                # Commit changes interactively
```

---

## 🌳 Branching & Switching

```bash
git branch                   # List branches
git branch <name>            # Create branch
git checkout <name>          # Switch to branch
git checkout -b <name>       # Create + switch
git switch <name>            # Switch (modern command)
git branch -d <name>         # Delete branch
git branch -D <name>         # Force delete branch
git merge <branch>           # Merge branch into current
git rebase <branch>          # Reapply commits onto another branch
```

---

## 🔄 Remote Repositories

```bash
git remote add origin <url>  # Add remote
git remote -v                # List remotes

git fetch                    # Fetch changes (no merge)
git fetch --all              # Fetch all remotes
git pull                     # Fetch + merge
git pull --rebase            # Fetch + rebase

git push origin <branch>     # Push branch
git push -u origin <branch>  # Push + set upstream
git push --tags              # Push all tags
git push --force             # Force push (dangerous!)
```

---

## 📜 Logs & History

```bash
git log                                # Commit history
git log --oneline --graph --decorate   # Compact log with graph
git log --author="name"                # Filter by author
git log --grep="fix"                   # Search by commit message
git log --stat                         # Show changes per commit
git show <commit>                      # Show details of commit
git reflog                             # Show reference log
```

---

## 🔍 Diffs & Inspecting

```bash
git diff                # Show unstaged changes
git diff --staged       # Show staged changes
git diff <id1> <id2>    # Compare commits
git diff <branch1> <branch2>   # Compare branches
git blame <file>        # Show who last changed each line
```

---

## ↩️ Undoing & Resetting

```bash
git reset <file>              # Unstage file
git reset --hard <commit>     # Reset repo to commit (⚠️ destructive)
git revert <commit>           # Safely undo commit with new commit
git checkout -- <file>        # Discard file changes
git restore <file>            # Modern discard command
git restore --staged <file>   # Unstage file
```

---

## 📦 Stashing

```bash
git stash               # Stash changes
git stash list          # List stashes
git stash pop           # Apply + drop stash
git stash apply         # Apply but keep stash
git stash drop          # Delete stash
```

---

## 🏷️ Tagging

```bash
git tag                         # List tags
git tag v1.0                    # Lightweight tag
git tag -a v1.0 -m "msg"        # Annotated tag
git push origin --tags          # Push tags
git tag -d v1.0                 # Delete local tag
```

---

## ⚡ Advanced Commands

```bash
git cherry-pick <commit>     # Apply a commit onto current branch
git rebase -i HEAD~n         # Interactive rebase
git reflog                   # Recover lost commits
git clean -n                 # Preview files to delete
git clean -f                 # Delete untracked files
git bisect                   # Binary search for a bug
```

---

## 🛠️ Workflow Tips

1. **Commit often** → small commits are easier to track.
2. **Use branches** → isolate features, fixes, and experiments.
3. **Pull before you push** → always stay updated with remote.
4. **Use `.gitignore`** → keep unnecessary files out of version control.
5. **Avoid `--force` pushes** unless absolutely necessary.

---

## 📚 Resources

* [Pro Git Book (Free)](https://git-scm.com/book/en/v2)
* [Git Documentation](https://git-scm.com/docs)
* [GitHub Training](https://training.github.com/)



---

Would you like me to also **generate this README as a polished PDF** (with sections, formatting, and examples) so you can share it directly as a one-pager guide?

