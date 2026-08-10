# Day-06 – Merging

## What is Git Merge?

`git merge` is used to combine the changes from one branch into another branch.

### Commands Practiced

```bash
git branch
git switch <branch-name>
git switch -c <branch-name>
git merge <branch-name>
git log --oneline
```

## Basic Merge Workflow

```bash
git switch main
git merge feature
```

This merges the changes from the `feature` branch into the `main` branch.

## Fast-Forward Merge

A fast-forward merge happens when the target branch has no new commits after the feature branch was created.

```bash
git switch main
git merge feature
```

Git simply moves the `main` branch pointer forward.

## Three-Way Merge

A three-way merge happens when both branches have their own new commits.

Git creates a new **merge commit** to combine the changes.

```bash
git switch main
git merge feature
```

## Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes from two branches, usually because the same part of a file was modified differently.

Basic steps:

```bash
git status
```

Fix the conflicting file manually, then:

```bash
git add .
git commit -m "Resolve merge conflict"
```

## Important Point

* `git branch` → Create and manage branches
* `git switch` → Move between branches
* `git merge` → Combine branches
* Merge conflicts need to be resolved manually
* Always merge the feature branch into the branch where you want the changes

## Day-06 Summary

Today I learned how to merge branches in Git, understand fast-forward and three-way merges, and resolve merge conflicts.
