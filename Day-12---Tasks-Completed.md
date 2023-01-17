![image](https://user-images.githubusercontent.com/110786889/212942400-a4e274f4-05a1-4ad3-ab62-f30237e64be6.png)

# Git Commands Cheat-Sheet 

## Basic Git commands (used in task 10)
* git init: Initialize a new local Git repository
* git clone <repository>: Clone a remote repository to your local machine
* git add <file>: Add a file to the staging area
* git commit -m "<message>": Commit the changes in the staging area with a message
* git status: Check the status of your local repository
* git log: View the commit history
* git diff: View the differences between the working directory and the last commit
* git branch: View the branches in the repository
* git branch <branch>: Create a new branch
* git checkout <branch>: Switch to a different branch
* git merge <branch>: Merge a branch into the current branch
* git pull: Fetch and merge changes from a remote repository
* git push: Push local changes to a remote repository

Advanced Git Commands (used in task 11)
* git stash: Temporarily save changes that haven't been committed
* git stash apply: Apply the most recent stash
* git stash drop: Discard the most recent stash
* git stash list: List all stashes
* git stash pop: Apply and remove the most recent stash
* git rebase <branch>: Rebase the current branch onto another branch
Allows you to reapply commits on top of another base tip. This can be useful for maintaining a linear history, or for resolving conflicts in a feature branch before merging it back into the main branch.
* git cherry-pick <commit>: Apply the changes from a specific commit to the current branch
* git reset <file>: Unstage a file
* git reset <commit>: Reset the current branch to a specific commit
* git revert <commit>: Create a new commit that undoes the changes made in a specific commit
* git bisect: Find the commit that introduced a bug using binary search
* git submodule: Add and manage submodules in a Git repository

