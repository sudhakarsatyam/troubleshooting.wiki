# Git Commands Overview

## Basic Commands

### `git init`
- **Use**: Initializes a new Git repository in the current directory.

### `git clone [url]`
- **Use**: Creates a local copy of a remote repository.

## Daily Use Commands

### `git add [file]` or `git add .`
- **Use**: Stages specified files or all changes in the directory to be committed.

### `git commit -m "Commit message"`
- **Use**: Records the staged changes in the repository with a descriptive message.

## Branching and Merging

### `git branch [branch-name]`
- **Use**: Creates a new branch.

### `git checkout [branch-name]`
- **Use**: Switches to the specified branch.

### `git merge [branch-name]`
- **Use**: Merges the specified branch into the current branch.

## Pushing Changes

### `git push origin [branch-name]`
- **Use**: Updates the remote repository with commits made locally to a branch.

## Fetching and Pulling

### `git fetch`
- **Use**: Downloads updates from the remote repository.

### `git pull`
- **Use**: Fetches and merges updates from the remote repository into the local repository.

## Advanced Commands

### `git revert [commit-hash]`
- **Use**: Reverts the changes made in the specified commit.

### `git reset [commit-hash] --hard`
- **Use**: Resets the current branch's HEAD to the specified commit and discards all changes.

## Reflog - Recovery and History

### `git reflog`
- **Use**: Shows a log of where the HEAD has been, useful for recovery.

## Stashing

### `git stash save "Stash description"`
- **Use**: Temporarily stores all modified tracked files and staged changes.

### `git stash pop`
- **Use**: Applies the most recently stashed state and removes it from the stash list.

