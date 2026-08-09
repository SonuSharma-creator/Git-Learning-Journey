# Day-05: Git Branching 
        Today I learned about what is branch, why do we need it, its purpose

## Git Branch Commands

### 1. `git branch`

Lists all local branches.

```bash
git branch
```

`*` shows the current branch.

---

### 2. `git branch <branch-name>`

Creates a new branch without switching to it.

```bash
git branch login-feature
```

---

### 3. `git switch <branch-name>`

Switches to an existing branch.

```bash
git switch login-feature
```

---

### 4. `git switch -c <branch-name>`

Creates a new branch and switches to it.

```bash
git switch -c develop
```

---

### 5. `git checkout <branch-name>`

Switches to an existing branch.

```bash
git checkout feature
```

> `git switch` is the modern command for switching branches.

---

### 6. `git checkout -b <branch-name>`

Creates a new branch and switches to it.

```bash
git checkout -b testing
```

---

### 7. `git branch -m <new-name>`

Renames the current branch.

```bash
git branch -m test
```

---

### 8. `git branch -d <branch-name>`

Safely deletes a local branch.

```bash
git branch -d test
```

Git prevents deletion if the branch contains unmerged changes.

---

### 9. `git branch -D <branch-name>`

Force deletes a local branch.

```bash
git branch -D test
```

Use it when you want to delete a branch even if it has unmerged changes.

---

## Quick Revision

| Command                   | Purpose         |
| ------------------------- | --------------- |
| `git branch`              | List branches   |
| `git branch <name>`       | Create branch   |
| `git switch <name>`       | Switch branch   |
| `git switch -c <name>`    | Create + switch |
| `git checkout <name>`     | Switch branch   |
| `git checkout -b <name>`  | Create + switch |
| `git branch -m <name>`    | Rename branch   |
| `git branch -d <name>`    | Safe delete     |
| `git branch -D <name>`    | Force delete    |

## Key Difference

```text
git switch -c <name>     → Create + Switch
git checkout -b <name>   → Create + Switch

git branch -d <name>     → Safe Delete
git branch -D <name>     → Force Delete
```
