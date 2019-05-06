Docker Subpages:  

* [Docker Best Practices](https://github.com/BKJackson/BKJackson_Wiki/wiki/Docker-Best-Practices)  
* [Docker Compose]()  
* [Docker Swarm]()  
* [Docker and Kubernetes]()  
* [Data Science-focused Docker Workflows]()  
* [Docker Containers and Databases]()  


#### Docker Container Lifecycle  
Conception:  
BUILD an Image from a Dockerfile  
Birth:  
RUN (create + start) a container  
Reproduction:  
COMMIT (persist) a container to a new image  
Sleep:  
KILL a running container  
Wake:  
START a stopped container  
Death:  
RM (delete) a stopped container  
Extinction:    
RMI a container image (delete image)  


#### Basic Docker commands  
Run a container: ```docker run <IMAGE>```  
Restart a container: ```docker restart <CONTAINER>```  
List Docker containers: ```docker ps```  
View container logs: ```docker logs <CONTAINER>```  
  

#### Read Dockerfile and hello file from subdirectories
```
mkdir -p dockerfiles context
mv Dockerfile dockerfiles && mv hello context
docker build --no-cache -t helloapp:v2 -f dockerfiles/Dockerfile context
```

#### Super Simple Docker setup     
dockerfile: 
```  
FROM pip:7.1-apache  
COPY src/ /var/www/html  
EXPOSE 80  
```  
index.php:  
```
<?php  
$welcome = "Hello World 3";  
echo $welcome;  
?>  
```  

#### dockviz - for visualizing docker containers  
[dockviz](https://github.com/justone/dockviz) - github page      

### Docker & Python  
[Dockerized development environments for Python](https://www.youtube.com/watch?v=99d0O2AitLk) - Niall Byrne  
   
### Docker Compose & Swarm   
Aggregates individual docker containers  
[Docker Compose in 12 Minutes](https://www.youtube.com/watch?v=Qw9zlE3t8Ko) - Simple example, includes flask and flask_restful api examples.   
[Docker Swarm Mode Walkthrough](https://www.youtube.com/watch?v=KC4Ad1DS8xU)   

### Data Science Workflows Using Docker Containers  
[Data Science Workflows Using Docker Containers](https://www.youtube.com/watch?v=oO8n3y23b6M) - Talk by Aly Sivji [Github](https://github.com/alysivji/talks/tree/master/data-science-workflows-using-docker-containers)  
Related: [Interactive, Web-Based Dashboards in Python](https://alysivji.github.io/reactive-dashboards-with-dash.html)   

### Articles  
[jupyter-repo2docker](https://repo2docker.readthedocs.io/en/latest/) a tool to build, run, and push Docker images from source code repositories that run via a Jupyter server  
[Docker for Data Science Without the Hassle](https://towardsdatascience.com/docker-without-the-hassle-b98447caedd8) - How to use repo2docker to automatically build Docker images     
[Creating a CI/CD pipeline with Azure Pipelines and Google Kubernetes Engine](https://cloud.google.com/solutions/creating-cicd-pipeline-vsts-kubernetes-engine) - In this tutorial, you learn how to use Azure Pipelines (previously called Visual Studio Team Services), Google Kubernetes Engine (GKE), and Container Registry to create a continuous integration/continuous deployment (CI/CD) pipeline. The tutorial uses the ASP.NET MusicStore web application, which is based on ASP.NET Core.     


#### Docker Containers  
Containers make it possible to isolate applications into small, lightweight execution environments that share the operating system kernel. Each application and its dependencies use a partitioned segment of the operating system’s resources. Typically measured in megabytes, containers use far fewer resources than virtual machines and start up almost immediately. They can be packed far more densely on the same hardware and spun up and down en masse with far less effort and overhead than VMs.  

Thus containers provide a highly efficient and highly granular mechanism for combining software components into the kinds of application and service stacks needed in a modern enterprise, and for keeping those software components updated and maintained.  

Containers decouple applications from operating systems, which means that users can have a clean and minimal Linux operating system and run everything else in one or more isolated container.  

#### Namespaces and cgroups  
Namespaces deal with resource isolation for a single process, while cgroups manage resources for a group of processes.   

#### Container Images  
Container images are specifications for which software components a given Docker container would run and how. Docker’s container image tools allow a developer to build libraries of images, compose images together into new images, and launch the apps in them on local or remote infrastructure.  

#### Container Orchestration  
Docker also makes it easier to coordinate behaviors between containers, and thus build application stacks by hitching containers together. More advanced versions of these behaviors—what’s called **container orchestration**—are offered by third-party products, such as **Kubernetes**. But Docker provides the basics.

Because containers are lightweight and impose little overhead, it’s possible to launch many more of them on a given system. But containers can also be used to scale an application across clusters of systems, and to ramp services up or down to meet spikes in demand or to conserve resources.  

#### Container Orchestration with Kubernetes   
The most enterprise-grade versions of the tools for deployment, managing, and scaling containers are provided by way of third-party projects. Chief among them is Google’s Kubernetes, a system for automating how containers are deployed and scaled, but also how they’re connected together, load-balanced, and managed. Kubernetes also provides ways to create and re-use multi-container application definitions or “Helm charts,” so that complex app stacks can be built and managed on demand.  

Docker also includes its own built-in orchestration system, **swarm mode**, which is still used for cases that are less demanding. That said, Kubernetes has become something of the default choice; in fact, Kubernetes is bundled with Docker Enterprise Edition.  

#### Libcontainer  
Although Docker was originally built atop LXC, eventually the Docker team created its own runtime, called libcontainer. Libcontainer not only provides a richer layer of services for containers, but also makes it easier for the Docker team to develop Docker container technology separately from Linux.

#### Container Portability  
Container-based apps can be moved easily from on-prem systems to cloud environments or from developers’ laptops to servers, as long as the target system supports Docker and any of the third-party tools that might be in use with it, such as Kubernetes.  

#### Docker Manifests  
Manifests allow images for multiple operating systems to be packed side-by-side in the same image. Manifests are still considered experimental, but they hint at how containers might become a cross-platform application solution as well as a cross-environment one.  

#### Microservices Model - Docker containers are NOT microservices   
Most business applications consist of several separate components organized into a stack—a web server, a database, an in-memory cache. Containers make it possible to compose these pieces into a functional unit with easily changeable parts. Each piece is provided by a different container and can be maintained, updated, swapped out, and modified independently of the others.  

This is essentially the microservices model of application design. By dividing application functionality into separate, self-contained services, the microservices model offers an antidote to slow traditional development processes and inflexible monolithic apps. Lightweight and portable containers make it easier to build and maintain microservices-based applications.  

That doesn’t mean taking a given application and sticking it into a container will automatically create a microservice. A microservices application must be built according to a microservice design pattern, whether it is deployed in containers or not.  


#### Containers and databases  
The Microservice architecture pattern significantly impacts the relationship between the application and the database. Instead of sharing a single database schema with other services, each service has its own database schema. On the one hand, this approach is at odds with the idea of an enterprise-wide data model. Also, it often results in duplication of some data. However, having a database schema per service is essential if you want to benefit from microservices, because it ensures loose coupling. Each of the services has its own database. Moreover, a service can use a type of database that is best suited to its needs, the so-called polyglot persistence architecture. [Source](https://articles.microservices.com/monolithic-vs-microservices-architecture-5c4848858f59)  

#### Articles  
[What is Docker? Docker containers explained](https://www.infoworld.com/article/3204171/docker/what-is-docker-docker-containers-explained.html) - Sept. 6, 2018  

## Jenkins  
[How to deploy code into Docker containers automatically using Jenkins](https://www.youtube.com/watch?v=iMPUUROWI84)  
  