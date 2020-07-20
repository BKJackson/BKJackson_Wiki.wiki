### How to show an app.py file's documentation  
```
python 00-helloworld/helloworld.py show
```

### How to run an app       
```
python 00-helloworld/helloworld.py run  
```

#### Helloworld example run   
```
(py37) JSFs-MBP:metaflow-tutorials jacquelinefloyd$ python 00-helloworld/helloworld.py show
Metaflow 2.0.5 executing HelloFlow for user:jacquelinefloyd

A flow where Metaflow prints 'Hi'.

Run this flow to validate that Metaflow is installed correctly.

Step start
    This is the 'start' step. All flows must have a step named 'start' that
    is the first step in the flow.
    => hello

Step hello
    A step for metaflow to introduce itself.
    => end

Step end
    This is the 'end' step. All flows must have an 'end' step, which is the
    last step in the flow.
```