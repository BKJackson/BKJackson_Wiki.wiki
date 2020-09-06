#### Animated graph with matplotlib  
```
    import numpy as np
    import matplotlib.pyplot as plt
    from IPython import display
    import time

    x = np.arange(0,100)
    y = np.sin(x)
    plt.figure()

    for i in np.arange(len(x)):
        plt.plot(x[0:i],y[0:i])
        display.clear_output(wait=True)
        display.display(plt.gcf())
        time.sleep(0.1)    
```

#### Matplotlib examples with code  
[Matplotlib Cheatsheet](https://nbviewer.jupyter.org/urls/gist.githubusercontent.com/Jwink3101/e6b57eba3beca4b05ec146d9e38fc839/raw/f486ca3dcad44c33fc4e7ddedc1f83b82c02b492/Matplotlib_Cheatsheet)  


#### Software
[VTK - The Vizualization Toolkit](http://www.vtk.org) Open source, freely available library written in C++ with several interpretation layers, including Python, Java, and Tcl/Tk. But you have to buy the [books](http://www.kitware.com/products/books.php) to learn how to use it. :(   


#### Academic Papers
[Timelines Revisited: A Design Space and Considerations for Expressive Storytelling](https://timelinesrevisited.github.io/#paper) Matthew Brehmer et al., 2016.  


#### Courses
[Information Visualization Fall 2015-2016](http://www.cs.ubc.ca/~tmm/courses/547-15/) Tamara Munzner, UBC.  
[Intro to Computer Graphics](http://www.ugrad.cs.ubc.ca/~cs314/Vjan2016/) Tamara Munzner.  
[CS838: Computer Graphics Rendering](http://pages.cs.wisc.edu/~schenney/courses/cs838-f2000/cs838.html) Stephen Chenney, WISC. Includes Monte Carlo methods for ray tracing.  
[CS838 Topic 5: Rendering Large Models in real time](http://pages.cs.wisc.edu/~schenney/courses/cs838-f2000/large-models/large-models.html) Stephen Chenney, WISC.      
[CSE169: Computer Animation](http://graphics.ucsd.edu/courses/cse169_w14/) Steve Rotenberg, UCSD.      
    
#### Research Labs
[Computer Graphics Lab at UCSD](http://graphics.ucsd.edu)     
[InfoVis Group at UBC](http://www.cs.ubc.ca/group/infovis/) UBC Computer Science.  
[Visualization Design Lab at U. Utah](http://vdl.sci.utah.edu) Part of the Scientific Computing and Imaging Institute      