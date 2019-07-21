

#### Clear output of notebook from the command line  
Clear current notebook:  
```
jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace Notebook.ipynb  
```  
Clear other output notebook called NotebookNoOut.ipynb:  
```  
jupyter nbconvert --ClearOutputPreprocessor.enabled=True \
  --to notebook --output=NotebookNoOut Notebook.ipynb
```   

#### Create default nbconvert config file  
```
jupyter nbconvert --generate-config
```

### Tutorials & Videos   
[Jupyter Notebooks and Production Data Science Workflows](https://www.youtube.com/watch?v=gM1XMu3BOps)  

### JupyterHub   
With [JupyterHub](https://github.com/jupyterhub/jupyterhub) you can create a multi-user Hub which spawns, manages, and proxies multiple instances of the single-user Jupyter notebook server.  
  
Project Jupyter created JupyterHub to support many users. The Hub can offer notebook servers to a class of students, a corporate data science workgroup, a scientific research project, or a high performance computing group.  

A starter [docker image for JupyterHub](https://hub.docker.com/r/jupyterhub/jupyterhub/) gives a baseline deployment of JupyterHub using Docker. [ref](https://github.com/jupyterhub/jupyterhub)  

JupyterHub also provides a REST API for administration of the Hub and its users.   

### Snippets  

### Papermill [readme link](https://github.com/nteract/papermill)   
#### Execute Papermill via the Python API   
```
import papermill as pm

pm.execute_notebook(
   'path/to/input.ipynb',
   'path/to/output.ipynb',
   parameters = dict(alpha=0.6, ratio=0.1)
)
```

#### Execute Papermill via CLI   
```
papermill local/input.ipynb s3://bkt/output.ipynb -p alpha 0.6 -p l1_ratio 0.1
```

#### Read parameter files from a YAML file with -f  
```
papermill local/input.ipynb s3://bkt/output.ipynb -f parameters.yaml
``` 

#### Tracking notebook cell timing with Papermill

```
https://papermill.readthedocs.io/en/latest/extending-entry-points.html#ensuring-your-engine-is-found-by-papermill  
```


### jupyter nbconvert commands  
#### Running notebooks from the command line  

    $ jupyter nbconvert --to notebook --inplace --execute mynotebook.ipynb  

General format (options: LaTeX, PDF, executable script, notebook, and others)

    $ jupyter nbconvert --to FORMAT notebook.ipynb  

    $ jupyter nbconvert --to script mynotebook.ipynb   


Default output format is HTML  

    $ jupyter nbconvert notebook.ipynb  


#### Reading a README.md file  
From a new, blank notebook, paste this in the first cell:  
``` 
from IPython.display import display, Markdown

with open('README.md', 'r') as fh:
    content = fh.read()

display(Markdown(content))
```

#### Post-Save Hooks [source](http://www.svds.com/jupyter-notebook-best-practices-for-data-science/)   
Creating the .py and .html files can be done simply and painlessly by editing the config file:
```
~/.ipython/profile_nbserver/ipython_notebook_config.py
```
and adding the following code:   
```
### If you want to auto-save .html and .py versions of your notebook:
# modified from: https://github.com/ipython/ipython/issues/8009
import os
from subprocess import check_call

def post_save(model, os_path, contents_manager):
    """post-save hook for converting notebooks to .py scripts"""
    if model['type'] != 'notebook':
        return # only do this for notebooks
    d, fname = os.path.split(os_path)
    check_call(['ipython', 'nbconvert', '--to', 'script', fname], cwd=d)
    check_call(['ipython', 'nbconvert', '--to', 'html', fname], cwd=d)

c.FileContentsManager.post_save_hook = post_save
```   
Now every save to a notebook updates identically-named .py and .html files. Add these in your commits and pull-requests, and you will gain the benefits from each of these file formats.   



#### Jupyter Runner for multiple parameters and multiple sets of parameters ([docs](https://pythonhosted.org/jupyter_runner/))      
Notebook execution can happen in parallel with a fixed number of workers.  
Note: Only compatible with Python 3.5.  

```
pip install jupyter-runner

jupyter-run notebookA.ipynb notebookB.ipynb  

ENV_VAR=xxx jupyter-run notebook.ipynb
```

### Jupyter Docker Stack  
[Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/en/latest/index.html) - Official docs - Jupyter Docker Stacks are a set of ready-to-run Docker images containing Jupyter applications and interactive computing tools.     
[Jupyter Data Science Stack + Docker in under 15 minutes](https://towardsdatascience.com/jupyter-data-science-stack-docker-in-under-15-minutes-19d8f822bd45)  


### Databricks and Jupyter Notebooks  
[Databricks notebook deployment template](https://github.com/BKJackson/databricks-notebook-deployment-template)   


### Articles   
* [Profiling and Timing Code](https://jakevdp.github.io/PythonDataScienceHandbook/01.07-timing-and-profiling.html)  
* [Boost Your Jupyter Notebook Productivity](https://towardsdatascience.com/jupyter-notebook-hints-1f26b08429ad)  
* [Favorite iPython Notebook Tricks](https://www.quora.com/What-are-your-favorite-tricks-for-IPython-Notebook) 
* [Version Control for Jupyter Notebook](https://towardsdatascience.com/version-control-for-jupyter-notebook-3e6cef13392d)  
* [Jupyter Notebook Best Practices for Data Science](https://www.svds.com/jupyter-notebook-best-practices-for-data-science/)    
* [Power-Ups for Jupyter Notebooks](https://towardsdatascience.com/power-ups-for-jupyter-notebooks-ebfa6e5e57a)  
* [Jupyter Notebook Best Practices](https://towardsdatascience.com/jupyter-notebook-best-practices-f430a6ba8c69) - D. Haitz, 3/27/2019     

### Examples  
* [A gallery of interesting Jupyter notebooks](https://github.com/jupyter/jupyter/wiki/A-gallery-of-interesting-Jupyter-Notebooks#signal-processing)    


#### Publishing Python Notebooks   
[Making Publication Ready Python Notebooks](http://blog.juliusschulz.de/blog/ultimate-ipython-notebook)  
[Hacking my way to a Jupyter notebook powered blog](https://nipunbatra.github.io/blog/2017/Jupyter-powered-blog.html)  


#### Netflix Notebook Pipeline   
[Netflix Tech Blog](https://medium.com/netflix-techblog)   
[Part 1: Notebook Innovation at Netflix](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233)  
[Part 2: Scheduling Notebooks at Netflix](https://medium.com/netflix-techblog/scheduling-notebooks-348e6c14cfd6)      
[Scaling Time Series Data Storage — Part II](https://medium.com/netflix-techblog/scaling-time-series-data-storage-part-ii-d67939655586)  
[The Evolution of Container Usage at Netflix](https://medium.com/netflix-techblog/the-evolution-of-container-usage-at-netflix-3abfc096781b)  
[Netflix Conductor: A microservices orchestrator](https://medium.com/netflix-techblog/netflix-conductor-a-microservices-orchestrator-2e8d4771bf40)    
[Meson: Workflow Orchestration for Netflix Recommendations](https://medium.com/netflix-techblog/meson-workflow-orchestration-for-netflix-recommendations-fc932625c1d9)  


#### Force jupyter to reload modules   

    %load_ext autoreload  
    %autoreload 2      

#### Two steps for using notebooks effectively  
Since notebooks are challenging objects for source control (e.g., diffs of the json are often not human-readable and merging is near impossible), we recommended not collaborating directly with others on Jupyter notebooks. There are two steps we recommend for using notebooks effectively:  

1. Follow a naming convention that shows the owner and the order the analysis was done in. We use the format <step>-<ghuser>-<description>.ipynb (e.g., 0.3-bull-visualize-distributions.ipynb).  

2. Refactor the good parts. Don't write code to do the same task in multiple notebooks. If it's a data preprocessing task, put it in the pipeline at src/data/make_dataset.py and load data from data/interim. If it's useful utility code, refactor it to src.  

[Source: Cookiecutter Data Science](http://drivendata.github.io/cookiecutter-data-science/)   

#### Guiding Principles for Notebook Development  
At Netflix we’ve adopted notebooks as an integration tool, not as a library replacement.  

What this means is that we’re not using notebooks as code libraries and consequently aren’t pressing for unit level tests on our notebooks, as those should be encapsulated by the underlying libraries. Instead, we promote guiding principles for notebook development:  

* **Low Branching Factor**: Keep your notebooks fairly linear. If you have many conditionals or potential execution paths, it becomes hard to ensure end-to-end tests are covering the desired use cases well.  

* **Library Functions in Libraries**: If you do end up with complex functions which you might reuse or refactor independently, these are good candidates for a coding library rather than in a notebook. Providing your notebooks in git repositories means you can position shared unit-tested code in that same repository as your notebooks, rather than trying to unit test complex notebooks.  

* **Short and Simple is Better**: A notebook which generates lots of useful outputs and visuals with a few simple cells is better than a ten page manual. This makes your notebooks more shareable, understandable, and maintainable.  


#### Most Common Ways of Using Notebooks at Netflix    
* **Data access**  
"From our users’ perspective, notebooks offer a convenient interface for iteratively running code, exploring output, and visualizing data — all from a single cloud-based development environment. We also maintain a Python library that consolidates access to platform APIs. This means users have programmatic access to virtually the entire platform from within a notebook. Because of this combination of versatility, power, and ease of use, we’ve seen rapid organic adoption for all user types across our entire platform."  [Source](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233)
* **Notebook templates**  
"A parameterized notebook is exactly what it sounds like: a notebook which allows you to specify parameters in your code and accept input values at runtime. This provides an excellent mechanism for users to define notebooks as reusable templates."  
* **Scheduling notebooks**  
"Many users construct an entire workflow in a notebook, only to have to copy/paste it into separate files for scheduling when they’re ready to deploy it. By treating notebooks as a logical workflow, we can easily schedule it the same as any other workflow."   
"We can schedule other types of work through notebooks, too. When a Spark or Presto job executes from the scheduler, the source code is injected into a newly-created notebook and executed. That notebook then becomes an immutable historical record, containing all related artifacts — including source code, parameters, runtime config, execution logs, error messages, and so on. When troubleshooting failures, this offers a quick entry point for investigation, as all relevant information is colocated and the notebook can be launched for interactive debugging."  

#### Papermill - a tool for parameterizing, executing, and analyzing Jupyter Notebooks   
[Papermill lets you](https://github.com/nteract/papermill):  
* parameterize notebooks  
* execute and collect metrics across the notebooks  
* summarize collections of notebooks  

Since Papermill controls its own runtime processes, we don’t need any notebook server or other infrastructure to execute against notebook kernels. This eliminates some of the complexities that come with hosted notebook services as we’re executing in a simpler context.  

With Papermill we can compute runtime parameters and inject them into a notebook, run the notebook, and store the outcomes to our data warehouse. This architecture decouples parameterized notebooks from scheduling, providing flexibility in choosing a scheduler. Thus just about any cron string and/or event consuming tool can enable running the work we’ve setup so far.  

#### Scheduling a notebook with Papermill   
Example
```
papermill s3://etlbucket/jobs/templates/vid_agg.ipynb s3://etlbucket/jobs/outputs/${timestamp}_vid_agg_fr.ipynb -p region_code fr
```
[Source](https://medium.com/netflix-techblog/scheduling-notebooks-348e6c14cfd6)  


### Scheduling Notebooks on the Cloud  
#### How Netflix does it   
When the user schedules a notebook, the scheduler copies the user’s notebook from Amazon EFS to a common directory on Amazon S3. The notebook on S3 becomes the source of truth for the scheduler, or _source notebook_.  

Each time the scheduler runs a notebook, it instantiates a new notebook from the source notebook. This new notebook is what actually executes and becomes an immutable record of that execution, containing the code, output, and logs from each cell. We refer to this as the _output notebook_.  

#### Containerization and Notebooks  
Netflix employs a highly-scalable containerized architecture on AWS. All jobs on the Data Platform run on containers — including queries, pipelines, and notebooks. Naturally, we wanted to abstract away as much of this complexity as possible.  

A container is provisioned when a user launches a notebook server. We provide reasonable defaults for container resources, which works for ~87.3% of execution patterns. When that’s not enough, users can request more resources using a simple interface.  

We also provide a unified execution environment with a prepared container image. The image has common libraries and an array of default kernels preinstalled. Not everything in the image is static — our kernels pull the most recent versions of Spark and the latest cluster configurations for our platform. This reduces the friction and setup time for new notebooks and generally keeps us to a single execution environment.  

Under the hood we’re managing the orchestration and environments with Titus, our Docker container management service. We further wrap that service by managing the user’s particular server configuration and image. The image also includes user security groups and roles, as well as common environment variables for identity within included libraries. This means our users can spend less time on infrastructure and more time on data.  

#### Commuter for Notebook Collaboration at Netflix    
Collaboration is fundamental to how we work at Netflix. It came as no surprise then when users started sharing notebook URLs. As this practice grew, we ran into frequent problems with accidental overwrites caused by multiple people concurrently accessing the same notebook . Our users wanted a way to share their active notebook in a read-only state. This led to the creation of [Commuter](https://github.com/nteract/commuter). Behind the scenes, Commuter surfaces the Jupyter APIs for /files and /api/contents to list directories, view file contents, and access file metadata. This means users can safely view notebooks without affecting production jobs or live-running notebooks.  

#### Versioning tools for Notebooks  
[Jupyter nbdime](https://github.com/jupyter/nbdime) - Tools for diffing and merging of Jupyter notebooks  