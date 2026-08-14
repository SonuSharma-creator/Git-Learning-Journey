# Day-10: Advanced Git

Today I learned advanced Git commands by practicing them step by step.

## Topics Covered

* Git Stash
* Git Rebase
* Git Cherry-pick
* Git Reset (`--soft`, `--mixed`, `--hard`)
* Git Revert

---

## 1. Git Stash

**Definition:** `git stash` temporarily saves uncommitted changes so we can switch branches without losing our work.

### Commands

```bash
git stash -u
```

* Saves tracked and untracked changes.

```bash
git stash list
```

* Shows all saved stashes.

```bash
git stash pop
```

* Restores the latest stash and removes it from the stash list.

```bash
git stash apply
```

* Restores the stash but keeps it in the stash list.

```bash
git stash drop
```

* Deletes a specific stash.

```bash
git stash clear
```

* Deletes all stashes.

### Difference

| Command           | Result                 |
| ----------------- | ---------------------- |
| `git stash pop`   | Restore + Remove stash |
| `git stash apply` | Restore + Keep stash   |

---

## 2. Git Rebase

**Definition:** `git rebase` moves our branch commits on top of another branch's latest commit, creating a clean and linear history.

### Command

```bash
git rebase main
```

### Useful Commands

```bash
git rebase --continue
```

* Continue after fixing conflicts.

```bash
git rebase --abort
```

* Cancel the rebase.

### Before Rebase

```text
main
A ─ B

feature
A ─ C ─ D
```

### After Rebase

```text
A ─ B ─ C ─ D
```

### Important

* Rebase changes commit IDs.
* Avoid rebasing shared/public branches.

---

## 3. Git Cherry-pick

**Definition:** `git cherry-pick` copies one specific commit from one branch to another without merging the entire branch.

### Command

```bash
git cherry-pick <commit-id>
```

### Example

```bash
git cherry-pick c23cf6e
```

### When to Use

* Urgent bug fix
* Copy only one commit

---

## 4. Git Reset

**Definition:** `git reset` moves the branch pointer backward. Different options affect the staging area and working directory differently.

### Soft Reset

```bash
git reset --soft HEAD~1
```

* Removes the last commit.
* Keeps changes staged.

### Mixed Reset

```bash
git reset --mixed HEAD~1
```

* Removes the last commit.
* Keeps changes unstaged.
* Default reset mode.

### Hard Reset

```bash
git reset --hard HEAD~1
```

* Removes the last commit.
* Deletes staged and working directory changes.

### Comparison

| Reset Type | Commit  | Staging | Working Directory |
| ---------- | ------- | ------- | ----------------- |
| Soft       | Removed | Kept    | Kept              |
| Mixed      | Removed | Removed | Kept              |
| Hard       | Removed | Removed | Removed           |

---

## 5. Git Revert

**Definition:** `git revert` does not delete an old commit. Instead, it creates a new commit that undoes the previous commit.

### Command

```bash
git revert HEAD
```

### Example

Before:

```text
A ─ B ─ C
```

After:

```text
A ─ B ─ C ─ D
```

`D` is the commit that reverses `C`.

### Reset vs Revert

| Git Reset              | Git Revert                      |
| ---------------------- | ------------------------------- |
| Removes commit history | Keeps history                   |
| Rewrites history       | Creates a new undo commit       |
| Best for local work    | Best for shared/public branches |

---

## Commands Practiced Today

```bash
git stash -u
git stash list
git stash pop
git stash apply
git stash drop
git rebase main
git rebase --continue
git rebase --abort
git cherry-pick <commit-id>
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert HEAD
```

## Key Takeaways

* `git stash` temporarily saves unfinished work.
* `git rebase` creates a cleaner commit history.
* `git cherry-pick` copies only the commit we need.
* `git reset` removes commits in different ways depending on the option.
* `git revert` safely undoes a commit by creating a new one.
