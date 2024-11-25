![gitdataflow](https://github.com/BKJackson/BKJackson_Wiki/blob/master/gitgraphic.png)

#### Git Subpages
* [Git Best Practices](https://github.com/BKJackson/BKJackson_Wiki/wiki/Git-Best-Practices)  
* [The Gitflow Workflow](https://github.com/BKJackson/BKJackson_Wiki/wiki/Gitflow-Workflow)    
* [Managing Merge Conflicts](https://github.com/BKJackson/BKJackson_Wiki/wiki/Managing-Merge-Conflicts)
* [Version Control for Designers - Notes](https://github.com/BKJackson/BKJackson_Wiki/wiki/Version-Control-for-Designers-%7C-Notes)
* [Git Hooks](https://github.com/BKJackson/BKJackson_Wiki/wiki/Git-Hooks)  
* [How to prune unwanted git branches](https://gist.github.com/zkiraly/c378a1a43d8be9c9a8f9)  
* [Archiving Old Branches](http://www.aaronwest.net/blog/index.cfm/2011/6/7/Git-Workflows-Archiving-Old-Branches)  

# Git Workflow Cheatsheet  
https://github.com/hackalog/bus_number/wiki/Github-Workflow-Cheat-Sheet  
## Starting the day. Where was I? What was I doing?
```
git branch         # What branch am I currently on? e.g. {my_branch}
git status         # anything I forgot to commit? If so...
git commit ...     # Commit work in progress
```  

## Didn't I do some work at home last night?
```
git checkout master       # leave whatever branch I was on
git fetch origin --prune  # Check for something new
git merge origin/master   # If updates available, update!
```

## Anything fun happening upstream?  
```
git checkout master
git fetch upstream --prune  # grab latest changes from upstream repo
git merge upstream/master   # merge them into local copy of my form
git push origin master      # push latest upstream changes to my forked repo
git branch --merged master # check for any merged branches that can be safely deleted
git branch -d {name_of_merged_branch} # delete any fully merged branches
```

## Now that master is up to date, you should merge whatever happened in master into your development branch:
```
git checkout {my_branch}
git merge master               # merges master->{my_branch}
git push origin {my_branch}    # Let Github know about the merge  
```

## Dealing with proxies  
[Configure Git to use a proxy](https://gist.github.com/evantoli/f8c23a37eb3558ab8765)  
For error ```unable to access '...' Couldn't resolve host '...'```
```
git config --global http.proxy http://proxyUsername:proxyPassword@proxy.server.com:port  
```


#### Git logs
Formatting Git logs with simple output:  

    git log --pretty=format:"%h - %an, %ar : %s"


Find version ID with git log and checkout old version:   

    git log index.html  
    git checkout <version ID> index.html  

#### Set up git in a new project directory  
```  
git init
git add .
git commit -m "initial git setup in <my-project>"   
```  

#### Cloning 

Clone an existing git repository:

    git clone <url>  

Clone a single branch from a remote git repository:   

    git clone -b <my-branch> --single-branch git@<remote-repo>    


#### Fetch any new work that has been pushed to the server since you last cloned or fetched  

    git fetch origin  


#### Branching - A branch is a label for the 'current' commit in a sequence of ongoing commits  
[A simple way to clean up your git project branches](https://medium.com/@FlorentDestrema/a-simple-way-to-clean-up-your-git-project-branches-283b87478fbc)  

#### Create new branch on local machine and switch to this branch  

    git checkout -b [name_of_new_branch]

#### Reverting uncommitted changes to a file (before git add)   

    git checkout -- <filename>  

#### Rename your local branch ([More steps](https://multiplestates.wordpress.com/2015/02/05/rename-a-local-and-remote-branch-in-git/))   

    git branch -m new-name   

#### Push NEW local branch to remote  

    git push -u origin [name_of_new_branch]  

#### Changing a remote's URL   

    git remote set-url origin git@github.com:USERNAME/REPOSITORY.git  # SSH  

    git remote set-url origin https://github.com/USERNAME/REPOSITORY.git  # HTTPS   


#### Create local branch that tracks remote branch  

    git checkout --track origin/development    

#### See which branches are tracking which remote branches  

    git branch -vv   

#### Take new commits from group `development` branch and add them to personal `development_joe` branch  

    git checkout development
    git pull  
    git checkout development_joe  
    git merge development  

#### Cancel a git merge  

    git merge --abort  

#### Take only select files from one branch to master  

    git checkout master  
    git checkout development README.md  
    git commit -m 'Merging updated README.md file'  

#### See last N commits and dates they were committed  

    git log -5 --pretty=format:"%h - %an, %ad : %s" --date=local  

#### Pull Requests from the command line with request-pull  
* [How to Git PR From The Command Line](https://hackernoon.com/how-to-git-pr-from-the-command-line-a5b204a57ab1) - Tips from Hackernoon      
This is a little tricky and necessary to learn. The basic syntax is:  
```
git request-pull [-p] <start> <url> [<end>]  
```   
* ```-p``` —  Running request-pull without that option will output a summary of changed files. -p is more verbose and will output all changes that have been made from the split commit to the end one.  
* ```<start>``` —  Is the starting point you want to merge to. Most of the time we will give it the master branch and git will calculate the start commit on its own. The start commit is the common ancestor from which the feature branch split.  
* ```<url>``` —  Is the repository to compare to. It can be a local repository and it can be a remote one.  
* ```<end>``` —  The end point we want to stop comparing to. Usually we won’t state the end commit because we would like to merge all recent changes.  

Steps:  
```
git checkout -b <feature_branch>  
git request-pull master ./

# Run a comparison from feature branch to master.  

```

* [git request-pull docs](https://git-scm.com/docs/git-request-pull)  

#### Push local branch to remote repository  

    git push origin development_joe  


#### Delete a local branch  

    git branch -d the_local_branch  


#### Git Config  
Configure Git Settings on your computer:  

    git config --global user.name "Your UserName"  
    git config --global user.email "yourname@email.com"  

Check config settings on your machine:  

    git config user.name  
    git config user.email  

View remote repositories:  

    git remote -v  

Tell Git to use osxkeychain helper using the global credential.helper config:  

    git config --global credential.helper osxkeychain  

#### Git add - places modified versions to staging   

    # Add a single file  
    git add my_notebook.ipynb  

    # Add all changed files, reviewing changed files first  
    git status     
    git add .  

#### Find out who last changed a file  

    git blame <filename>  

#### Change a filename tracked by git  

    git mv file1.txt file-newname.txt  

#### Create a .gitignore file   

    touch .gitignore  

#### [Working with submodules](https://github.blog/2016-02-01-working-with-submodules/)  
```
    # Add rock as a submmodule of slingshot  
    git submodule add https://github.com/<user>/rock rock  

    # Download contents of the submodule rock  
    git submodule update --init --recursive  
```
#### Managing Line Endings in Git Across Windows and Linux/Unix/MacOSX    
[Mind the end of your line](https://adaptivepatchwork.com/2012/03/01/mind-the-end-of-your-line/)  


#### Git on Azure  
[Git Credential Manager for Mac and Linux on Azure](https://github.com/microsoft/Git-Credential-Manager-for-Mac-and-Linux/blob/master/Install.md)  

#### Git Hooks  
What are Git hooks?   
Git hooks are scripts that Git executes before or after events such as: commit, push, and receive. Git hooks are a built-in feature - no need to download anything. Git hooks are run locally.  
[githooks.com](https://githooks.com) - the missing manual    
[Autohook](https://github.com/nkantar/Autohook) - Autohook is a very, very small Git hook manager with focus on automation.   

#### Git Tips  
[A collection of useful .gitignore templates](https://github.com/github/gitignore)    
[10 Git Commands You Should Know](https://towardsdatascience.com/10-git-commands-you-should-know-df54bea1595c) - Jeff Hale, Feb. 28, 2019  
[Git tip: How to "merge" specific files from another branch](https://jasonrudolph.com/blog/2009/02/25/git-tip-how-to-merge-specific-files-from-another-branch/)  
[GitHub Forking Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962)  


#### Git Docs & Guides
[Git Official Docs](https://git-scm.com/doc)  
[Understanding the GitHub Workflow](https://guides.github.com/introduction/flow/)  
[Git quick reference](https://git-scm.com/docs)  
[Official gittutorial Manual Page](http://git-scm.com/docs/gittutorial)<br>
[Gitref.org - Git reference site & tutorial](http://gitref.org)<br>
[How to undo almost anything with Git](https://blog.github.com/2015-06-08-how-to-undo-almost-anything-with-git/)  
[Git Immersion Guided Tour](http://gitimmersion.com)<br>
[Git for Designers](http://hoth.entp.com/output/git_for_designers.html) - My [Notes]  (https://github.com/BKJackson/BKJackson_Wiki/wiki/Version-Control-for-Designers-%7C-Notes) <br>
[Git for Computer Scientists](http://eagain.net/articles/git-for-computer-scientists/)<br>
[Git Ready: Learn git one commit at a time](http://gitready.com)<br>
[Git-SCM Useful links](http://git-scm.com/doc/ext)  
[A List Apart - Getting Started with Git](http://www.alistapart.com/articles/get-started-with-git/): See notes for this article [here](https://github.com/BKJackson/GettingStartedwithGit/wiki/Get-Started-with-Git-%7C-Notes).  
[Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)  

#### GitHub Docs & Guides
[Understanding the GitHub Flow](https://guides.github.com/introduction/flow/?utm_source=onboarding-series&utm_medium=email&utm_content=read-the-guide-cta&utm_campaign=learn-github-flow-email) 5 minute read.   
[Github Help](https://help.github.com)<br>
[Github - Bootcamp](https://help.github.com/categories/54/articles )<br>
[Learn GitHub.com](http://learn.github.com)   

#### Tutorials & Courses   
[Introduction to Git and GitHub for Python Developers](https://realpython.com/python-git-github-intro/#gitignore)  
[MIT Git Intro](http://fab.cba.mit.edu/classes/MAS.863/doc/tutorials/version_control/index.html) Dhruv Jain   
[Version Control with Git](http://swcarpentry.github.io/git-novice/) From Software Carpentry (~3 hour lesson plan)     
[A git Primer](https://danielmiessler.com/study/git/) Daniel Miessler    
[Updating Git on Mac OS X](https://modulesunraveled.com/installing-git/updating-git-if-you-have-only-version-comes-xcode-or-command-line-developer-tools)   
[git-it](https://github.com/BKJackson/git-it) A workshop for learning Git and GitHub. Based on this guide [Git-it](http://jlord.us/git-it/).   
[Version Control Best Practices](https://www.git-tower.com/learn/git/ebook/en/command-line/appendix/best-practices)  
[Get the Most Out of Git: 7 Best Practices for Budding Developers](https://yeti.co/blog/get-the-most-out-of-git-7-best-practices-for-budding-developers/)      
[Software Carpentry: Version Control with Git](http://swcarpentry.github.io/git-novice/)  

#### Books
[Pro Git, by Scott Chacon](http://git-scm.com/book)  

#### Cheat Sheets
[Err the Blog - Git Cheat Sheet](http://cheat.errtheblog.com/s/git)<br>
[Everyday GIT with ~20 Commands Manual Page](http://git-scm.com/docs/everyday)<br>

#### Videos
[Pro Git Videos](http://git-scm.com/videos)<br>
[Hitler is Informed That He Uses Git](http://www.youtube.com/watch?v=CDeG4S-mJts&feature=fvwrel)

#### GitHub Pages
[GitHub Pages Home](https://pages.github.com) - Includes instructions for getting set up.  
[Using Jekyll as a static site generator with GitHub Pages](https://help.github.com/articles/using-jekyll-as-a-static-site-generator-with-github-pages/) - For customizing GitHub pages.    
[Jekyll templates](http://jekyllrb.com/docs/templates/)  
[Creating a GitHub Pages site with the Jekyll Theme Chooser](https://help.github.com/articles/creating-a-github-pages-site-with-the-jekyll-theme-chooser/)  
[Creating and Hosting a Personal Site on GitHub](http://jmcglone.com/guides/github-pages/) - Step-by-step beginner's guide.    
[Cayman Jekyll Theme](https://github.com/pages-themes/cayman)  

#### Github / Safari issue  
Flush DNS cache when Github freezes Safari windows:  
http://osxdaily.com/2015/11/16/howto-flush-dns-cache-os-x-elcap/
Reference: OSX 10.10.1 Safari freezing when browsing Github.com (And some other cases)  
https://discussions.apple.com/thread/6687771?start=0&tstart=0

#### Other (old) Git Notes Pages
[Getting Started with Git | Notes](https://github.com/BKJackson/BKJackson_Wiki/wiki/Get-Started-with-Git-%7C-Notes) Old notes.  
 