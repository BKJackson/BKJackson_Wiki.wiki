
### Python Applications  
[Python Application Layouts: A Reference](https://realpython.com/python-application-layouts/) - Includes simple Python CLI app, as well as Django and Flask apps      


### Python Packages (pip install)  



### Python Modules  
#### Tips for ```__init__.py``` files   
[Creating an ```__init__.py``` file](http://mikegrouchy.com/blog/2012/05/be-pythonic-__init__py.html)  


#### Packaging and importing your local python modules  
Three steps: 
```
* put the .py file in a separate folder  
* add an empty __init__.py file to the folder  
* add that folder to the Python path with sys.path.append  
```
Example usage:  
```
# add local python functions
import sys

# add the 'src' directory as one where we can import modules
src_dir = os.path.join(PROJ_ROOT, "src")
sys.path.append(src_dir)

# import my method from the source code
from features.build_features import remove_invalid_data 
```
