* [Bokeh Page](https://github.com/BKJackson/BKJackson_Wiki/wiki/Bokeh)  

### HoloViz  
[HoloViz Overview Talk](http://holoviz.org/talks/index.html) - Overview of HoloViz, interact with your data at every step in your workflow, including deployment. Includes Panel, HoloViews, GeoViews, Bokeh, Datashader, and Param      
[HoloViz Tutorial](http://holoviz.org/tutorial/index.html)  
[Renewable Power Forecast Generation with Dask & Visualization with Bokeh](https://www.youtube.com/watch?v=tYGcicSruck&list=PLYx7XA2nY5GcDQblpQ_M1V3PQPoLWiDAC&index=89&pbjreload=10) - SciPy2019    


### ipyleaflet  
A Jupyter / Leaflet bridge enabling interactive maps in the Jupyter notebook.  
[ipyleaflet github](https://github.com/jupyter-widgets/ipyleaflet)

### Matplotlib

    import matplotlib.pyplot as plt  


#### Matplotlib for viewing raster images  

    # View grayscale raster image   
    plt.imshow(image, cmap=plt.cm.gray_r)  
    

#### Matplotlib plus Pandas scatterplot  

    import pandas  
    from pandas.tools.plotting import scatter_matrix  
    colnames = ['col1', 'col2', 'col3']
    data = pandas.read_csv(filename, names=names)
    scatter_matrix(data)
    plt.show()  

### Matplotlib colormaps
[Colormap Normalization](https://matplotlib.org/users/colormapnorms.html)  
[Defining the midpoint of a colormap in matplotlib](https://stackoverflow.com/questions/7404116/defining-the-midpoint-of-a-colormap-in-matplotlib)  

#### Articles   
[(Way more than) 10 Plotting Libraries](http://www.xavierdupre.fr/app/jupytalk/helpsphinx/notebooks/10_plotting_libraries) Xavier Dupre. Includes python notebook, matplotlib, network maps/plots, ete3 for trees, reportlab for PDF, ggplot, missingno for missing values, bokeh for interactivity, plotly, mpdl3, Azure ML studio, how to wrap a javascript library.  
[Creative tips and tricks for Matplotlib with examples] (http://www.labri.fr/perso/nrougier/teaching/matplotlib/matplotlib.html) By N. Rougier.  
