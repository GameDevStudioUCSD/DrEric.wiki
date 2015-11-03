#Git and GitHub

## Introduction:
Git is version control system widely used in both industry and academia that supports both individual and collaborative projects. GitHub provides a graphical user interface for git and free public online repositories to store projects. As a version control system, Git keeps track of changes made to a project in increments, backups up a developer's progress, and allows developers to rollback to an earlier state in the project if desired. The CSE department at UCSD teaches students the basics of using git; however, this document serves to teach students who haven't taken CSE 15L and to highlight some collaborative features of git that GDS holds near and dear because they make our lives easier.

##Basics:
The following commands are the most frequently used throughout the git workflow:
git status
git pull
git add
git rm
git commit
git checkout
git push

### git status
This command reports a wealth of information about the current status of your repository. It tells you which files are not being tracked by git, which files that you have modified, which files are staged to commit, and other useful things. Don't worry if that doesn't make too much sense now – we introduce this command early because almost every other command changes the status of repository