# Git & Terminal Error Helpbook

This guide lists the errors we encountered during this session, why they happened, and how to fix them.

---

## 1. Not a Git Repository Error
### Error Message:
```
fatal: not a git repository (or any of the parent directories): .git
```
### Why it happened:
You tried to run a Git command (like `git remote add`) in a directory that has not been initialized as a Git repository yet.
### How to fix:
Initialize the repository first before running other Git commands:
```bash
git init
```

---

## 2. PowerShell Statement Separator (`&&`) Error
### Error Message:
```
The token '&&' is not a valid statement separator in this version.
```
### Why it happened:
In Windows PowerShell (older versions), the `&&` operator is not supported for chaining commands sequentially. 
### How to fix:
Use a semicolon `;` to separate multiple commands instead of `&&`:
```powershell
git init; git remote add origin <url>
```

---

## 3. Src Refspec Does Not Match Any Branch
### Error Message:
```
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/...'
```
### Why it happened:
You tried to push to a branch named `main` (`git push -u origin main`), but your active local branch is named `master`.
### How to fix:
Either push your `master` branch:
```bash
git push -u origin master
```
Or rename your local branch to `main` before pushing:
```bash
git branch -m master main
git push -u origin main
```

---

## 4. Permission Denied to a Different Account (403)
### Error Message:
```
remote: Permission to manthan-hex/uniflow.git denied to kshitijsingh1-tech.
fatal: unable to access 'https://github.com/manthan-hex/uniflow/': The requested URL returned error: 403
```
### Why it happened:
Windows Credential Manager had cached credentials for a different GitHub account (`kshitijsingh1-tech`), so Git tried to authenticate with that account instead of your current one (`manthan-hex`).
### How to fix:
Clear the cached credentials for GitHub. You can run this in your terminal:
```cmd
cmdkey /delete:git:https://github.com
```

---

## 5. Token Permission Denied (403)
### Error Message:
```
remote: Permission to manthan-hex/uniflow.git denied to manthan-hex.
fatal: unable to access 'https://github.com/manthan-hex/uniflow/': The requested URL returned error: 403
```
### Why it happened:
You authenticated using a Personal Access Token (PAT) that had **no permissions/scopes** selected. Tokens without the `repo` scope checked are read-only and cannot write (push) changes.
### How to fix:
Generate a new Personal Access Token (classic) on GitHub and check the **`repo`** scope box (full control of repositories).

---

## 6. PowerShell Redirection Operator (`< >`) Error
### Error Message:
```
The '<' operator is reserved for future use.
    + CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : RedirectionNotSupported
```
### Why it happened:
You included the angle brackets `< >` around your branch name in the command (`git checkout -b <AayushKshitij>`). PowerShell interprets `<` and `>` as file redirection operators.
### How to fix:
Remove the angle brackets entirely and type just the branch name:
```bash
git checkout -b AayushKshitij
```
