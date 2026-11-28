---
date: '2026-08-01'
tags:
- git
- github
- devops
- version-control
- beginners
title: Getting Started with Git & GitHub
---

Managing project history manually gets messy fast. That is where **Git** and **GitHub** come in—the industry standards for tracking code history and collaborating with other developers.

---

## 1\. Git vs. GitHub: What's the Difference?

Many beginners mix up Git and GitHub, but they are 2 separate things:

- **Git:** A local command-line tool installed on your computer. You do not need the internet to use Git for local version control.
- **GitHub:** A platform that hosts your Git repositories online so you can store backups and share code with teams. It is now powered by Microsoft.

### What is Version Control?

Version Control is a system that helps us track changes made to files over time.

For example, suppose we are working on a Python project. We make some changes today, add new features tomorrow, and fix bugs the next day.

Instead of manually saving different copies of the project, Git tracks all these changes for us.

With version control, we can:

- Track changes made to files.
- Go back to previous versions.
- Understand who made changes and when.
- Work with multiple developers on the same project.
- Maintain the complete history of a project.

---

## 2\. The 3 Main Parts of Git

To master Git, picture three zones in the local Git workflow:

1. **Working Directory:** Where we actively edit our Python code files.
2. **Staging Area:** A temporary zone where we select or check files that we are trying to include in the next commit.
3. **Local Repository:** Where Git stores the committed changes and project history.

There is also one more important part:

4. **Remote Repository:** A repository hosted on another machine or platform, such as GitHub, where we can share our code and collaborate with other developers.

### Understanding the Git Workflow

The basic workflow looks like this:

Working Directory → Staging Area → Local Repository → Remote Repository

- `git add` moves changes to the staging area.
- `git commit` saves staged changes in the local repository.
- `git push` sends local commits to the remote repository.

---

## 3\. Important Git Terminologies

Before learning the commands, let's understand some important terms.

### Repository (Repo)

A repository is basically a project directory that Git tracks.

It contains our project files along with the history of changes made to those files.

We have two types of repositories:

- **Local Repository:** The repository available on our local machine.
- **Remote Repository:** The repository hosted on another machine or platform, such as GitHub.

### What is a Remote?

A remote is simply a reference or connection to another Git repository.

For example, suppose we have a project on our local machine and we want to upload it to GitHub.

We create a GitHub repository and connect our local repository to it using a remote.

This allows us to push our code to GitHub and pull changes from GitHub.

We can check the configured remotes using:

bash

```bash
git remote
```

To get more details:

bash

```bash
git remote -v
```

Example output:

text

```text
origin  https://github.com/username/repository.git (fetch)
origin  https://github.com/username/repository.git (push)
```

### What is Origin?

`origin` is simply the default name commonly given to the remote repository.

For example:

bash

```bash
git remote add origin https://github.com/username/repository.git
```

Here:

- `git remote add` is used to add a remote.
- `origin` is the name of our remote.
- The URL is the location of our remote repository.

Remember, `origin` is not a special keyword. We can give any name to a remote, but `origin` is the commonly followed convention.

### What is a Commit?

A commit is basically a snapshot of the changes we have selected and saved in our local repository.

Every commit contains:

- A unique commit ID (hash).
- The changes included in that commit.
- The author information.
- The date and time.
- A commit message describing the changes.

Example:

bash

```bash
git commit -m "Add login functionality"
```

### What is a Branch?

A branch is basically an independent line of development.

Suppose we are working on a project and want to add a new feature without disturbing the existing code.

We can create a separate branch and work there.

For example:

bash

```bash
git branch
```

To create a new branch:

bash

```bash
git branch feature-login
```

To switch to that branch:

bash

```bash
git switch feature-login
```

We can also create and switch to a new branch in one command:

bash

```bash
git switch -c feature-login
```

The default branch is commonly named `main`.

### What is HEAD?

`HEAD` is a reference that tells us where we are currently working in the Git history.

Usually, it points to the latest commit of the currently checked-out branch.

To check the current branch:

bash

```bash
git branch
```

---

## 4\. Essential Git Commands Workflow To Push Existing Folder/Directory Work To a New Repo

### Step 1: Initialize a Repository

Turn any project folder into a Git-tracked folder:

bash

```bash
git init
```

This command creates a hidden `.git` directory inside our project folder.

The `.git` directory stores all the information required by Git, including commit history, configuration, branches, and other repository data.

### Step 2: Track Changes (Staging)

Select a single file or select all modified files at once to be included in the next commit:

bash

```bash
git add your_file_name

# OR stage everything:
git add .
```

### Step 3: Check the Status

Before committing, we can check which files have been modified, added, or staged.

bash

```bash
git status
```

### Step 4: Save Your Changes or Add a Message (Committing)

Take a snapshot of your selected files with a clear message that explains why you made those changes.

bash

```bash
git commit -m "Add initial user login function"
```

The commit is saved in our local repository. It is not automatically uploaded to GitHub.

---

## 5\. Connecting Local Git to GitHub

Once we've made local commits, we can connect our local repository to GitHub and push our work.

### Step 1: Create a Repository on GitHub

Go to GitHub and create a new repository.

Copy its HTTPS URL.

Example:

text

```text
https://github.com/your-username/your-repo-name.git
```

### Step 2: Link to Remote Repository

Link your local project folder to the GitHub repository:

bash

```bash
git remote add origin https://github.com/your-username/your-repo-name.git
```

### Step 3: Check the Remote

bash

```bash
git remote -v
```

### Step 4: Push Code Up to GitHub

Send your saved commits to the `main` branch online:

bash

```bash
git push -u origin main
```

Here:

- `git push` uploads local commits to the remote repository.
- `origin` is the remote name.
- `main` is the branch name.
- `-u` sets the upstream relationship so that future pushes can generally use just `git push`.

**Note:** The `-u` option is generally required the first time we push a new local branch to its remote tracking branch.

---

## 6\. Understanding Git Push, Pull and Fetch

These three commands are very important when working with GitHub.

### Git Push

`git push` is used to send our local commits to the remote repository.

bash

```bash
git push origin main
```

Example:

We made some changes on our local machine, committed them, and now want to upload those changes to GitHub.

We use `git push`.

### Git Pull

`git pull` is used to get the latest changes from the remote repository and integrate them into our current local branch.

bash

```bash
git pull origin main
```

It basically performs two operations:

1. Fetches the latest changes from the remote.
2. Integrates those changes into the current branch (usually through merging).

## 6\. Downloading Existing Git Repo To Your System And Work With It

### Step 1: Clone the Repository (`git clone`)

To copy an entire repository from GitHub down to your local computer, copy its HTTPS URL from GitHub and run:

bash

```bash
git clone https://github.com/username/repository-name.git
```

This creates a new folder on your computer named after the repository, complete with all project files and its full commit history.

**Pro Tip:** Navigate inside the newly created folder right after cloning\!

bash

```bash
cd repository-name
```

**Important:** When we clone a repository, Git automatically configures the original repository as a remote named `origin`.

We can verify it using:

bash

```bash
git remote -v
```

### Step 2: Check the Project Status (`git status`)

Before making changes, it's good practice to inspect the current state of your working directory:

bash

```bash
git status
```

This tells you which branch you are currently on and shows whether your working space is clean or contains uncommitted changes.

### Step 3: Make Changes, Stage, and Commit

Edit your code files as usual. Once you're done and have tested your updates, add and commit changes:

bash

```bash
# 1. Stage the specific file you modified
git add xyz.py

# 2. Commit the changes with a clear message
git commit -m "Fix calculation bug in xyz.py"
```

### Step 4: Fetch Latest Updates Before Pushing (`git pull` & `git push`)

If other people (or you on another machine) updated the remote repository while you were working, you should pull the latest changes first to keep everything on the same page:

bash

```bash
# Get the latest changes from GitHub
git pull origin main
```

Finally, upload your new local commits to GitHub:

bash

```bash
# Push your commits to the remote main branch
git push origin main
```

---

## 7\. Git Configuration

Git needs some basic information about the person making commits.

We generally configure our username and email before starting to work with Git.

### Set Username

bash

```bash
git config --global user.name "Your Name"
```

### Set Email

bash

```bash
git config --global user.email "your-email@example.com"
```

### Check Configuration

bash

```bash
git config --list
```

Here:

- `--global` means the configuration applies to all repositories for the current operating system user.
- Without `--global`, we can configure details for only the current repository.

**Important:** The Git username and email identify the author of commits. They are not the same as GitHub login credentials.

---

## 9\. Git Authentication

When we push or pull code from GitHub, we need authentication.

There are two commonly used ways:

### HTTPS

We can connect using an HTTPS repository URL:

bash

```bash
git remote add origin https://github.com/username/repository.git
```

GitHub supports authentication using personal access tokens or credential managers instead of account passwords for Git operations over HTTPS.

### SSH

We can also connect using SSH:

bash

```bash
git remote add origin git@github.com:username/repository.git
```

For SSH authentication, we generate SSH keys and add the public key to our GitHub account.

This allows Git to authenticate using our SSH key pair.

---

## 10\. Core Commands Cheat Sheet

| Command | Action |
| --- | --- |
| `git init` | Initialize a new Git repository |
| `git status` | View the current repository status |
| `git add filename` | Stage a specific file |
| `git add .` | Stage changes in the current directory |
| `git commit -m "message"` | Save staged changes |
| `git log` | Review commit history |
| `git clone <url>` | Download an existing repository |
| `git remote -v` | View configured remote repositories |
| `git remote add origin <url>` | Add a remote repository |
| `git push` | Upload local commits |
| `git pull` | Fetch and integrate remote changes |
| `git branch` | List local branches |
| `git switch <branch>` | Switch branches |
| `git switch -c <branch>` | Create and switch to a new branch |
| `git config --list` | View Git configuration |

---
