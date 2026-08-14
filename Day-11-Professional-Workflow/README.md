# Day 11 – Professional Git Workflow

> Learn how developers collaborate in real companies using feature branches, Pull Requests, code reviews, and a protected `main` branch.

---

## What is a Professional Git Workflow?

In professional teams, developers usually **do not push directly to the `main` branch**. Instead, each task is done in a separate branch, reviewed through a Pull Request, and merged only after approval.

### Typical Workflow

1. Create a feature branch.
2. Make changes.
3. Commit the changes.
4. Push the branch to GitHub.
5. Create a Pull Request.
6. Get the code reviewed.
7. Merge into `main`.
8. Delete the feature branch.

---

## Workflow Diagram

`main` → `feature-branch` → **Pull Request** → **Code Review** → **Merge** → `main`

---

## Step 1: Create a Feature Branch

```bash
git switch -c feature-login
```

A feature branch keeps your work separate from the main codebase.

---

## Step 2: Make Changes

Example tasks:

* Add a login page
* Fix a bug
* Update CSS

Check the modified files:

```bash
git status
```

---

## Step 3: Commit Your Changes

```bash
git add .
git commit -m "Add login page"
```

Use clear and meaningful commit messages.

---

## Step 4: Push the Branch

```bash
git push -u origin feature-login
```

The `-u` flag sets the upstream branch, so future pushes only require `git push`.

---

## Step 5: Create a Pull Request

On GitHub:

* Compare `feature-login` with `main`.
* Write a title and description.
* Click **Create Pull Request**.

A Pull Request allows teammates to review your code before it becomes part of the main branch.

---

## Step 6: Code Review

During review, teammates may:

* Suggest improvements
* Request changes
* Approve the code

This helps maintain code quality and catch issues early.

---

## Step 7: Merge the Pull Request

Once approved:

1. Click **Merge Pull Request**.
2. Confirm the merge.

Your changes are now part of the `main` branch.

---

## Step 8: Delete the Feature Branch

After merging, remove the branch to keep the repository clean.

### Delete Local Branch

```bash
git switch main
git pull origin main
git branch -d feature-login
```

### Delete Remote Branch

Delete it from GitHub using the **Delete Branch** button after merging.

---

# Best Practices

* Never work directly on `main`.
* Create a separate branch for each feature or bug fix.
* Write meaningful commit messages.
* Review code before merging.
* Delete merged branches.
* Pull the latest changes before starting new work.

---

# Common Branch Names

| Branch           | Purpose               |
| ---------------- | --------------------- |
| `main`           | Production-ready code |
| `develop`        | Integration branch    |
| `feature/login`  | New feature           |
| `bugfix/navbar`  | Bug fix               |
| `hotfix/payment` | Urgent production fix |
| `release/v1.0`   | Release preparation   |

---

# Useful Git Commands

| Command                            | Purpose             |
| ---------------------------------- | ------------------- |
| `git switch -c feature-login`      | Create a new branch |
| `git status`                       | Check changes       |
| `git add .`                        | Stage files         |
| `git commit -m "message"`          | Save changes        |
| `git push -u origin feature-login` | Push branch         |
| `git pull origin main`             | Update local main   |
| `git branch -d feature-login`      | Delete local branch |

---

# Real-World Example

Imagine three developers working on the same project:

* **Developer A:** `feature-login`
* **Developer B:** `feature-dashboard`
* **Developer C:** `bugfix-navbar`

Each developer works independently on a separate branch, creates a Pull Request, gets the code reviewed, and merges it into `main`. This reduces conflicts and keeps the main branch stable.

---

# Key Takeaways

* Create a branch for every task.
* Commit your work regularly.
* Push your branch to GitHub.
* Use Pull Requests for collaboration.
* Merge only after code review.
* Delete merged branches to keep the repository organized.
