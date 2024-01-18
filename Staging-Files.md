- **Tracking Changes:**

   - After running `git init`, Git starts tracking changes in your project. It doesn't track every file by default; you need to explicitly tell Git which files to track.​

   - The `git init` command also sets up a staging area. The staging area is a crucial part of Git that allows you to selectively choose which changes you want to include in the next commit.​

   - In Git, the staging area is an intermediate area where you prepare and organize changes before committing them to the repository. The staging area allows you to selectively choose which changes to include in the next commit. Here are the key Git commands related to the staging area:

1. **git add:**
   - The `git add` command is used to add changes to the staging area. You can add specific files or all changes in the working directory.

   ```bash
   git add .                                         # Add all changes to the staging area​ from working directory

   git add file_name                                 # Add single changed file to the staging area​ ​from working directory

   git add file_name_1,file_name_2,....,filename_n   # Add multiple changed files to the staging area​ ​from working directory
   ```

2. **git reset:**
   - The `git reset` command is used to unstage changes from the staging area. It can be used with various options to reset changes in different ways.

   ```bash
   git reset            # Unstage all changes in the staging area
   git reset <filename> # Unstage changes for a specific file
   ```

   For example:
   ```bash
   git reset            # Unstages all changes in the staging area
   git reset file.txt   # Unstages changes for file.txt
   ```

3. **git status:**
   - The `git status` command provides information about the status of your working directory, including the changes that are in the staging area and the ones that are not.

   ```bash
   git status
   ```

   This command helps you see which files are staged, unstaged, or untracked.

> Staging Before initial commit
 
![Screenshot from 2024-01-18 11-22-18 (1)](https://github.com/arjunrarjunr/git_basics/assets/95286973/3f9b4f08-4fea-459b-b21e-65da04c02139)
![Screenshot from 2024-01-18 11-28-43](https://github.com/arjunrarjunr/git_basics/assets/95286973/45842341-ed81-4c59-ae73-fab46f7c350b)

