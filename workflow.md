# Git Fetch vs Git Pull

- **git fetch**: Downloads new commits and branches from the remote but does NOT change your working files or current branch. Safe way to see what changed.
- **git pull**: Does a fetch and then merges (or rebases) the changes into your current branch. It updates your working files.

In short: git pull = git fetch + git merge.
