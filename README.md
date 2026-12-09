# GitHub Training

## Project Overview

GitHub Training is a beginner-friendly space for practicing Git and GitHub. Use this repository to learn the basics, try out commands, and keep track of your progress as you build confidence working with version control.

## What I Am Learning

- How Git tracks changes to files
- How to save work with commits
- How to connect a local project to GitHub
- How to create and switch branches
- How to share changes and collaborate using GitHub

## Basic Git Commands

Run these commands in a terminal from your project folder:

| Command | What it does |
| --- | --- |
| `git init` | Starts a new Git repository in the current folder. |
| `git status` | Shows which files have changed and what is ready to commit. |
| `git add <file>` | Stages a file so it can be included in the next commit. Use `git add .` to stage all changes in the current folder. |
| `git commit -m "Your message"` | Saves staged changes with a descriptive message. |
| `git log` | Shows the repository's commit history. |
| `git branch` | Lists the branches in the repository. |
| `git switch <branch>` | Switches to an existing branch. |
| `git switch -c <branch>` | Creates a new branch and switches to it. |
| `git pull` | Downloads and integrates updates from the remote repository. |
| `git push` | Uploads your committed changes to the remote repository. |

A common workflow is:

```bash
git status
git add .
git commit -m "Describe my changes"
git push
```

Remember to commit regularly and use messages that explain what you changed.
