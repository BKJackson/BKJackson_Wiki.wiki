

#### Articles  
[What is Kubernetes? Container orchestration explained](https://www.infoworld.com/article/3268073/kubernetes/what-is-kubernetes-container-orchestration-explained.html) - How the Kubernetes open source project from Google makes containerized applications astonishingly easy to deploy, scale, and manage (Apr. 4, 2018)   

#### On the Need for Container Orchestration  
Containers are so lightweight and flexible, they have given rise to new application architectures. The new approach is to package the different services that constitute an application into separate containers, and to deploy those containers across a cluster of physical or virtual machines. This gives rise to the need for **container orchestration—a tool that automates the deployment, management, scaling, networking, and availability of container-based applications.**  

#### What Kubernetes does for containers  
It provides high-level abstractions for managing groups of containers that allow Kubernetes users to focus on how they want applications to run, rather than worrying about specific implementation details. The behaviors they need are decoupled from the components that provide them.  

Here are some of the tasks Kubernetes is designed to automate and simplify:  
* **Deploy multi-container applications.**  E.g., a database, a web front end, and a caching server.  
Kubernetes reduces the amount of work needed to implement such applications. You tell Kubernetes how to compose an app out of a set of containers, and Kubernetes handles the nitty-gritty of rolling them out, keeping them running, and keeping the components in sync with each other.  

* **Scale containerized apps.**  
Apps need to be able to ramp up and down to suit demand, to balance incoming load, and make better use of physical resources. Kubernetes has provisions for doing all these things, and for doing them in an automated, hands-off way.  

* **Roll out new versions of apps without downtime.**  
Part of the appeal of a container-based application development workflow is to enable continuous integration and delivery. Kubernetes has mechanisms for allowing graceful updates to new versions of container images, including rollbacks if something goes awry.  

* **Provide networking, service discovery, and storage.**   
Kubernetes handles many other fiddly details of container-based apps. Getting containers to talk to each other, handling service discovery, and providing persistent storage to containers from various providers (e.g., Amazon’s EBS) are all handled through Kubernetes and its APIs.  

* **Do all this in most any environment.**    
Kubernetes isn’t tied to a specific cloud environment or technology. It can run wherever there is support for containers, which means public clouds, private stacks, virtual and physical hardware, and a single developer’s laptop are all places for Kubernetes to play. Kubernetes clusters can also run on any mix of the above. This even includes mixes of Windows and Linux systems.  

