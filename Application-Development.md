### Subpages
* [Automation and Make](https://github.com/BKJackson/BKJackson_Wiki/wiki/Make)  



### [The Twelve-Factor App](https://12factor.net) - Notes    
  
#### [I. Codebase](https://12factor.net/codebase) - One codebase tracked in revision control, many deploys  
A codebase is any single repo, or any set of repos who share a root commit (in a decentralized revision control system like Git).  

There is always a one-to-one correlation between the codebase and the app:  

* **If there are multiple codebases, it’s not an app – it’s a distributed system.** Each component in a distributed system is an app, and each can individually comply with twelve-factor.  
* **Multiple apps sharing the same code is a violation of twelve-factor.** The solution here is to factor shared code into libraries which can be included through the dependency manager.  

There is only one codebase per app, but there will be many deploys of the app. A _deploy_ is a running instance of the app. This is typically a production site, and one or more staging sites. Additionally, every developer has a copy of the app running in their local development environment, each of which also qualifies as a deploy.  

The codebase is the same across all deploys, although different versions may be active in each deploy. For example, a developer has some commits not yet deployed to staging; staging has some commits not yet deployed to production. But they all share the same codebase, thus making them identifiable as different deploys of the same app.  

#### [VII. Port binding](https://12factor.net/port-binding) - Export services via port binding  
In a local development environment, the developer visits a service URL like http://localhost:5000/ to access the service exported by their app. In deployment, a routing layer handles routing requests from a public-facing hostname to the port-bound web processes.  

Note also that the port-binding approach means that one app can become the backing service for another app, by providing the URL to the backing app as a resource handle in the config for the consuming app.

#### [VIII. Concurrency](https://12factor.net/concurrency) - Scale out via the process model  
In the twelve-factor app, processes are a first class citizen. Processes in the twelve-factor app take strong cues from the [unix process model](https://adam.herokuapp.com/past/2011/5/9/applying_the_unix_process_model_to_web_apps/) for running service daemons. Using this model, the developer can architect their app to handle diverse workloads by assigning each type of work to a *process type*. For example, HTTP requests may be handled by a *web process*, and long-running background tasks handled by a *worker process*.  

The process model truly shines when it comes time to scale out. The share-nothing, horizontally partitionable nature of twelve-factor app processes means that adding more concurrency is a simple and reliable operation. The array of process types and number of processes of each type is known as the *process formation*.  

Twelve-factor app processes should never daemonize or write PID files. Instead, rely on the operating system’s process manager (such as systemd, a distributed process manager on a cloud platform, or a tool like Foreman in development) to manage output streams, respond to crashed processes, and handle user-initiated restarts and shutdowns.  

#### [IX. Disposability](https://12factor.net/disposability) - Maximize robustness with fast startup and graceful shutdown   
The twelve-factor app’s processes are disposable, meaning they can be started or stopped at a moment’s notice. This facilitates fast elastic scaling, rapid deployment of code or config changes, and robustness of production deploys.  

Processes should also be robust against sudden death, in the case of a failure in the underlying hardware. While this is a much less common occurrence than a graceful shutdown with SIGTERM, it can still happen. A recommended approach is use of a robust queueing backend, such as Beanstalkd, that returns jobs to the queue when clients disconnect or time out. Either way, a twelve-factor app is architected to handle unexpected, non-graceful terminations. Crash-only design takes this concept to its logical conclusion.  

#### [X. Dev/prod parity](https://12factor.net/dev-prod-parity) - Keep development, staging, and production as similar as possible (across time, personnel, and tools)  
The twelve-factor app is designed for continuous deployment by keeping the gap between development and production small.  

* **Make the time gap small**: a developer may write code and have it deployed hours or even just minutes later.  
* **Make the personnel gap small**: developers who wrote code are closely involved in deploying it and watching its behavior in production.  
* **Make the tools gap small**: keep development and production as similar as possible.  

**The twelve-factor developer resists the urge to use different backing services between development and production**, even when adapters theoretically abstract away any differences in backing services. Differences between backing services mean that **tiny incompatibilities crop up**, causing code that worked and passed tests in development or staging to fail in production. These types of errors create friction that disincentivizes continuous deployment. The cost of this friction and the subsequent dampening of continuous deployment is extremely high when considered in aggregate over the lifetime of an application.  

#### [XI. Logs](https://12factor.net/logs) - Treat logs as event streams  
Logs provide visibility into the behavior of a running app. In server-based environments they are commonly written to a file on disk (a “logfile”); but this is only an output format.  

**A twelve-factor app never concerns itself with routing or storage of its output stream.** It should not attempt to write to or manage logfiles. **Instead, each running process writes its event stream, unbuffered, to `stdout`.** During local development, the developer will view this stream in the foreground of their terminal to observe the app’s behavior.  

#### [XII. Admin processes](https://12factor.net/admin-processes) - Run admin/management tasks as one-off processes  
The process formation is the array of processes that are used to do the app’s regular business (such as handling web requests) as it runs. Separately, developers will often wish to do one-off administrative or maintenance tasks for the app.  
One-off admin processes should be run in an identical environment as the regular long-running processes of the app. They run against a release, using the same codebase and config as any process run against that release. Admin code must ship with application code to avoid synchronization issues.  

