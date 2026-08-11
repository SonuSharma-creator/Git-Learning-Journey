# Day-07 – GitHub

## What is GitHub?

GitHub is a cloud-based platform used to store, manage, and share Git repositories online.

It helps developers collaborate on projects and keep their code safely hosted on the internet.

---

## Git vs GitHub

* **Git** → Version control system used locally.
* **GitHub** → Online platform used to host Git repositories.

---

## Important GitHub Commands

### 1. `git remote -v`

Shows the remote repository connected to the local repository.

```bash
git remote -v
```

---

### 2. `git remote add origin`

Connects the local repository with a GitHub repository.

```bash
git remote add origin <repository-url>
```

---

### 3. `git push`

Uploads local commits to GitHub.

```bash
git push origin main
```

---

### 4. `git push -u origin main`

Pushes the `main` branch and sets it as the upstream branch.

```bash
git push -u origin main
```

After this, we can simply use:

```bash
git push
```

---

### 5. `git clone`

Downloads a GitHub repository to the local computer.

```bash
git clone <repository-url>
```

---

### 6. `git pull`

Downloads the latest changes from GitHub and merges them into the current local branch.

```bash
git pull origin main
```

---

### 7. `git fetch`

Downloads changes from the remote repository but does not merge them automatically.

```bash
git fetch origin
```

---

## Basic GitHub Workflow

```text
Create Repository on GitHub
          ↓
Connect Local Repository
          ↓
git add
          ↓
git commit
          ↓
git push
          ↓
GitHub
```

## Key Difference

**Push:**
Local → GitHub

**Pull:**
GitHub → Local + Merge

**Fetch:**
GitHub → Local (without merge)

---

## What I Learned

* GitHub is used to host Git repositories online.
* A local Git repository can be connected to GitHub using a remote.
* `origin` is commonly used as the name of the remote repository.
* `git push` uploads commits to GitHub.
* `git clone` downloads an existing repository.
* `git pull` gets and merges remote changes.
* `git fetch` gets remote changes without merging them.
