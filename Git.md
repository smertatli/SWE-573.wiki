***
**This wiki is for documentation of knowledge about Git.**

**This includes:**
* what Git is
* basic structure and terminologies of Git
* useful commands of it that are needed frequently
* useful resources for further references
***


# Say Hi to Git!

**Version control systems (VCS)** are the tools that are commonly used in software engineering. The terms **version control**, which is a component of software configuration management refers to a class of systems that are used for managing and tracking changes to computer programs, documents or any other collection of files.

**Git** is just one of many VCSs available today and it is the most popular, widely-used one indeed. **The main distinguishing factor of Git from other VCSs is that it is distributed** meaning that everyone has a copy of the entire repository rather than accessing it via a central server.

## Let's learn about some terminologies about Git
Git has its own terminologies that we need to know to understand the structure and logic behind Git. 


 - First thing first: it is all about **branching**! A **branch** is a
   diversion from the main line of development (which is called master
   branch). We need this diversion because we need to do some work such
   as developing new functions without changing the main code. We need
   to make sure that what we have developed works as expected before
   adding it to the main code.
   
 - Branches bring the term **revision**. When we do our development in
   our branch, we need to commit those changes to main code. Every
   commit we do creates a revision with a unique **commit message** and
   **unique id**. It is a best practice to write explanatory commit message for every commit so that we can track in the log file what is
   implemented in a specific commit.
   
 - A repository that is hosted on a remote server called **remote**. We
   usually access it via ssh or https.
   
 - All the contents that are tracked by Git collectively is called
   **repository**. Once we create a copy of a repository to our locals, it has three trees in it:
    - **Working directory** that holds the original files
	- **Index** which functions as a staging area
	- **HEAD** which refers to the last commit we have made. 

![http://practicalseries.com/1002-vcs/01-pages/02-02-concept/02-images/fig-02-01.svg](http://practicalseries.com/1002-vcs/01-pages/02-02-concept/02-images/fig-02-01.svg)
     `### *http://practicalseries.com/1002-vcs/01-pages/02-02-concept/02-images/fig-02-01.svg`

 - When we clone a remote repository, Git gives a default name to it
   which is **origin**.

> If you clone repository foo from server "[http://bar/foo.git](http://bar/foo.git)" that will be your origin.

 - When we create a repository, Git creates a default branch in it
   called **master**. Its name can be changed, i.e does not have to be
   master.

- **Workflow** is the flow of the changes from a branch to master branch. 

## Basic and Useful Git Commands

 - **To create a new repository at a desired location:** 
 git init
 
 - **To create a copy of:**
  	 - a local repository: 
 	 git clone /path/to/repository
	 - a remote repository: 
	 git clone username@host:/path/to/repository
	 
-	**To propose changes:** 
git add <file_name>** or **git add \*
This will add the corresponding file(s) to Index.

- **To actually commit the changes we have made:** 
git commit -m "Commit message"
This will commit the files changed to HEAD.

-	**To push the changes from HEAD:** 
git push origin master
We can change master to any branch we want to push our commit.


- **To create a branch called feature_x and switch to it:** 
git checkout -b feature_x

-	**To switch back to master branch:**
git checkout master

-	**To delete a branch:**
git branch -d feature_x

- **To make a branch available to others:**
git push origin < branch >