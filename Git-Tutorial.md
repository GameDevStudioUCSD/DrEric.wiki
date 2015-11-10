#Git and GitHub (Under Construction)

## Introduction:
Git is version control system widely used in both industry and academia that supports both individual and collaborative projects. GitHub provides a graphical user interface for git and free public online repositories to store projects. As a version control system, Git keeps track of changes made to a project in increments, backups up a developer's progress, and allows developers to rollback to an earlier state in the project if desired. The CSE department at UCSD teaches students the basics of using git; However, this document serves to teach students who haven't taken CSE 15L and to highlight some collaborative features of git that GDS holds near and dear because they make our lives easier.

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
### git pull
This command will update your current repository with all the changes that have been pushed by other collaborators. It's generally a good practice to pull often to keep your project up-to-date and to avoid merge conflicts!
### git add
This command tells git to track new files and to stage modified files for commit. This means you have to use this command to let git know your file exists. You have to use this command to make changes. You can use status to see what files you have added, what files have been modified, and what files aren't being tracked by git.
### git commit
This command "saves" your changes in git. Only your added files can be committed. You can (and should) specify a message about your change with the -m decorator. This looks like:

     git commit -m "I'm a short message telling other developers useful things!"
***Note:*** Committing only saves your files locally. You have to use git push to save your changes online
### git push
This command sends the commits that you've made off to the repository online. After you push your changes, then any developer with access to the repository you're working on can pull your changes.
### git checkout
This function does a couple of handy things. For one, it acts as a type of undoing fail-safe if you find out you don't like some of your changes. Say you run git status and see you've modified some file foo that you'd prefer not to keep. Running the following command will return foo to its values from the last commit:
  
     git checkout foo
Checkout also lets us switch to other branches. You can think of a branch as another work-space where your actions won't break the primary build. Checking out branches looks the same as checking out an old file version. Say you have a branch bar. Running the following command will switch your current branch to bar:

     git checkout bar