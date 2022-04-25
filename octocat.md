# Octocat

## Version Control
Version control is a system that records changes to a file or set files over time so that you can recall specific versions later. So, if you want to keep every version of your files then a Version Control System (VCS) is a very wise thing to use. Using a VCS also generally means that if you screw things up or lose files, you can easily recover.

### Local Version Control System.
A local version control system is a local database located on your computer, in which every file change is stored as a patch. Every patch set contains only the changes made to the file since its last version. With this kind of system, it’s hard to work in a team because everything is stored locally.
<img src="./Photos/local-version-control.png">

### Centralized Version Control System.
A centralized version control system has a single server that contains all the file versions. This enables multiple clients to simultaneously access files on the server, pull them to their local computer or push them onto the server from their local computer. This way, everyone usually knows what everyone else on the project is doing. Administrators have control over who can do what. This allows for easy collaboration with other developers. The issue with this structure is that everything is stored on the centralized server. If something were to happen to that server, nobody can save their versioned changes, pull files of collaborate at all. 
<img src="./Photos/centralized.png">

### Distributed Version Control System.
With distributed version control systems, clients don’t just check out the latest snapshot of the files from the server, they fully mirror the repository, including its full history. Everyone collaborating on a project owns a local copy of the whole project and owns their own local database with their own complete history. With this model, if the server becomes unavailable or dies, any of the client repositories can send a copy of the project's version to any other client or back onto the server when it becomes available. It is enough that one client contains a correct copy which can then easily be further distributed.
**Git is the most well-known example of distributed version control systems.**
<img src="./Photos/distributed.png">

#### Resources
* https://serengetitech.com/tech/introduction-to-git-and-types-of-version-control-systems/
* https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control 



## Git.
Git is the most widely used modern version control system in the world today. The major difference between Git and any other VCS is the way Git thinks about its data. Conceptually, most other systems store information as a list of file-based changes. These other systems think of the information they store as a set of files and the changes made to each file over time.
Git doesn’t think of or store its data this way. Instead, Git thinks of its data more like a series of snapshots of a miniature filesystem. With Git, every time you commit, or save the state of your project, Git basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot. Git thinks about its data more like a stream of snapshots.

### The Three States.
Git has three main states that your files can reside in: modified, staged, and committed. 
* Modified means that you have changed the file but have not committed it to your database yet.
* Staged means that you have marked a modified file in its current version to go into your next commit snapshot.
* Committed means that the data is safely stored in your local database. 
<img src="./Photos/git.png">

#### Resources
* https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F 



## GitHub
GitHub is an online software development platform used for storing, tracking, and collaborating on software projects. It enables developers to upload their own code files and to collaborate with fellow developers on open-source projects.

### Repository.
You create a repository on GitHub for a single project. Repositories can contain folders and files, images, videos, spreadsheets, and data sets. Just everything that your project needs. Often, repositories include a README file, a file with information about the project. README files are written in the markdown language. 

### Branch.
Branching lets you have different versions of a repository at one time. Your repository has always one branch named main. You can create additional branches of the main in your repository. Branching is helpful when you want to add new features to a project without changing the main source of code. The word on the additional branches will not show at your main branch until you merge them.

### Pull Request.
Pull requests are the heart of collaboration on GitHub. When you open a pull request, you're proposing your changes and requesting that someone review and pull in your contribution and merge them into their branch. Pull requests show diffs, or differences, of the content from both branches. The changes, additions, and subtractions are shown in different colours.

### Merging.
If you done with the pull request, you can put all the work back to the main branch. To do this you have to merge everything.

### READMEs.
You can add a README file to a repository to communicate important information about your project. A README, along with a repository license, citation file, contribution guidelines, and a code of conduct, communicates expectations for your project and helps you manage contributions.
A README is often the first item a visitor will see when visiting your repository. README files typically include information on:
* What the project does
* Why the project is useful
* How users can get started with the project
* Where users can get help with your project
* Who maintains and contributes to the project?
A README should contain only the necessary information for developers to get started using and contributing to your project. **Longer documentation is best suited for wikis.** For more information, see

### Open source
When a project is open source, that means anybody is free to use, study, modify, and distribute your project for any purpose. These permissions are enforced through an open-source license.

#### Resources
* https://opensource.guide/starting-a-project/
* https://docs.github.com/en/get-started/quickstart/github-flow
* https://docs.github.com/en/get-started/quickstart/hello-world
* https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes#creating-your-wiki
