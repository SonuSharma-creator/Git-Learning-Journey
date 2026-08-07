# Day 03 – Git Commits

## 1. What is Git Commit?

A **commit** is a snapshot of the changes in a project.

> **Commit = Save a version of the project**

Example:

```bash
git commit -m "Add login page"
```

---

## 2. Why do we use Commit?

* Save project progress
* Maintain change history
* Track what changes were made
* Restore an earlier version if needed

---

## 3. `git add` vs `git commit`

### `git add`

Moves changes to the **Staging Area**.

```bash
git add .
```

### `git commit`

Saves staged changes to the **Git Repository**.

```bash
git commit -m "Add login page"
```

### Flow

```text
Working Directory
       ↓
   git add
       ↓
Staging Area
       ↓
  git commit
       ↓
Repository
```

> `git add` = Prepare changes
> `git commit` = Save changes

---

## 4. `git commit -m "message"`

`-m` is used to write a commit message.

```bash
git commit -m "Add Day 03 notes"
```

The message describes what was changed.

---

## 5. Good Commit Message

A good commit message should be:

* Short
* Clear
* Meaningful

### Good Examples

```text
Add login page
Update README
Fix login validation
Add Day 03 notes
Remove unused code
```

### Bad Examples

```text
update
changes
done
test
abc
```

---

## 6. `git log`

Used to view **commit history**.

```bash
git log
```

Shows:

* Commit ID
* Author
* Date
* Commit message

### Short History

```bash
git log --oneline
```

Example:

```text
8f32a1 Add Day 03 notes
4ab721 Add Day 02 notes
91cd34 Add README
```

---

## Git Commit Workflow

```text
Change File
    ↓
git add
    ↓
Staging Area
    ↓
git commit
    ↓
Repository
    ↓
git log
```
## 7. `git log --oneline`

Shows commit history in a **short format**.

```bash
git log --oneline
```

Example:

```text
8f32a1 Add Day 03 notes
4ab721 Add Day 02 notes
91cd34 Add README
```

> `git log` = Detailed history
> `git log --oneline` = Short history

---

## 8. `git show`

Used to see the **details of a specific commit**.

```bash
git show <commit-id>
```

Example:

```bash
git show 8f32a1
```

It shows the changes made in that commit.

---

## 9. Git Working Flow

Git has three main areas:

```text
Working Directory
       ↓
   git add
       ↓
Staging Area
       ↓
  git commit
       ↓
Repository
```

* **Working Directory** → Where we make changes.
* **Staging Area** → Changes prepared for commit.
* **Repository** → Committed changes are stored.

### Commands

```bash
git add .
git commit -m "Add Day 03 notes"
```

> `git add` → Working Directory → Staging Area
> `git commit` → Staging Area → Repository

## 10. Save Multiple Changes in Separate Commits

Multiple changes can be saved in **separate commits**.

Example:

```bash
git add login.html
git commit -m "Add login page"

git add dashboard.html
git commit -m "Add dashboard"
```

Each commit represents a **specific change**.

> One commit = One logical change

---

## 11. Modify a File After Commit

After making a commit, if we modify a file, Git will show it as a **modified file**.

Check the status using:

```bash
git status
```

Example:

```text
modified: README.md
```

Then stage and commit the new changes:

```bash
git add README.md
git commit -m "Update README"
```

### Flow

```text
Commit
   ↓
Modify File
   ↓
git status
   ↓
git add
   ↓
git commit
```
