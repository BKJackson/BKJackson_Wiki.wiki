#### Git Hooks  
What are Git hooks?   
Git hooks are scripts that Git executes before or after events such as: commit, push, and receive. Git hooks are a built-in feature - no need to download anything. Git hooks are run locally.  
[githooks.com](https://githooks.com) - the missing manual    
[Autohook](https://github.com/nkantar/Autohook) - Autohook is a very, very small Git hook manager with focus on automation.   
[overcommit](https://github.com/sds/overcommit) - a tool to manage and configure Git hooks.    


#### --no-verify   
If you supply the --no-verify argument to the git command then the command will still be executed even if one (or more) of the hooks failed (i.e. returned a non-zero status code). Please do this only if you know what you are doing. [Source](http://omerkatz.com/blog/2013/2/15/git-hooks-part-1-the-basics)  