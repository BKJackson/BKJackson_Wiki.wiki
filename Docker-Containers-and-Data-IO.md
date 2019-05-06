
[Mount host directory with a symbolic link inside in docker container
](https://stackoverflow.com/questions/38485607/mount-host-directory-with-a-symbolic-link-inside-in-docker-container#)   
- In general, symlinks do not work. Use the absolute and exact paths.  
```
-v /home/test/:/home/test -v /mnt/mountedfile:/mnt/mountedfile  
```
  