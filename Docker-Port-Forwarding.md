#### Start a Dockerized web server  
```
$ docker run --detach --publish=80:80 --name=webserver nginx  
```  
  
## Networking on Docker Desktop for Mac  
[Access host (not vm) from inside container](https://forums.docker.com/t/access-host-not-vm-from-inside-container/11747/38) - very long thread of discussions including Docker staff     
[qoomon/docker-host](https://hub.docker.com/r/qoomon/docker-host) - Docker image to forward all traffic to the docker host. See also [qoomon/docker-host github](https://github.com/qoomon/docker-host)    
[Docker-compose cheatsheet](https://github.com/qoomon/cheatsheets/blob/master/docker-compose.md)  
[Networking features in Docker Desktop for Mac](https://docs.docker.com/docker-for-mac/networking/#per-container-ip-addressing-is-not-possible) - Includes VPN Passthrough and Port Mapping    
[Networking using the host network - Docker docs](https://docs.docker.com/network/network-tutorial-host/)  

## General  
[Docker host and bridged networking](https://technology.amis.nl/2018/08/18/docker-host-and-bridged-networking-running-library-httpd-on-different-ports/) - Running library/httpd on different ports (Aug. 18, 2018)  
[Networking Docker Containers](https://codeburst.io/networking-docker-containers-c4f48339a0df) - Oct. 21, 2018, Good article! In this blog post, we will learn Docker networking concepts. Such as overlay networks, Docker swarm, embedded DNS servers, routing mesh etc.      

## Articles  
[6 Docker Basics You Should Completely Grasp When Getting Started](https://vsupalov.com/6-docker-basics/)    
By default, a container is not accessible by other containers, nor from the outside world. However, you can tell Docker to expose a container port to a port of the host machine (either the 127.0.0.1 interface or an external one).  

A common scenario for private servers, is when you want to run a web app under a subdomain. An example would be a Flask application which listens on port 5000 of the container, and Docker is told to expose it on 127.0.0.1:9010 on the server. This means only local apps can access it.  

At the same time, Nginx is installed on the host. It listens on the public port 80 for any incomming requests, and takes care of serving files or acting as a reverse proxy, based on the domain. So if a request for the domain of the app hits the server, Nginx makes sure that it is passed to 127.0.0.1:9010, and the container receives it on port 5000 and takes over from there. The containerized application does not really care about anything apart from its port 5000. It only gets the requests which are meant for it, which is a nice separation of concerns.  

## Nginx (part of F5 since May 9, 2019)  
[Installing Nginx in Mac OS X Maverick with Homebrew](https://coderwall.com/p/dgwwuq/installing-nginx-in-mac-os-x-maverick-with-homebrew)  
[Setting up a Nginx web server on macOS](https://www.sylvaindurand.org/setting-up-a-nginx-web-server-on-macos/)   


## TLS 1.0 and 1.1 Disabled Oct. 17, 2018 due to security vulnerability  
[What is TLS and why does it matter to Apple (and you)?](https://www.applemust.com/what-is-tls-and-why-does-it-matter-to-apple-and-you/) - Oct. 17, 2018  
[Impact of disabled TLS 1.0 and 1.1 connections on Mac users](https://warwick.ac.uk/services/its/servicessupport/web/sign-on/help/tls1-eol/mac/)  
[OS X El Capitan (10.11) Security updates](https://en.wikipedia.org/wiki/OS_X_El_Capitan#System_Integrity_Protection) - There were a bunch of security updates beginning in the middle of 2016     