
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

#### Libcontainer  
Although Docker was originally built atop LXC, eventually the Docker team created its own runtime, called libcontainer. Libcontainer not only provides a richer layer of services for containers, but also makes it easier for the Docker team to develop Docker container technology separately from Linux.

#### Container Portability  
Container-based apps can be moved easily from on-prem systems to cloud environments or from developers’ laptops to servers, as long as the target system supports Docker and any of the third-party tools that might be in use with it, such as Kubernetes.  

#### Docker Manifests  
Manifests allow images for multiple operating systems to be packed side-by-side in the same image. Manifests are still considered experimental, but they hint at how containers might become a cross-platform application solution as well as a cross-environment one.  


#### Articles  
[What is Docker? Docker containers explained](https://www.infoworld.com/article/3204171/docker/what-is-docker-docker-containers-explained.html) - Sept. 6, 2018  
  