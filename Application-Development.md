### Subpages
* [Automation and Make](https://github.com/BKJackson/BKJackson_Wiki/wiki/Make)  
* [The Three Musketeers Explained](https://github.com/BKJackson/BKJackson_Wiki/wiki/The-Three-Musketeers)  


### Continuous Integration (CI)   
Continuous integration (CI) is a process in which developers and testers collaboratively validate new code. Traditionally, developers wrote code and integrated it once a month for testing. That was inefficient—a mistake in code from four weeks ago could force the developers to revise code written one week ago. To overcome that problem, CI depends on automation to integrate and test code continuously. Scrum teams using CI commit code daily at the very least, while a majority of them commit code for every change introduced. [Source](https://www.infoworld.com/article/3113680/ci-cd/5-common-pitfalls-of-cicd-and-how-to-avoid-them.html)     

### Continuous Delivery (CD)    
Continuous delivery (CD) is the process of continuously creating releasable artifacts. Some companies release to users once or even multiple times a day, while others release the software at a slower pace for market reasons. Either way, the ability to release is tested continuously. Continuous deployment is possible thanks to cloud environments. Servers are set up such that you can deploy to production without shutting down and manually updating servers. [Source](https://www.infoworld.com/article/3113680/ci-cd/5-common-pitfalls-of-cicd-and-how-to-avoid-them.html)  

[The 3 Musketeers: How Make, Docker and Compose enable us to release many times a day](https://amaysim.engineering/the-3-musketeers-how-make-docker-and-compose-enable-us-to-release-many-times-a-day-e92ca816ef17) - Feb. 1, 2018  

### Continuous Deployment (also CD)  
Continuous deployment is the concept that every change made in the code base will be deployed almost immediately to production if the results of the pipeline are successful. This is terrifying to most organizations because rapid product changes can scare away users.  

Companies believe that if they do not practice continuous deployment, they are not doing CD. They fail to distinguish between continuous deployment and continuous delivery.  

Continuous delivery is the concept that every change to the code base goes through the pipeline up to the point of deploying to nonproduction environments. The team finds and addresses issues immediately, not later when they plan to release the code base.  

The code base is always at a quality level that is safe for release. _When_ to release the code base to production is a business decision.  

Whereas continuous deployment unsettles most organizations, continuous delivery resonates with them. Continuous delivery gives them control over product rollout, functionality, and risk factors. There is time for alpha testing, for beta customers, for early adopters, and so on.  


### Continuous Integration and Continuous Delivery (CI/CD)  
Thus, CI/CD is a process for continuous development, testing, and delivery of new code. Some companies like Facebook and Netflix use CI/CD to complete 10 or more releases per week. Other companies struggle to hit that pace because they succumb to one or more of five pitfalls:  
[5 common pitfalls of CI/CD—and how to avoid them](https://www.infoworld.com/article/3113680/ci-cd/5-common-pitfalls-of-cicd-and-how-to-avoid-them.html) - Mar. 28, 2018  

#### CI/CD pitfalls 
1. Automating the wrong processes first  
2. Confusing continuous deployment for continuous delivery  
3. Lack of meaningful dashboards and metrics   
4. Lack of coordination between continuous integration and continuous delivery   
5. Balancing the frequency of running continuous integration jobs and resource utilization   
 
Companies like Netflix can complete integration, testing, and delivery in a matter of two to three hours. They established a system that passes code from hand to hand without indecision and discussion.  

### Does this need to be automated now? - The Automation Checklist  
When you ask, “Does this need to be automated now?” run through the following checklist:  
1. How frequently is the process or scenario repeated?  
2. How long is the process?  
3. What people and resource dependencies are involved in the process? Are they causing delays in CI/CD?  
4. Is the process error-prone if it is not automated?  
5. What is the urgency in getting the process automated?  

Using this checklist, you can prioritize the steps in a CI/CD implementation. First and foremost, automate the process for compiling code. Ideally, you will integrate code multiple times per day (1). Manually, the process takes a few minutes to a couple of hours (2). That stalls output until the compiler finishes the task (3). It is also susceptible to human error (4), and because CI/CD is a pipe dream without automated integration, this is urgent (5). [Source](https://www.infoworld.com/article/3113680/ci-cd/5-common-pitfalls-of-cicd-and-how-to-avoid-them.html)   


### [The Twelve-Factor App](https://12factor.net) - Notes    
  
In the modern era, software is commonly delivered as a service: called web apps, or software-as-a-service. The twelve-factor app is a methodology for building software-as-a-service apps that:  

* Use declarative formats for setup automation, to minimize time and cost for new developers joining the project;  
* Have a clean contract with the underlying operating system, offering maximum portability between execution environments;  
* Are suitable for deployment on modern cloud platforms, obviating the need for servers and systems administration;  
* Minimize divergence between development and production, enabling continuous deployment for maximum agility;  
* And can scale up without significant changes to tooling, architecture, or development practices.  

The twelve-factor methodology can be applied to apps written in any programming language, and which use any combination of backing services (database, queue, memory cache, etc).  


#### [I. Codebase](https://12factor.net/codebase) - One codebase tracked in revision control, many deploys  
A codebase is any single repo, or any set of repos who share a root commit (in a decentralized revision control system like Git).  

There is always a one-to-one correlation between the codebase and the app:  

* **If there are multiple codebases, it’s not an app – it’s a distributed system.** Each component in a distributed system is an app, and each can individually comply with twelve-factor.  
* **Multiple apps sharing the same code is a violation of twelve-factor.** The solution here is to factor shared code into libraries which can be included through the dependency manager.  

**There is only one codebase per app, but there will be many deploys of the app.** A _deploy_ is a running instance of the app. This is typically a production site, and one or more staging sites. Additionally, every developer has a copy of the app running in their local development environment, each of which also qualifies as a deploy.  

**The codebase is the same across all deploys, although different versions may be active in each deploy.** For example, a developer has some commits not yet deployed to staging; staging has some commits not yet deployed to production. But they all share the same codebase, thus making them identifiable as different deploys of the same app.  

#### [II. Dependencies](https://12factor.net/dependencies) - Explicitly declare and isolate dependencies  
**A twelve-factor app never relies on implicit existence of system-wide packages.** It declares all dependencies, completely and exactly, via a dependency declaration manifest. Furthermore, it uses a dependency isolation tool during execution to ensure that no implicit dependencies “leak in” from the surrounding system. The full and explicit dependency specification is applied uniformly to both production and development.

#### [III. Config](https://12factor.net/config) - Store config in the environment
An app’s _config_ is everything that is likely to vary between deploys (staging, production, developer environments, etc).  

Apps sometimes store config as constants in the code. This is a violation of twelve-factor, which requires strict separation of config from code. Config varies substantially across deploys, code does not.

The twelve-factor app stores config in environment variables (often shortened to env vars or env). Env vars are easy to change between deploys without changing any code.  

#### [IV. Backing services](https://12factor.net/backing-services) - Treat backing services as attached resources  
A _backing service_ is any service the app consumes over the network as part of its normal operation. Examples include datastores (such as MySQL or CouchDB), messaging/queueing systems (such as RabbitMQ or Beanstalkd), SMTP services for outbound email (such as Postfix), and caching systems (such as Memcached).  

**The code for a twelve-factor app makes no distinction between local and third party services.** To the app, both are attached resources, accessed via a URL or other locator/credentials stored in the config.   

Resources can be attached to and detached from deploys at will. For example, if the app’s database is misbehaving due to a hardware issue, the app’s administrator might spin up a new database server restored from a recent backup. The current production database could be detached, and the new database attached – all without any code changes.  

#### [V. Build, release, run](https://12factor.net/build-release-run) - Strictly separate build and run stages  
A codebase is transformed into a (non-development) deploy through three stages:  
1. The **build stage** is a transform which converts a code repo into an executable bundle known as a build. Using a version of the code at a commit specified by the deployment process, the build stage fetches vendors dependencies and compiles binaries and assets.  
2. The **release stage** takes the build produced by the build stage and combines it with the deploy’s current config. The resulting release contains both the build and the config and is ready for immediate execution in the execution environment.  
3. The **run stage** (also known as “runtime”) runs the app in the execution environment, by launching some set of the app’s processes against a selected release.  

#### [VI. Processes](https://12factor.net/processes) - Execute the app as one or more stateless processes  
The app is executed in the execution environment as one or more processes.  

**Twelve-factor processes are stateless and share-nothing.** Any data that needs to persist must be stored in a stateful backing service, typically a database.  

The memory space or filesystem of the process can be used as a brief, single-transaction cache. For example, downloading a large file, operating on it, and storing the results of the operation in the database. The twelve-factor app never assumes that anything cached in memory or on disk will be available on a future request or job – with many processes of each type running, chances are high that a future request will be served by a different process. Even when running only one process, a restart (triggered by code deploy, config change, or the execution environment relocating the process to a different physical location) will usually wipe out all local (e.g., memory and filesystem) state.  
 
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