### Subpages
* [Automation and Make](https://github.com/BKJackson/BKJackson_Wiki/wiki/Make)  



[The Twelve-Factor App](https://12factor.net)  

#### [Port binding](https://12factor.net/port-binding) - Export services via port binding  
In a local development environment, the developer visits a service URL like http://localhost:5000/ to access the service exported by their app. In deployment, a routing layer handles routing requests from a public-facing hostname to the port-bound web processes.  

Note also that the port-binding approach means that one app can become the backing service for another app, by providing the URL to the backing app as a resource handle in the config for the consuming app.
