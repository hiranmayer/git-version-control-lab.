# Git Version Control Lab

Hands-on Git practical based on the commands in the handwritten lab notes.
Default branch: `main`.

## Before you start: Git configuration

Run once on your Mac. Replace the email with the email associated with your GitHub commits.

```bash
git --version
git config --global user.name "Hiranmaye"
git config --global user.email "YOUR_GITHUB_EMAIL"
git config --global init.defaultBranch main
git config --global --list
```

## 1. Create a local repository and make the first commit

```bash
mkdir git-lab1
cd git-lab1
git init
echo "# Git Lab" > README.md
printf "print('Hello Git')\\n" > app.py
git status
git add README.md app.py
git commit -m "Initial commit"
git log --oneline
```

## 2. Push your repository to GitHub

This lab repository is already created on GitHub. For the initial local push exercise, use a fresh practice folder/repository, or clone this prepared repo for the later exercises.

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git remote -v
git push -u origin main
```

For this prepared repo, the clone URL is:

```bash
git clone https://github.com/hiranmayer/git-version-control-lab..git
```

## 3. Clone

```bash
cd ~
git clone https://github.com/hiranmayer/git-version-control-lab..git
ls
cd git-version-control-lab.
git log --oneline
```

## 4. Make a teammate commit and push

The handwritten notes use repository-local teammate identity settings. This avoids changing your global Git identity.

```bash
git config user.name "Student Two"
git config user.email "student2@college.edu"
echo "Contributor: Student Two" >> README.md
git add README.md
git commit -m "Add contributor line"
git push
```

To restore your own identity in this clone afterwards:

```bash
git config user.name "Hiranmaye"
git config user.email "YOUR_GITHUB_EMAIL"
```

## 5. Fetch and pull

Run this in the other clone (the one that should receive the teammate's update):

```bash
git fetch origin
git status
git log --oneline main..origin/main
git pull origin main
cat README.md
```

## 6. Branch, checkout and merge

```bash
git checkout -b feature-login
printf "def login():\\n    return 'OK'\\n" > login.py
git add login.py
git commit -m "Add login feature"
git branch
git checkout main
ls
git merge feature-login
ls
git push origin main
```

## 7. Undo a commit using reset

```bash
echo "Temp unit" >> app.py
git add app.py
git commit -m "Wrong commit"
git log --oneline
git reset --soft HEAD~1
git status --short
git reset --hard HEAD
git status --short
git log --oneline
```

- `git reset --soft HEAD~1` moves HEAD back and leaves the changes staged.
- `git reset --hard HEAD` discards staged and working-tree changes. Use with care.

## 8. Delete local branch, remote branch and file

Publish the feature branch first, then delete it locally and remotely:

```bash
git push origin feature-login
git branch -d feature-login
git push origin --delete feature-login
```

Delete the merged file from main:

```bash
git rm login.py
git commit -m "Delete login.py"
git push origin main
git branch -a
```

If you have already deleted the feature branch, skip its push/delete commands.

## Quick revision table

| Task | Command |
|---|---|
| Version | `git --version` |
| Initialize | `git init` |
| Status | `git status` |
| Stage files | `git add <file>` |
| Commit | `git commit -m "message"` |
| History | `git log --oneline` |
| Add remote | `git remote add origin <URL>` |
| View remotes | `git remote -v` |
| Push | `git push -u origin main` |
| Clone | `git clone <URL>` |
| Fetch | `git fetch origin` |
| Pull | `git pull origin main` |
| Create and switch branch | `git checkout -b <branch>` |
| List branches | `git branch` |
| Switch branch | `git checkout main` |
| Merge | `git merge <branch>` |
| Soft reset | `git reset --soft HEAD~1` |
| Hard reset | `git reset --hard HEAD` |
| Delete local branch | `git branch -d <branch>` |
| Delete remote branch | `git push origin --delete <branch>` |
| Delete file | `git rm <file>` |

## Exam reminders

- Run Git commands from inside the repository directory.
- `git fetch` downloads remote changes but does not integrate them into your current branch.
- `git pull` fetches and integrates remote changes.
- Switch to another branch before deleting the branch you worked on.
- Use `git reset --hard` only when you are sure you want to discard local changes.
- The teammate identity is local to the cloned repository; it does not overwrite your global identity.
