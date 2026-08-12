# Day-08 – Team Collaboration

## What is Team Collaboration?

Team collaboration means working together with other developers on the same project using Git and GitHub.

It helps multiple developers work on different features without disturbing each other's work.

---

## 1. Clone a Repository

Used to copy a GitHub repository to your local computer.

```bash
git clone <repository-url>
```

---

## 2. Create a Branch

Each developer can create a separate branch for their work.

```bash
git switch -c feature-login
```

---

## 3. Make Changes

Add or modify files according to the assigned task.

Check the changes using:

```bash
git status
```

---

## 4. Commit Changes

Save the changes in the local Git repository.

```bash
git add .
git commit -m "Add login feature"
```

---

## 5. Push Branch to GitHub

Upload the branch to GitHub.

```bash
git push -u origin feature-login
```

---

## 6. Pull Changes

Download the latest changes from GitHub and merge them into the current branch.

```bash
git pull
```

---

## 7. Pull Request (PR)

A Pull Request is used to propose changes from one branch to another.

Example:

```text
feature-login → main
```

Other team members can review the code before it is merged.

---

## 8. Code Review

Team members check the code for:

* Bugs
* Code quality
* Logic errors
* Naming
* Best practices

After review, the Pull Request can be approved and merged.

---

## 9. Merge

After approval, changes from the feature branch are merged into the target branch.

```text
feature-login
      ↓
     main
```

---

## Basic Team Workflow

```text
Clone Repository
       ↓
Create Branch
       ↓
Write Code
       ↓
git add
       ↓
git commit
       ↓
git push
       ↓
Create Pull Request
       ↓
Code Review
       ↓
Merge
```

## Important Commands

| Command      | Purpose                |
| ------------ | ---------------------- |
| `git clone`  | Copy remote repository |
| `git branch` | Manage branches        |
| `git switch` | Switch branches        |
| `git add`    | Stage changes          |
| `git commit` | Save changes locally   |
| `git push`   | Upload changes         |
| `git pull`   | Get latest changes     |
| `git merge`  | Combine branches       |

### Key Point

In team projects, developers usually **do not work directly on `main`**. They create a separate branch, push their work, create a Pull Request, get it reviewed, and then merge it into `main`.

==================== Completed Todays Learning WorkFlow =====================

              main
              ↓
              Create feature branch
              ↓
              feature-login
              ↓
              Make changes
              ↓
              git add
              ↓
              git commit
              ↓
              git push
              ↓
              Create Pull Request
              ↓
              Code Review
              ↓
              Approve
              ↓
              Merge into main
              ↓
              git switch main
              ↓
              git pull
              ↓
              Delete feature branch