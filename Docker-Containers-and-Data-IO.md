
#### Docker Entrypoint   
Entrypoint sets the command and parameters that will be executed first when a container is run.  
Any command line arguments passed to ```docker run <image>``` will be appended to the entrypoint command, and will override all elements specified using ```CMD```. 
[How to use Entrypoint with Docker and Docker Compose](https://medium.com/the-code-review/how-to-use-entrypoint-with-docker-and-docker-compose-1c2062aa17a2)  

#### Mounting directories  
[Mount host directory with a symbolic link inside in docker container
](https://stackoverflow.com/questions/38485607/mount-host-directory-with-a-symbolic-link-inside-in-docker-container#)   
- In general, symlinks do not work. Use the absolute and exact paths.  
```
-v /home/test/:/home/test -v /mnt/mountedfile:/mnt/mountedfile  
```
  