<br>
### Why version control?
- ability to compare the difference between versions
   - aka, performing a _diff_
- ability to add or change content
   - aka, performing a _commit_
- create folders for content that automatically look for changes in contained files
   - aka, such a git folder is a _repository_
   - unobtrusively operates on whole folders
- saves tedium of file name versioning (e.g., file-1-new-v2.html)
- serves as a backup strategy
- won't interfere in your day-to-day work
   - caveat: until you explicitly ask it to save a project snapshot at any given time
- avoids risk of autosave features
   - because you control how and when to commit changes to a project
- any changes can be merged automatically, so you never have to figure out who to redo something you overwrote
   - can be considered a "change control system" not just a version control system
- can branch and merge back easily

### Make sure Git is Installed
- type:<br>
$ git --version
- should see something like: git version 1.8.0

### Creating a Repository from a Local Folder on Your Computer
- First, make a folder on your local computer for the repository and cd into that directory
- Then initialize it to make it a Git repo by typing:<br>
$ git init
- Note: You must initialize the repo from _within_ the directory that you just created

### To un-Git a Folder on Your Computer
- delete the .git folder and its contents by typing:<br>
$ rm -rf .git

### Cloning an Existing Repository from Github
- this is another way to create and start working with a new git repository
- type:<br>
$ git clone git://github.com/paulirish/html5-boilerplate.git
- see the contents by cd'ing into the new folder called html5-boilerplate:<br>
$ cd html5-boilerplate
- in this new cloned repository, you can see the whole history of the project by looking at the git-log:<br>
$ git log
- if you want more details about what changed in a specific version, use git-diff and the hash id to compare it to previous changes:<br>
$ git diff b59c1cc00e1f6a25a12a224080a70287fa33e4da
   - lines that have been added will begin with a + sign, those that have been removed will begin with a - sign
- to find out which files where changed recently, type:<br>
$ git status
   - this will show you files that are:
       - "Changes to be committed" that is, changed but not updated (staged)
       - "Changed but not updated" that is, staged but not committed

### Adding and Committing Changes
- changing and saving files isn't the same as committing them
- before you can commit a change, you need to git-add the file to what is called the "staging area"

### The Staging Area & Using Git Add
- the staging area is also known as the index
- what it's used for
   - the staging area is designed so that you can _craft_ your commits regardless of when you edit the actual code
   - helps you break down your commits by features rather than by when you edited the text files containing them
   - considered a solution to the "tangled working copy problem"
- a good practice is to submit logically or functionally independent files in separate commits
   - for example, you can break down your commits by features that are being changed or updated
   - why features?: this allows you to move those features around easily later on
   - if you want to bring a whole set of features from one branch to another, it's much easier to have them within their own commits. 
- to stage a change, type:<br>
$ git add css/style.css

### Adding a Brand New File with Two 'add's
- you need to first 'add' it to the repo, and then 'add' it to staging
- untracked files can be identified with 'git status'
- to add every file in a directory to the staging area, type:<br>
$ git add .

### How Git Looks at Your Files & Using the Patch Option
- git doesn't actually see your code as discrete files
- it sees everything in your repository as one big hunk of text
  - this is how it can keep track of diffs and renames across files within a repository
- this comes in handy when you're working on different features that may happen to be in the same file, and you want to break them into separate commits
   - there is a special option called 'git add --patch' which allows you to stage code by "hunk" rather than by a whole file
   - see this article to learn more about using the patch option: http://tomayko.com/writings/the-thing-about-git

### Committing A Change
- to commit a change, type:<br>
$ git commit -m "killed the hot pink selector"
- to confirm the commit (optional), type:<br>
$ git log

### Shortcut: Add and Commit a Change in A Single Command
- type:<br>
$ git commit -am "added some random text"

### Branching
- Why branch? 
   - When you have an idea for a new feature that is too big for a single commit
- What is a branch?
   - A copy of the state of a repository at any commit
- The "master" branch
   - this is the default branch that every Git repository starts out with
   - there is nothing special about the master branch
   - but it is usually considered the "stable" branch alongside developmental or experimental branches for new features or bug fixes
- to see all branches, type:<br>
$ git branch
   - you will see something like: * master
   - the star marks the current branch
- to create a new branch and move to it, type:<br>
$ git checkout -b development
- git will always keep track of which branch you're "sitting on"
   - and it will stay there unless you explicitly checkout another branch
   - this will be important when we decide to merge
- checking out a branch *Caution*
   - when you checkout a branch, the files in your working directory will change in place to wherever the code happens to be in that branch
       - ? "change in place" ?
       - this means git will actually "edit" your files to match the version in the branch you are checking out
       - you will see the changes "flip" in your text editor
   - nothing will be lost AS LONG AS IT IS COMMITTED in one branch or another
   - make sure you have saved files in your text editor BEFORE checking out another branch because your non-git-aware changes could be overwritten
       - ? what is a non-git-aware change ?
- Note: Git doesn't care about when you use an application's save function, only when you deliberately use the commit command.
- another caution: If you make a change to newfile.txt, but do not stage it, and then run 'git checkout newfile.txt'. it will revert the file to its state in the last commit with no undo.
   - ? author doesn't explain why you would point a checkout at a file ?

### Merging
- suppose we finished our new feature on the new development branch and we want to merge it with our master branch because it's ready to ship
- to merge, we must checkout the branch we want to merge into and then merge the target branch into it
- 1. checkout the branch we want to merge into (the master branch):<br>
$ git checkout master
- 2. merge the target branch (development) into it:<br>
$ git merge development
- now all of your changes in development will be merged with master
- now, to clean up, delete the development branch:<br>
$ git branch -d development

### Moving a File from One Branch to Your Current Branch
- use:<br>
$ git checkout development myfile.txt
- it will replace the file in the current branch (if it exists) with the development version of the file
- can be destructive if you're not careful

