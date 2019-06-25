
### Docker Swarm Overview        
The underlying logic of Docker swarm mode is a general purpose scheduler and orchestrator. - From [How services work](https://docs.docker.com/engine/swarm/how-swarm-mode-works/services/)  
To deploy an application image when Docker Engine is in swarm mode, you create a service. Frequently a service is the image for a microservice within the context of some larger application. Examples of services might include an HTTP server, a database, or any other type of executable program that you wish to run in a distributed environment. Covers tasks and scheduling.  

[Docker Swarm Mode Walkthrough](https://www.youtube.com/watch?v=KC4Ad1DS8xU)  
[Create Cluster using docker swarm](https://medium.com/tech-tajawal/create-cluster-using-docker-swarm-94d7b2a10c43) - In only two minutes.  
[Kubernetes vs Docker Swarm. Who’s the bigger and better?](https://medium.com/faun/kubernetes-vs-docker-swarm-whos-the-bigger-and-better-53bbe76b9d11) - Feb 1, 2019  

### Docker swarm nodes  
[How nodes work in swarm mode](https://docs.docker.com/engine/swarm/how-swarm-mode-works/nodes/)  

#### Manager nodes:  
Manager nodes handle cluster management tasks.   

#### Worker nodes:   
Worker nodes are also instances of Docker Engine whose sole purpose is to execute containers.   

#### Articles  
[Create Cluster using docker swarm](https://medium.com/tech-tajawal/create-cluster-using-docker-swarm-94d7b2a10c43) - July 29, 2018 