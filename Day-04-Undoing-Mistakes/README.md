# Day 04 - Undoing Mistakes

Today I learned how to undo mistakes in Git.

## Commands Learned

### 1. `git restore <file>`

Used to remove the changes made in a file before staging.

```bash
git restore file.txt
```

It brings the file back to the last committed version.

### 2. `git restore --staged <file>`

Used to remove a file from the staging area.

```bash
git restore --staged file.txt
```

The changes are not deleted. The file is only removed from staging.

### 3. `git reset`

Used to move files/commits back from the staging area or undo commits depending on how it is used.

Example:

```bash
git reset HEAD~1
```

This moves the last commit back to the staging area/working directory.

### 4. `git revert`

Used to undo a commit by creating a **new commit**.

```bash
git revert <commit-id>
```

This is safer when the commit has already been pushed to GitHub.

## Important Difference

* `git restore` → undo file changes
* `git restore --staged` → remove file from staging
* `git reset` → undo/move commits or staging changes
* `git revert` → safely undo a commit by creating a new commit

### What I Practiced

* Made some changes in a file
* Undid changes using `git restore`
* Removed a file from staging
* Practiced undoing a commit
* Learned why `git revert` is safer for already-pushed commits
