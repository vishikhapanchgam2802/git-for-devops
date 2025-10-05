# 🧑‍💻 Git Commands Essentials for DevOps

A quick reference guide to the most useful Git commands for DevOps.

---

## 🔧 Git Configuration

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --list          # View current configuration

## Starting a Repository

git init                   # Initialize a new Git repository
git clone <repo_url>       # Clone an existing repository

## Working with Files

git status                 # Check file status
git add <file_name>        # Stage a specific file
git add .                  # Stage all files
git reset <file_name>      # Unstage a file
git rm <file_name>         # Remove file from working directory

## Committing Changes
git commit -m "Your commit message"   # Commit staged changes
git commit -am "Commit tracked changes"  # Add and commit tracked files in one step

## Branching

git branch                 # List branches
git branch <branch_name>   # Create a new branch
git checkout <branch_name> # Switch to a branch
git checkout -b <branch_name>  # Create and switch to a new branch
git merge <branch_name>    # Merge a branch into current branch
git branch -d <branch_name>  # Delete a branch


