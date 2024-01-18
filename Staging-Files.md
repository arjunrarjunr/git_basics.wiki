- **Tracking Changes:**​

   - After running `git init`, Git starts tracking changes in your project. It doesn't track every file by default; you need to explicitly tell Git which files to track.​

​

- **Staging Area Setup:**​

   - The `git init` command also sets up a staging area. The staging area is a crucial part of Git that allows you to selectively choose which changes you want to include in the next commit.​

   ```bash​

   git add .                                         # Add all changes to the staging area​

   git add file_name                                 # Add single changed file to the staging area​

   git add file_name_1,file_name_2,....,filename_n   # Add multiple changed files to the staging area​

   ```