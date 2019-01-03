### [What is it?](https://amaysim.engineering/the-3-musketeers-how-make-docker-and-compose-enable-us-to-release-many-times-a-day-e92ca816ef17)   

In a nutshell, the 3 Musketeers is a pattern for developing software in a repeatable and consistent manner.   

The pattern now uses the combination of **Docker**, **Docker Compose**, and **Make**, which we’ve dubbed “The 3 Musketeers”.  

It leverages Make as an _orchestration tool_ to test, build, run, and deploy applications using Docker and Docker Compose. The Make and Docker/Compose commands for each application are maintained as part of the application’s source code and are invoked in the same way whether run locally or on a CI/CD server.  


Source: https://amaysim.engineering/the-3-musketeers-how-make-docker-and-compose-enable-us-to-release-many-times-a-day-e92ca816ef17  