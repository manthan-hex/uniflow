# Git & GitHub Command Helpbook

This guide covers all the Git and GitHub workflow commands we used and discussed in this session.

---

## 1. Initializing and Setup

### Initialize Git Repository
If you start a project from scratch and it isn't tracked by Git yet:
```bash
git init
```

### Link Local Repository to GitHub
Add a remote repository pointing to your GitHub URL (named `origin` by default):
```bash
git remote add origin https://github.com/manthan-hex/uniflow
```

### Update or Set Remote URL
If you need to change the repository URL or embed authentication credentials:
```bash
git remote set-url origin https://github.com/manthan-hex/uniflow
```

---

## 2. Basic Workflow (Add, Commit, Push)

### Stage Changes
Prepare files to be committed:
```bash
# Stage all files in the current folder (including untracked ones)
git add .

# Stage a specific file
git add filename.md
```

### Commit Changes
Save staged changes to history:
```bash
git commit -m "Your commit message"
```

### Amend Last Commit
If you want to edit the message or add more files to the very last commit:
```bash
git commit --amend -m "New updated commit message"
```

### Push Changes to GitHub
Upload your local commits to GitHub:
```bash
# Push for the first time and set tracking branch
git push -u origin master

# Push with force (safe check) when you amended or rewrote commits
git push --force-with-lease
```

---

## 3. Branching

### View Current Branch
```bash
git branch
```

### Create and Switch to a New Branch
```bash
# Create and switch using checkout
git checkout -b <branch_name>

# Create and switch using switch (newer syntax)
git switch -c <branch_name>
```
*Note: Do not use angle brackets `< >` around your branch name in the terminal.*

### Switch to an Existing Branch
```bash
git checkout <branch_name>
# Or: git switch <branch_name>
```

### Pull Changes
Fetch and merge changes from GitHub to local:
```bash
git pull origin <branch_name>
```

### Merge a Branch
Merge changes from a feature branch into your active branch (e.g., master):
```bash
git merge <branch_name>
```

---

## 4. Troubleshooting & Windows Credentials

### Delete Stored Windows Git Credentials
If Git is trying to authenticate with a wrong GitHub account cached on Windows, run this command to remove it from Windows Credential Manager:
```cmd
cmdkey /delete:git:https://github.com
```

### List Stored Credentials
```cmd
cmdkey /list
```
