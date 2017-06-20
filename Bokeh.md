## Official Bokeh Pages  
[Bokeh Home](http://bokeh.pydata.org/)  
[Bokeh User Guide](http://bokeh.pydata.org/en/latest/docs/user_guide.html#userguide)  
[Bokeh Tutorials](http://nbviewer.jupyter.org/github/bokeh/bokeh-notebooks/blob/master/tutorial/00%20-%20intro.ipynb)  
[Bokeh Gallery](http://bokeh.pydata.org/en/latest/docs/gallery.html)  


## Bokeh Interactivity    
[Layouts, Widgets, and Interactions Tutorial](http://nbviewer.jupyter.org/github/bokeh/bokeh-notebooks/blob/master/tutorial/03%20-%20interactions.ipynb)  


## Bokeh Examples  

### Create shaded plot with datetime X-axis  (notebook version)  
    from bokeh.plotting import figure, output_notebook, show
    import numpy as np  
    import pandas as pd  
    
    output_notebook()  
    
    # Get AAPL stock timeseries data
    aapl = pd.read_csv("aapl.csv")
    aapl['Date'] = pd.to_datetime(aapl['Date'])
    X_time = aapl['Date'] 
    Y_val = aapl['Close']
    


