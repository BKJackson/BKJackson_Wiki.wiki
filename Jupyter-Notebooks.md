Subpages



## ipywidgets 
[Interactive Controls in Jupyter Notebooks](https://towardsdatascience.com/interactive-controls-for-jupyter-notebooks-f5c94829aee6) - Covers ipywidgets     

#### install with pip  
```
pip install ipywidgets  
```  

#### activate widgets for Jupyter Notebooks
```
jupyter nbextension enable --py widgetsnbextension  
```  

#### use with JupyterLab  
```
jupyter labextension install @jupyter-widgets/jupyterlab-manager  
```  

#### Import the ipywidgets library  
```
import ipywidgets as widgets
from ipywidgets import interact, interact_manual  
```  

#### Applying the interact widget  
```
@interact
def show_articles_more_than(column='claps', x=5000):  
    return df.loc[df[column] > x]  
```  

