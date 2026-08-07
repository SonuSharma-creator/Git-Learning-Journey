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
