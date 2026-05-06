# git-command-showcase.

## Initialize Repository
git init  
# Create a new local Git repository

## Clone Repository
git clone <repository-url>  
# Copy a remote repository to your system

## Check Status
git status  
# Show current changes (tracked/untracked files)

## Add Single File
git add filename  
# Stage one file

## Stage All Files
git add .  
# Stage all changes

## Commit Changes
git commit -m "message"  
# Save staged changes with a message

## View Commit History
git log  
# Show all commits

## Push Changes
git push  
# Upload commits to remote repository

## Push First Time
git push -u origin main  
# Link branch and push first time

## Pull Latest Changes
git pull  
# Fetch + merge changes from remote

## Fetch Changes
git fetch  
# Get changes without merging

## Show Differences
git diff  
# Show file differences

## Remove File
git rm filename  
# Delete file from Git and system

## Reset Changes
git reset --hard  
# Remove all local changes (⚠️ dangerous)

---

## 🌿 Branching

## Create Branch
git checkout -b branch-name  
# Create and switch to new branch

## Switch Branch
git checkout branch-name  
# Move to another branch

## List Branches
git branch  
# Show all branches

## Merge Branch
git merge branch-name  
# Merge another branch into current

## Delete Branch
git branch -d branch-name  
# Delete a branch



##  Stash (Temporary Save)

## Save Work
git stash  
# Temporarily save unfinished work

## View Stash List
git stash list  
# Show all stashes

## Apply Stash
git stash apply  
# Apply saved work (keep stash)

## Pop Stash
git stash pop  
# Apply and remove stash

---

## Remote Repository

## Add Remote
git remote add origin <repository-url>  
# Connect local repo to GitHub

## View Remote
git remote -v  
# Show remote URLs

---



## Amend Commit
git commit --amend  
# Edit last commit message or add changes

## Rebase Branch
git rebase branch-name  
# Reapply commits on top of another branch

## Cherry Pick
git cherry-pick <commit-id>  
# Apply specific commit from another branch

## View Graph
git log --oneline --graph --all  
# Show commit history in graph format

## Restore File
git restore filename  
# Restore file to last committed state

## Clean Untracked Files
git clean -f  
# Remove untracked files
