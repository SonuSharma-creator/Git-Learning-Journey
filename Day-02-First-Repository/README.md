## Introduction

In the previous chapter, we learned what Git is and why it is used. Before Git can track files, we need to create a **Git Repository**.

A repository (or repo) is the place where Git stores and manages all the files of a project along with their complete version history. Once a folder is initialized as a Git repository, Git starts tracking the changes made to the project.

In this phase, we will learn how to create a Git repository, understand the purpose of the hidden `.git` folder, check the repository status using `git status`, and explore the basic repository structure.


## What is a Git Repository?

A **Git Repository** (or **Git Repo**) is a folder that Git uses to track and manage the files of a project.

It stores:
- The project files.
- The complete history of all changes (commits).
- Branches.
- Tags.
- Git configuration related to the repository.

When we run the `git init` command inside a folder, Git converts that normal folder into a Git repository by creating a hidden `.git` directory. From that point onward, Git can track changes made to the files in that project.

### Real-Life Example

Imagine you are writing a book.

- The **book** is your project.
- The **folder** where you keep the book is your repository.
- Every time you save a new version of the book, Git remembers it as a **commit**.
- If you make a mistake, Git allows you to return to any previous version.

This is why Git repositories are very useful—they keep your project's complete history safe.

> **Note:** A Git repository can exist on your own computer (Local Repository) or on an online platform such as GitHub (Remote Repository).

## Local Repository vs Remote Repository

Git repositories can be of two types:

### 1️. Local Repository

A **Local Repository** is stored on your own computer. It allows you to track changes, create commits, and manage your project without an internet connection.

**Features:**
- Stored on your computer.
- Does not require an internet connection.
- Used for day-to-day development.
- Created using the `git init` command.

---

### 2️. Remote Repository

A **Remote Repository** is stored on a remote server or cloud platform, such as **GitHub**. It is mainly used to back up your project and collaborate with other developers.

**Features:**
- Stored on an online server.
- Requires an internet connection to push or pull changes.
- Makes collaboration easy.
- Acts as a backup of your local repository.

---

### Local Repository vs Remote Repository

|         Local Repository          |         Remote Repository          |
|-----------------------------------|------------------------------------|
| Stored on your computer           | Stored on an online server         |
| Works without internet            | Internet is required for push/pull |
| Used for writing and testing code | Used for backup and collaboration  |
| Created using `git init`          | Created on platforms like GitHub   |

> **Note:** A project usually has one Local Repository connected to one Remote Repository. Developers work locally and then push their changes to the remote repository.


## Creating a New Repository

To start using Git, we first create a project folder, move into it, and then initialize it as a Git repository.

```bash
mkdir MyProject
cd MyProject
git init
```

After running these commands, Git creates a hidden `.git` folder, and the project becomes a Git repository.

---

## Command 1 - `mkdir`

`mkdir` (**Make Directory**) is used to create a new folder.

**Syntax**
```bash
mkdir <folder-name>
```

**Example**
```bash
mkdir MyProject
```

> **Note:** `mkdir` is an operating system command, not a Git command.

---

## Command 2 - `cd`

`cd` (**Change Directory**) is used to move into a folder from the terminal.

**Syntax**
```bash
cd <folder-name>
```

**Example**
```bash
cd MyProject
```

> **Note:** Always move into the correct project folder before running Git commands.

---

## Command 3 - `git init`

`git init` initializes a new Git repository by creating a hidden `.git` folder.

**Syntax**
```bash
git init
```

**Example**
```bash
git init
```

**Output**
```text
Initialized empty Git repository in C:/Users/YourName/MyProject/.git/
```

> **Note:** After running `git init`, the folder becomes a Git repository and Git starts tracking your project.


## What is the `.git` Folder?

The `.git` folder is a hidden directory that is created when we run the `git init` command.

It contains all the information Git needs to manage the repository, such as:
- Commit history
- Branch information
- Configuration settings
- References
- Repository metadata

> **Important:** Never delete or modify the `.git` folder manually. Without it, the folder is no longer a Git repository.

---

## Command 4 - `git status`

The `git status` command shows the current state of your Git repository.

It tells you:
- Which branch you are on.
- Which files are tracked or untracked.
- Which files have been modified.
- Which changes are staged and ready to commit.

### Syntax

```bash
git status
```

### Sample Output

```text
On branch main

Changes not staged for commit:
  modified: README.md

no changes added to commit
```

> **Note:** `git status` does not make any changes to your repository. It only displays the current status.

---

## Repository Structure

After running `git init`, your project structure looks like this:

```text
MyProject/
│
├── .git/
└── README.md
```

The `.git` folder stores all Git-related data, while your project files remain outside it.

---

## Commands Summary

| Command           |                  Description                   |
|-------------------|------------------------------------------------|
| `mkdir MyProject` | Creates a new project folder.                  |
| `cd MyProject`    | Moves into the project folder.                 |
| `git init`        | Initializes a new Git repository.              |
| `git status`      | Displays the current status of the repository. |