# My First Git Project

A small HTML, CSS and JavaScript website for practising Git and GitHub.

## Run the project

1. Extract the ZIP file.
2. Open the `simple-git-project` folder.
3. Double-click `index.html` to open it in your browser.

## Practise Git

Open PowerShell or a terminal inside this folder and run:

```bash
git init
git status
git add .
git commit -m "first commit"
```

To connect this project to a GitHub repository, first create an empty repository on GitHub. Then replace `YOUR-USERNAME` and `YOUR-REPOSITORY` below:

```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Try making a change

1. Edit the heading in `index.html`.
2. Save the file.
3. Run `git status`.
4. Run `git add .`
5. Run `git commit -m "update home page"`
6. Run `git push`

## Important Git commands

- `git status` — see which files changed.
- `git add .` — prepare changes for commit.
- `git commit -m "message"` — save a version in Git.
- `git log --oneline` — view commit history.
- `git push` — upload commits to GitHub.
- `git pull` — download the latest changes.
