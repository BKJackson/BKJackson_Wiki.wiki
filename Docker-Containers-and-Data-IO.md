
## Mounting data storage locations
[Define named volume with host mount in the docker compose file](http://blog.code4hire.com/2018/06/define-named-volume-with-host-mount-in-the-docker-compose-file/) - example of how to specify .env variables in docker-compose.yml files    
[Customize your MySQL Database in Docker](https://medium.com/better-programming/customize-your-mysql-database-in-docker-723ffd59d8fb) - Creating Docker images and using bind mounts to customize your MySQL database, Mar 30, 2018     
[Creating and mounting a data volume container](https://docs.docker.com/v17.03/engine/tutorials/dockervolumes/#creating-and-mounting-a-data-volume-container)  

#### Copy a file from a running container to the host  
Can use containerId or containername  
```
docker cp <containerId>:/file/path/within/container /host/path/target  
```  

#### Copy files from a host to the running container  
Single file:  
```
docker cp foo.txt mycontainer:/foo.txt  
```  
Multiple files  
```
docker cp src/. mycontainer:/target  
```


#### Example of using .env variables for mounted volumes  
docker-compose.yml:  
```
  web_app_cli:
    image: code4hire/dev-images:php-7.2-cli
    hostname: "web_app_cli"
    working_dir: ${WEB_DESTINATION_PATH}
    volumes:
      - ${WEB_APP_PATH}:${WEB_DESTINATION_PATH}
```  
.env:  
```
WEB_APP_PATH=./web/application
WEB_DESTINATION_PATH=/application
```

#### Articles on setting your environment variables  
[How to set environment variables for your web apps (for SECRET_KEY etc)](https://help.pythonanywhere.com/pages/environment-variables-for-web-apps/)  
[Add a volume to an existing docker container](https://stackoverflow.com/questions/28302178/how-can-i-add-a-volume-to-an-existing-docker-container?noredirect=1&lq=1)  


#### Access all environment variables  
```
import os  
print(os.environ)  
print(os.environ['HOME'])  
print(os.environ['PATH'])  
```


## Mounting Azure blob store and SQL databases    
[Install PowerShell (various versions)](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell?view=powershell-6#powershell-core)  

#### Mount Azure blob store  
[Mount an Azure file share in Azure Container Instances](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files) - Official Azure docs Nov. 2018  
[Mounting Azure File Share As Volumes In Azure Containers - Step By Step Demo](https://www.c-sharpcorner.com/article/mounting-azure-file-share-as-volumes-in-azure-containers-step-by-step-demo/) - July 2018  
[Docker Volume Driver for Azure File Storage](https://github.com/Azure/azurefile-dockervolumedriver) - 3 yrs old and deprecated, but has the early raw bits  
[Tutorial: Deploy a multi-container group using a Resource Manager template](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-multi-container-group) - 4/2019  
[Tutorial: Deploy a multi-container group using a YAML file](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-multi-container-yaml) - 4/2019  
[Configuring Azure Blob Storage for Integrated Docker Registry](https://docs.okd.io/1.5/install_config/storage_examples/azure_blob_docker_registry_example.html)  

#### Connecting to Azure storage emulator  
[Azure Storage emulator for development and testing](https://docs.microsoft.com/en-us/azure/storage/common/storage-use-emulator) - 8/9/2018   
[Connecting to Azure Storage Emulator in a Docker container from another container?](https://stackoverflow.com/questions/49268916/connecting-to-azure-storage-emulator-in-a-docker-container-from-another-containe?rq=1) - StackOverflow question - unanswered btw   

#### Azure File - Note: Azure Files are not Azure Blobs!    
[Azure File Storage as a Docker Plugin](https://jmaitrehenry.ca/2018/03/11/azure-file-storage-as-a-docker-plugin/) Azure File is a Docker Volume Driver which uses Azure File Storage to mount file shares on the cloud to Docker containers as volumes. It uses network file sharing (SMB/CIFS protocols) capabilities of Azure File Storage.   

[Docker Cloudstor for Azure persistent data volumes](https://docs.docker.com/docker-for-azure/persistent-data-volumes/) - Cloudstor is a modern volume plugin built by Docker. It comes pre-installed and pre-configured in Docker Swarms deployed on Docker for Azure.  

#### Mount Azure SQL database  
[Quickstart: Run SQL Server container images with Docker](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-2017&pivots=cs1-bash) - 5/13/2019, In this quickstart, you use Docker to pull and run the SQL Server 2017 container image, mssql-server-linux. Then connect with sqlcmd to create your first database and run queries.    
[Configure SQL Server container images on Docker](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-configure-docker?view=sql-server-2017) - 1/2019  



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

#### Simple entrypoint example that returns a value  
Simple Dockerfile:  
```
FROM mcr.microsoft.com/dotnet/core/runtime:3.0-alpine

ENTRYPOINT ["echo"] 
```

Small bash script that builds the container, runs it with argument 42 and verifies that the output is the same as the input: 
```
#!/usr/bin/env bash
docker build -t hjerpbakk/example .

ARGUMENT="42"
RESULT=$(docker run --rm hjerpbakk/example "$ARGUMENT")

if [ "$RESULT" = "$ARGUMENT" ]; then
   echo "container ran successfully";
   exit;
fi

echo "container failed. Expected:"
echo "$ARGUMENT"
echo "but got:"
echo "$RESULT"
exit 1;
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
  
### Shared drives are needed for data outside of /Users   
If your project is outside of the Users directory (cd ~), then you need to share the drive or location of the Dockerfile and volume you are using. If you get runtime errors indicating an application file is not found, a volume mount is denied, or a service cannot start, try enabling file or drive sharing. Volume mounting requires shared drives for projects that live outside of C:\Users (Windows) or /Users (Mac), and is required for any project on Docker Desktop for Windows that uses Linux containers. For more information, see Shared Drives on Docker Desktop for Windows, File sharing on Docker for Mac, and the general examples on how to Manage data in containers. [Source](https://docs.docker.com/compose/gettingstarted/)  
* [Docker for Windows - Shared Drives](https://docs.docker.com/docker-for-windows/#shared-drives)  
* [Mac File Sharing](https://docs.docker.com/docker-for-mac/#file-sharing)  
* [Docker Volumes](https://docs.docker.com/storage/volumes/)