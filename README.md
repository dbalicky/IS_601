ls
lists the contents of a directory

more <file>
lists the contents of a specified file

mkdir <directory>
makes a specified directory

mv <directory> <directory>
moves the first specified directory into the second specified directory
can also be used to rename the directory

pwd
prints the current working directory

cd <directory>
changes the current working directory to the specified directory
cd .. changes to the parent of the current directory

rm <file>
deletes the specified file
use with -rf to force delete directory

git init
initializes a git repository

touch <file>
creates an empty file

vi <file>
opens the file in a built in text editor
:q quits the editor with saving
:w saves the changes to the file
:wq saves and quits the editor

git status
shows the state of the current directory

git add <file>
stages a file for the next commit

git commit
captures a snapshot of currently staged changes and saves to repository history
use with -m to save with a message

git remote add <name> <url>
links the git repository with a remote repository in github using a shorter name to be used instead of entire url

git push -u <name> <branch>
uploads the committed changes of specified branch to name used during remote add into github repository

git branch <branch>
creates thge specified branch
use with -d to delete a specified branch
use with -m to move or rename branch
use with no arguments to display all branches

git switch <branch>
switch to specified branch
use with -c to create and switch to a new branch

git merge <branch>
merges the specified branch with the current branch
