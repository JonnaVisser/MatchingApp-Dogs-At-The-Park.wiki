# Git.
Git is the most widely used modern version control system in the world today. The major difference between Git and any other VCS is the way Git thinks about its data. Conceptually, most other systems store information as a list of file-based changes. These other systems think of the information they store as a set of files and the changes made to each file over time.
Git doesn’t think of or store its data this way. Instead, Git thinks of its data more like a series of snapshots of a miniature filesystem. With Git, every time you commit, or save the state of your project, Git basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot. Git thinks about its data more like a stream of snapshots.

## The Three States.
Git has three main states that your files can reside in: modified, staged, and committed. 
* Modified means that you have changed the file but have not committed it to your database yet.
* Staged means that you have marked a modified file in its current version to go into your next commit snapshot.
* Committed means that the data is safely stored in your local database. 
<img src="./Photos/git.png">

## How to install
So, with Git you get files and send them. This is easy to do. You do this in a terminal and in that terminal, you first need to install git in a folder that you use for your repositories. This is how you do this:

`gitadd .` to get and select all files in your selected folder
`git commit -m "here you write a message` describe what the change is"
`git push` send everything!

---

#### Resources
* 1.3 getting started - what is Git? Git. (n.d.). Retrieved May 2022, from https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F 

