# Day-09 – Intermediate Git

Today I learned how local branches connect with GitHub using remote tracking and upstream branches. I also practiced `git fetch`, `git pull`, and `git push -u`.

## Topics Covered

* Remote Repository
* Remote Tracking Branch
* Upstream Branch
* `git fetch`
* `git pull`
* `git push -u`

## Quick Notes

* `git remote -v` → Shows the connected GitHub repository.
* `git branch -a` → Shows local and remote branches.
* `git branch -vv` → Shows upstream tracking information.
* `git fetch` → Downloads changes without merging.
* `git pull` → Downloads and merges changes.
* `git switch -c day-09-practice` → Creates and switches to a new branch.
* `git push -u origin day-09-practice` → Creates the branch on GitHub and sets the upstream.

## Key Learnings

* `origin` is the default remote name.
* `origin/main` is a remote tracking branch.
* Upstream connects a local branch to a remote branch.
* After setting upstream once, `git push` and `git pull` work without writing the branch name again.

## Commands Practiced

git status
git remote -v
git branch -a
git branch -vv
git fetch
git pull
git switch -c day-09-practice
git add .
git commit -m "Add upstream practice file"
git push
git push -u origin day-09-practice
git switch main
git push origin --delete day-09-practice
git branch -d day-09-practice