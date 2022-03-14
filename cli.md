# Command Line Interface notes
## 1.	Making a new directory on GIT
New folder: $ mkdir <foldername>

Navigate into an existing folder: $ cd <foldername>

List of items in a folder: $ ls

Turn Git on for a folder: $ git init

## 2.	Adding a new file
Check status of the folder: $ git status

Add the file: $ git add <filename>
to add all changes: $ git add .

commit the file: $ git commit -m "<message>"

Check the changes: $ git diff

## 3.	Set up GitHub to your GIT
Connect GitHub with your local map: $ git remote add origin <URLfromGitHub>

Push changes from local to GitHub: $ git push <remotename> <branch>
remotename = Origin
branch = Master

Add remote connections: $ git remote add <remotename> <url>

Set a URL to a remote: $ git remote set-url <remotename> <url>

pull in changes: $ git pull <remotename> <branchname>

view remote addresses: $ git remote -v

## 4.	Forking // getting a clone on your computer
clone the map on your local: $ git clone <url>

## 5.	Branches
create a new branche: $ git branch <branchname>

work in the new branch: $ git checkout <branchname>
Create and switch to a new branch: $ git checkout -b <branchname>

list of the branches: $ git branch

rename the branch you're currently on: $ git branch -m <new branchname>

## 6.	Pull changes
Pull changes of a other user: $ git pull <remote name> <branchname>

## 7.	Merge changes
Move into the branch you want to merge into: $ git checkout <brachname>

Tell git to merge: $ git merge <brancname>

Delete your old branche: $ git branch -d <branchname>

Delete the branch also from GitHub: $ git push <remotename> --delete <branchname>
