In Git, the `git commit` command is used to save changes to the local repository. It creates a snapshot of the changes you've staged in the staging area. Here are the key `git commit` commands and related options:

1. **Basic Commit:**
   - The basic `git commit` command commits changes that have been added to the staging area.

   ```bash
   git commit -m "Commit message"
   ```

   For example:
   ```bash
   git commit -m "Fix typos in README"
   ```

   This command creates a new commit with the changes that are currently in the staging area.

2. **Amending the Last Commit:**
   - If you need to make changes to the last commit (for example, to add a file you forgot), you can use the `--amend` option.

   ```bash
   git commit --amend
   ```

   This command allows you to add changes to the previous commit and modify its commit message.

3. **Committing All Changes:**
   - If you want to commit all changes in the working directory (both staged and unstaged), you can use the `-a` option.

   ```bash
   git commit -am "Commit message"
   ```

   This command automatically stages and commits all changes.

4. **Committing Specific Files:**
   - If you only want to commit specific files without using the staging area, you can list the filenames after the `git commit` command.

   ```bash
   git commit -m "Commit message" <filename1> <filename2> ...
   ```

   For example:
   ```bash
   git commit -m "Add new feature" file1.txt file2.txt
   ```

5. **Committing with Date and Time:**
   - You can set the commit date and time manually using the `--date` option.

   ```bash
   git commit --date="YYYY-MM-DD HH:MM:SS" -m "Commit message"
   ```

   Replace "YYYY-MM-DD HH:MM:SS" with the desired date and time.

6. **Viewing Commit History:**
   - To view the commit history, you can use the `git log` command.

   ```bash
   git log
   ```

   This command shows a detailed history of commits, including commit messages, authors, dates, and commit hashes.

7. **Undoing the Last Commit:**
   - If you want to undo the last commit (while keeping the changes in your working directory), you can use the `--soft` option.

   ```bash
   git reset --soft HEAD^
   ```

   This command resets the HEAD pointer to the previous commit, leaving changes in the staging area.

Remember to replace "Commit message" with a meaningful message describing the changes made in the commit. Good commit messages provide context and make it easier to understand the purpose of each commit in the project history.