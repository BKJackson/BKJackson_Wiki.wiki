
## Docker Entrypoint   
Entrypoint sets the command and parameters that will be executed first when a container is run.  
Any command line arguments passed to ```docker run <image>``` will be appended to the entrypoint command, and will override all elements specified using ```CMD```. 
[How to use Entrypoint with Docker and Docker Compose](https://medium.com/the-code-review/how-to-use-entrypoint-with-docker-and-docker-compose-1c2062aa17a2)  

### Dockerfile ENTRYPOINT instruction syntax:  
Use capital letters for ENTRYPOINT.  
#### If you need shell processing features, use:  
But note that this prevents any CMD or run command line arguments from being used. Also, since sh -c does not pass signals, the executable will not be the container's PID 1 and so will not receive Unix signals such as a SIGTERM from docker stop <container>.  
```
ENTRYPOINT ["sh", "-c", "echo $HOME"]  
```  

#### Calling an entrypoint script from Dockerfile  
```
COPY ./docker-entrypoint.sh /  
ENTRYPOINT ["/docker-entrypoint.sh"]  
CMD ["postgres"]  
```

### Docker Compose entrypoint (docker-compose.yml)    
Note: Use lowercase letters.  
```
entrypoint: /code/entrypoint.sh  
```  
#### entrypoint lists in docker-compose.yml  
```
entrypoint:
    - php
    - -d
    - zend_extension=/usr/local/lib/php/xdebug.so
    - -d
    - memory_limit=-1
    - vendor/bin/phpunit  
```
#### override entrypoint instructions at runtime with the --entrypoint flag  
```
docker run --entrypoint  

docker-compose run --entrypoint  
```

### Mounting directories  
[Mount host directory with a symbolic link inside in docker container
](https://stackoverflow.com/questions/38485607/mount-host-directory-with-a-symbolic-link-inside-in-docker-container#)   
- In general, symlinks do not work. Use the absolute and exact paths.  
```
-v /home/test/:/home/test -v /mnt/mountedfile:/mnt/mountedfile  
```
  