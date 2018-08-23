# Git and GitHub
In this article, we will be going over the following topics:
* What is git?
  * Basic Git Commands
* What is GitHub?
* Why is it important?

## What is git?
From [Wikipedia](https://en.wikipedia.org/wiki/Git):
> Git is a version control system for tracking changes in computer files and coordinating work on those files among multiple people. It is primarily used for source code management in software development, but it can be used to keep track of changes in any set of files. As a distributed revision control system it is aimed at speed, data integrity, and support for distributed, non-linear workflows.

So what does that all mean? Simply put, git is a system which allows people to work together on programming projects and track those changes. At its core, git is used through a command line interface (which will now be referred to as "CLI") to interact with your files. 

![Git Command Line Interface](https://i.imgur.com/qRttxO6.png)

_**Figure 1** Example of git's command line interface on Linux._

Different commands allow git to do a variety of functions like cloning a remote repository to a local directory and pushing new changes to GitHub. The section below goes over a few essential commands that you will be using.

### Basic git commands
`git clone <repository url>` creates a local copy of a project that already exists remotely. This is commonly referred to as *cloning*. In order to clone the unit website, you would run the command `git clone https://github.com/CA-935/ca-935.github.io.git`.

`git pull` updates your local directory with the remote directory. This command is **extremely** important to ensure that no conflicts occur between remote and local files. It would be used if someone else has made a change that you do not have locally.

`git add <parameter>` stages your new changes. Staging changes is like taking a "snapshot" of your current files. Examples of the command include:

`git add assets/img/reallycoolunitphoto.jpg` - Stages the file `reallycoolunitphoto.jpg`.

`git add .` - Stages all changes and new additions in your project directory.

`git commit <parameter>` saves the snapshot made in `git add` to the project history. This command is usually accompanied by the `-m` parameter to denote a "commit message" which describes the changes you have made. Generally, these commits are a short and describe clearly what you have changed. You should always add a commit message so others can understand what you have done in your commit.

`git commit -m "Added unit photo"`

`git push` pushes changes from your local directory to the remote directory. This command can only be used after `git add` and `git commit` have been used.

## What is GitHub?
Now what does GitHub do? GitHub serves as the remote directory for the website. Everything located on here is reflected onto the actual unit website. It also allows you to see things such as changes clearly and easily.

## Why is it important?
We use git and GitHub because we are committed to creating a free and open source website which can be drawn upon by other JROTC units to improve their own websites. Additionally, git allows our staff to collaborate on creating and maintaining a user-friendly website to display information to our corps. These two services offer a unique learning experience for our cadets so they can improve their own technological knowledge. 

## Summary
In this article, we went over the following topics:
* What is git?
  * Basic Git Commands
* What is GitHub?
* Why is it important?

[This video](https://www.youtube.com/watch?v=uUuTYDg9XoI) further summarizes everything we went through in this article.

## Further Reading (highly recommended!... seriously!)
Want to learn more about Git and GitHub? Check out the following resources below:
* [Git Handbook](https://guides.github.com/introduction/git-handbook/)
* [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
* [Git Documentation](https://git-scm.com/doc)