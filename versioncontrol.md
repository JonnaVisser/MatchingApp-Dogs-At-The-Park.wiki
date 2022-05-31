# Version Control
Version control is a system that records changes to a file or set files over time so that you can recall specific versions later. So, if you want to keep every version of your files then a Version Control System (VCS) is a very wise thing to use. Using a VCS also generally means that if you screw things up or lose files, you can easily recover.

## Local Version Control System.
A local version control system is a local database located on your computer, in which every file change is stored as a patch. Every patch set contains only the changes made to the file since its last version. With this kind of system, it’s hard to work in a team because everything is stored locally.<br>
<img src="./Photos/local-version-control.png" width="300">

## Centralized Version Control System.
A centralized version control system has a single server that contains all the file versions. This enables multiple clients to simultaneously access files on the server, pull them to their local computer or push them onto the server from their local computer. This way, everyone usually knows what everyone else on the project is doing. Administrators have control over who can do what. This allows for easy collaboration with other developers. The issue with this structure is that everything is stored on the centralized server. If something were to happen to that server, nobody can save their versioned changes, pull files of collaborate at all. <br>
<img src="./Photos/centralized.png" width="300">

## Distributed Version Control System.
With distributed version control systems, clients don’t just check out the latest snapshot of the files from the server, they fully mirror the repository, including its full history. Everyone collaborating on a project owns a local copy of the whole project and owns their own local database with their own complete history. With this model, if the server becomes unavailable or dies, any of the client repositories can send a copy of the project's version to any other client or back onto the server when it becomes available. It is enough that one client contains a correct copy which can then easily be further distributed.
**Git is the most well-known example of distributed version control systems.**<br>
<img src="./Photos/distributed.png" width="300">

---

#### Resources
* D. J., S. D. C. (2020, December 11). Introduction to git and types of version control systems. Serengeti. Retrieved May 2022, from https://serengetitech.com/tech/introduction-to-git-and-types-of-version-control-systems/ 
* git. (n.d.). 1.1 getting started - about version control. Git. Retrieved May 2022, from https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control 
