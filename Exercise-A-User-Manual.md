# Setting Up a GitHub Repository and Making a First Commit

This guide explains how to create a local Git repository, make your first commit, create a GitHub repository, and upload your project to GitHub.

## Prerequisites

Before starting, make sure you have:

* A GitHub account with access to the internet.
* Git installed on your computer.
* A command-line application:

  * **Windows:** Git Bash, PowerShell, or Command Prompt.
  * **macOS/Linux:** Terminal.
* A text editor, such as Visual Studio Code or Notepad.
* A project folder containing at least one file.
* Basic knowledge of creating, opening, and saving files.
* Your GitHub username and the email address associated with your GitHub account.

This procedure uses the command line because it demonstrates the main Git steps clearly. Git should be configured with your name and email before you create the first commit.

A **commit** records a version of your project so that its changes can be tracked.

---

## Procedure

### 1. Open a command-line application

**Action:** Open Git Bash, PowerShell, Command Prompt, or Terminal.

**Expected result:** A command-line window appears with a prompt where you can enter commands.

---

### 2. Check whether Git is installed

**Action:** Enter the following command:

```bash
git --version
```

**Expected result:** The window displays a Git version number, such as `git version 2.x.x`.

---

### 3. Configure your Git name

**Action:** Enter the following command, replacing the example name with your own name:

```bash
git config --global user.name "Your Name"
```

**Expected result:** Git saves your name as the author of future commits.

---

### 4. Configure your Git email address

**Action:** Enter the following command, replacing the example address with the email connected to your GitHub account:

```bash
git config --global user.email "you@example.com"
```

**Expected result:** Git saves your email address for future commits.

---

### 5. Open the project folder in the command line

**Action:** Use the `cd` command to move into your project folder.

For example:

```bash
cd path/to/your-project
```

On Windows, a command might look like:

```bash
cd "C:\Users\Student\Documents\my-project"
```

**Expected result:** The command-line prompt shows that you are working inside the project folder.

---

### 6. List the project files

**Action:** Enter the appropriate command for your operating system:

```bash
ls
```

On Windows Command Prompt, use:

```cmd
dir
```

**Expected result:** The contents of your project folder are displayed.

---

### 7. Create a local Git repository

**Action:** Enter:

```bash
git init
```

**Expected result:** Git creates a hidden `.git` folder and reports that an empty Git repository has been initialized.

---

### 8. Check the repository status

**Action:** Enter:

```bash
git status
```

**Expected result:** Git displays the files that are not yet being tracked.

---

### 9. Add the project files to the staging area

**Action:** Enter:

```bash
git add .
```

The period (`.`) means that files from the current folder are added.

**Expected result:** Git stages the project files so they can be included in the next commit.

---

### 10. Confirm which files are staged

**Action:** Enter:

```bash
git status
```

**Expected result:** The files appear under a section such as **Changes to be committed**.

---

### 11. Create the first commit

**Action:** Enter:

```bash
git commit -m "Initial commit"
```

**Expected result:** Git creates a commit with the message `Initial commit` and displays a summary of the files recorded.

---

### 12. Open GitHub in a web browser

**Action:** Navigate to GitHub and sign in to your account.

**Expected result:** Your GitHub account page is available.

---

### 13. Start creating a new repository

**Action:** Select **New repository** from your GitHub account.

**Expected result:** GitHub displays the new-repository form.

---

### 14. Enter a repository name

**Action:** Type a short name for the repository, such as `my-first-project`.

**Expected result:** The repository name appears in the repository-name field.

---

### 15. Select the repository visibility

**Action:** Choose either **Public** or **Private**.

**Expected result:** GitHub records whether other users can view the repository.

---

### 16. Leave initialization options disabled

**Action:** Do not select options to add a README file, `.gitignore` file, or license.

**Expected result:** The remote repository will be empty, preventing it from conflicting with the commit already created locally.

---

### 17. Create the GitHub repository

**Action:** Select **Create repository**.

**Expected result:** GitHub displays the new empty repository and provides commands for connecting an existing local repository.

---

### 18. Copy the repository URL

**Action:** Copy the HTTPS URL shown on the repository page.

It will look similar to:

```text
https://github.com/your-username/my-first-project.git
```

**Expected result:** The repository address is stored in your clipboard.

---

### 19. Connect the local repository to GitHub

**Action:** Return to the command-line window and enter the following command, replacing the URL with the one you copied:

```bash
git remote add origin https://github.com/your-username/my-first-project.git
```

**Expected result:** Your local repository now has a remote destination named `origin`.

---

### 20. Rename the local branch to main

**Action:** Enter:

```bash
git branch -M main
```

**Expected result:** The current local branch is named `main`.

---

### 21. Upload the first commit

**Action:** Enter:

```bash
git push -u origin main
```

**Expected result:** Git uploads the commit and project files to GitHub. The `-u` option connects the local `main` branch to the remote branch so that future pushes can use a shorter command.

---

### 22. Verify the uploaded files

**Action:** Refresh the repository page in your web browser.

**Expected result:** The project files and the **Initial commit** message appear on GitHub.

---

## Screenshot Description

Include a screenshot of the GitHub repository page immediately after the upload.

The screenshot should show:

* The repository name near the top.
* The uploaded project files in the file list.
* The **Initial commit** message.
* The `main` branch selected.
* The GitHub repository page header or repository address.

This screenshot provides visual evidence that the local project was successfully connected to GitHub and uploaded.

---

## Troubleshooting

### Error: "Repository not found" or "Permission denied"

The most common beginner error occurs during the push step:

```bash
git push -u origin main
```

If Git reports **"Repository not found"** or **"Permission denied"**, first check the remote URL.

**Action:** Enter:

```bash
git remote -v
```

**Expected result:** Git displays the URL connected to the `origin` remote.

Make sure the URL contains the correct GitHub username and repository name.

If the URL is incorrect:

**Action:** Replace the remote URL using:

```bash
git remote set-url origin https://github.com/your-username/my-first-project.git
```

**Expected result:** The `origin` remote is updated with the correct GitHub repository URL.

**Action:** Run the push command again:

```bash
git push -u origin main
```

**Expected result:** Git authenticates with GitHub and uploads the local `main` branch and its commit.

If GitHub asks you to authenticate, sign in with the account that owns the repository or has permission to write to it. Also check that the repository was created under the expected GitHub account and that its name matches the URL exactly.

---

## Completion Check

The procedure is complete when:

* `git status` shows a clean working tree.
* The GitHub repository contains the project files.
* The repository shows the **Initial commit**.
* The local `main` branch has been pushed to the GitHub `main` branch.

## Conclusion

You have successfully created a local Git repository, made your first commit, connected it to GitHub, and uploaded your project.
