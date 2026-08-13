# Git Cheat Sheet

## Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Start a repo
```bash
git init                       # new local repo
git clone <url>                # copy existing remote repo
```

## Everyday loop
```bash
git status                     # what's changed
git add <file>                 # stage a file
git add .                      # stage everything
git commit -m "message"        # commit staged changes
git push                       # send to remote
git pull                       # get latest from remote
```

## Branches
```bash
git branch                     # list branches
git switch -c <name>           # create + switch
git switch <name>               # switch
git merge <name>                # merge branch into current
git branch -d <name>            # delete local branch
```

## Inspect
```bash
git log                        # commit history
git log --oneline --graph      # compact visual history
git diff                       # unstaged changes
git diff --staged              # staged changes
git show <commit>               # details of one commit
```

## Undo things
```bash
git restore <file>              # discard unstaged changes to a file
git restore --staged <file>     # unstage a file (keep changes)
git commit --amend              # edit the last commit message/content
git revert <commit>              # create a new commit that undoes one
git reset --hard <commit>        # DANGER: rewind branch, discard changes
```

## Remotes
```bash
git remote -v                    # list remotes
git remote add origin <url>       # add a remote
git push -u origin main           # push + set upstream
```

## Stash (save work without committing)
```bash
git stash                        # shelve current changes
git stash list                   # see stashes
git stash pop                    # reapply latest stash
```
