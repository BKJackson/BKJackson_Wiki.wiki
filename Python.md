#### Python Subpages
* [Conda and Anaconda](https://github.com/BKJackson/BKJackson_Wiki/wiki/Conda-and-Anaconda)  
* [Python for Data Analysis](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-for-Data-Analysis)  
* [Python Web Development](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-Tools-for-the-Web)  
* [Python, NLP, and Working with Text](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python,-NLP,-and-Working-with-Text)
* [Python and Data Visualization](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-and-Data-Visualization)  
* [Python Interfaces to Other Languages](https://www-uxsup.csx.cam.ac.uk/courses/moved.PythonFortran/f2py.pdf) (e.g., Fortran, C/C++)  
* [Optimizing Python for Speed & Memory](https://github.com/BKJackson/BKJackson_Wiki/wiki/Optimizing-Python)    
* [Optimizing Jupyter Notebooks](https://github.com/BKJackson/BKJackson_Wiki/wiki/Optimizing-Jupyter-Notebooks)  
* [Productionizing Jupyter Notebooks]()   
* [Sending Email with Python](https://github.com/BKJackson/BKJackson_Wiki/wiki/Sending-Email-with-Python)  
* [Python and Databases](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-and-Databases)   
* [Python and Fortran](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-and-Fortran)  
* [Python Unit Testing Tools](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-Testing-Tools)  
* [Python Application Layouts and Packaging](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-Application-Layouts-and-Packaging)  


#### Setting and getting environment variables  
Use the dotenv package, which allows you to easily store these variables in a file that is not in source control (as long as you keep the line .env in your .gitignore file!). You can then reference these variables as environment variables in your application with   
```os.environ.get('VARIABLE_NAME')```.  
View .env with  
```print(open(os.path.join(PROJ_ROOT, '.env')).read())```  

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

#### Accessing Documentation for Python Functions  
```
help(pickle.dump)    
```  
The ? only works in ipython, not python3:  
```
pickle.dump?  
```
To view the source code use ??. Does not work with builtin functions or methods, generally because the object is implemented in a language other than Python, such as C.
```
somefunction??
```

#### Lambda functions  
```
id = lambda nmodes, t: int((nmodes * t[0]) + t[1])  

$id(nmodes, t)  
```

#### Broadcasting  
```
a = np.random.rand(10000, 1000)
b = np.arange(10000)

c = a + b

timeit -n 10 c = a + np.tile(b.reshape((-1, 1)), (1, 1000))

timeit -n 10 c = a + b.reshape((-1, 1))

array_equal(a + np.tile(b.reshape((-1, 1)), (1, 1000)), a + b.reshape((-1, 1)))

```

#### Fancy indexing with np.take  
```
b = np.take(a, ind, axis=0)  
```

#### Compress for boolean indexing   
```
b = np.compress(ind, a, axis=0)
```

#### Formatting print strings and passing variables     
```
print("Spaces %d. tabs %d. lines %d" % (spaces, tabs, lines))  
  
msg = "{0} loves {1}.".format(name, language)  
  
d = datetime.date(2004, 9, 8)  
f"{d} was a {d:%A}, we started the mailing list back then."  
'2004-09-08 was a Wednesday, we started the mailing list back then.'  

answer = 42  
print(f"The answer is {answer}")  
```

#### Using finally for exception cleanup  
```
try:  
    fobj = open("hello.txt", "w")  
    res = 12 / 0  
except ZeroDivisionError:  
    print("We have an error in division")  
finally:  
    fobj.close()  
    print("Closing the file object.")  

We have an error in division
Closing the file object.

```

#### While Loops  
Use while loops when you don't know how many times you will iterate.   
```
def countdown(n):
  """Print a countdown from n to 0."""   
  i = n  
  while i >= 0:  
    print i 
    i -= 1

countdown(5)
```

#### Searching for filenames with glob  
```
csv_list = glob.glob('/some/path/**/*.csv', recursive=True)  
```  

#### Pandas     
[Useful Pandas Snippets](https://gist.github.com/bsweger/e5817488d161f37dcbd2)  
[Elegantly Reading Multiple CSVs Into Pandas](https://medium.com/@kadek/elegantly-reading-multiple-csvs-into-pandas-e1a76843b688)  

### Reading multiple files in one line 

#### Using Pandas  
```
import glob
import pandas as pd
df = pd.concat([pd.read_csv(f, encoding='latin1') for f in glob.glob('data*.csv'), ignore_index=True])
```

#### Using dask   
```
import dask.dataframe as dd
df = dd.read_csv('*.csv')
```

#### Using os  
```
import os
files = os.listdir()
# ['data_blah.csv', 'more_data.csv', 'yet_another.csv', 'lots_of_data.csv']
```

#### Be Pythonic  
[Creating an ```__init__.py``` file](http://mikegrouchy.com/blog/2012/05/be-pythonic-__init__py.html)  


#### Python Module Search Paths  
If you import a module, let's say "import xyz", the interpreter searches for this module in the following locations and in the order given:

1. The directory of the top-level file, i.e. the file being executed.
2. The directories of PYTHONPATH, if this global environment variable of your operating system is set.
3. The standard installation path Linux/Unix e.g. in /usr/lib/python3.5.  

####  Find out where a module is located after it has been imported  
```
>>> import numpy
>>> numpy.__file__
'/usr/lib/python3/dist-packages/numpy/__init__.py'
```

#### Decorators   
[Python Decorators: Syntactic Artificial Sweetener](https://nullprogram.com/blog/2019/03/08/) - From Chris Wellons, Null Program, 3/8/2019  

#### Learning Programming with Python
[A primer on *args, **kwargs, decorators for Data Scientists](https://towardsdatascience.com/a-primer-on-args-kwargs-decorators-for-data-scientists-bb8129e756a7)    
[The Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)  
[Porting Python 2 code to Python 3](http://www.diveintopython3.net/porting-code-to-python-3-with-2to3.html) Includes handy, easy-to-skim tables with equivalent Python 2 and 3 commands.  
[Automate the Boring Stuff with Python](https://automatetheboringstuff.com)   
[Problem Solving with Algorithms and Data Structures in Python](http://interactivepython.org/runestone/static/pythonds/index.html)  
[The Hitchhiker’s Guide to Python](https://python-guide.readthedocs.io/en/latest/) Includes coding style, OOP, web dev, more.   
[Python progression path - From apprentice to guru](http://stackoverflow.com/questions/2573135/python-progression-path-from-apprentice-to-guru)    
[Separate IO from Algorithms](http://www.machinalis.com/blog/separate-io-from-algorithms/) Tips for creating easy-to-maintain code.   
[Python Generator comprehensions](http://nedbatchelder.com//blog/201605/generator_comprehensions.html)  
[Awesome Python](https://github.com/vinta/awesome-python) A curated list of awesome Python frameworks, libraries, software and resources.  
[Python Decorators](http://www.scipy-lectures.org/advanced/advanced_python/#decorators)  

#### Python Packages, Projects, and Open Source
[Current State of Python Packaging - 2019](https://stefanoborini.com/current-status-of-python-packaging/) - April 26, 2019  
[How To Package Your Python Code](https://python-packaging.readthedocs.org/en/latest/) Hello, world! level tutorial.    
[Python Boilerplate Template](https://pypi.python.org/pypi/python_boilerplate_template)   
[Open Sourcing a Python Project the Right Way](https://jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/) Jeff Knupp  
[A Python Project Skeleton](http://learnpythonthehardway.org/book/ex46.html) From Learn Python the Hard Way (book)  
[Structuring Your Python Project](http://docs.python-guide.org/en/latest/writing/structure/) From The Hitchhiker's Guide to Python (book)             
[A Sample Python Repo](https://github.com/kennethreitz/samplemod) Kenneth Reitz    
[Modules & Packaging Tutorial](https://people.duke.edu/~ccc14/sta-663/ModulesAndPackaging.html) From Computational Statistics in Python (Duke)    
[The easy (and nice) way to do CLI apps in Python](https://medium.com/@trstringer/the-easy-and-nice-way-to-do-cli-apps-in-python-5d9964dc950d#.7fs6srcsb) T. Stringer, 2016     

#### OOP in Python  
[Python Practice Book](http://anandology.com/python-practice-book/index.html) Lean, simple book. Includes OOP and functional programming.  
[Improve Your Python: Python Classes and Object Oriented Programming](https://jeffknupp.com/blog/2014/06/18/improve-your-python-python-classes-and-object-oriented-programming/) Good summary in one webpage.  By Jeff Knupp.   
[Intro to OOP in Python 3](https://en.wikibooks.org/wiki/Non-Programmer%27s_Tutorial_for_Python_3/Intro_to_Object_Oriented_Programming_in_Python_3)  
[Zetcode OOP Python Tutorial](http://zetcode.com/lang/python/oop/)  
[OOP Python - Tutorials Point](http://www.tutorialspoint.com/python/python_classes_objects.htm)  
[Python 3 Course: OOP](http://www.python-course.eu/python3_object_oriented_programming.php) - python-course.eu, one of the best imho     

#### Speeding up Python
[Why Python is Slow: Looking Under the Hood](https://jakevdp.github.io/blog/2014/05/09/why-python-is-slow/)  
[Speeding up Python with Numba - Examples](http://numba.pydata.org/numba-doc/dev/user/examples.html)  
[Numpy performance tricks](https://nbviewer.jupyter.org/gist/rossant/4645217)    

#### Testing
[Improve Your Python: Understanding Unit Testing](http://jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/) By Jeff Knupp.      
[pytest](http://pytest.org/latest/) Python testing tool that helps you write better programs.  

#### Python and Twitter
[Tweepy](http://tweepy.readthedocs.io/en/v3.5.0/#)  

#### Sphinx for Python (& other code) documentation   
[Sphinx Home](http://www.sphinx-doc.org/en/stable/)   
[First Steps with Sphinx Tutorial](http://www.sphinx-doc.org/en/stable/tutorial.html) Includes installation info.      
[Math Support for Sphinx](http://www.sphinx-doc.org/en/stable/ext/math.html)  
[Selecting an HTML Theme](http://www.sphinx-doc.org/en/stable/theming.html) A theme is a collection of HTML templates, stylesheet(s) and other static files. See this page for built-in theme examples also.    
[Jinja/Sphinx Templating](http://www.sphinx-doc.org/en/stable/templating.html#templating) Sphinx uses the Jinja templating engine for its HTML templates. Jinja is a text-based engine, and inspired by Django templates.   
[Sampledoc Tutorial](http://matplotlib.org/sampledoc/) For getting started with Sphinx.  
[Pygments](http://pygments.org) Python syntax highlighter.  
[Generate PDFs with LaTeXBuilder](http://www.sphinx-doc.org/en/stable/builders.html#sphinx.builders.latex.LaTeXBuilder) This builder produces a bunch of LaTeX files in the output directory.    
[reStructuredText Docs](http://docutils.sourceforge.net/rst.html) For the reStructuredText plaintext markup syntax and parser system.  
[Documentation using Sphinx and ReadTheDocs.org](http://dont-be-afraid-to-commit.readthedocs.io/en/latest/documentation.html)   
[Sphinx for Python Documentation](http://gisellezeno.com/tutorials/sphinx-for-python-documentation.html) - a detailed tutorial  

#### Python on Windows  
[Reading and Writing Files](https://automatetheboringstuff.com/chapter8/)

#### Note to Self: Saving Images with PIL (Python Imaging Library)  
scipy.misc.toimage followed by PIL Image.save() is nearly 2x faster than skimage.io.imsave or scipy.misc.imsave.  Also, skimage.io.imsave and scipy.misc.imsave do not easily pass parameters to underlying image save methods, including pil plugin. (Added: 3/16/2016)

Saving PIL image to TIFF format: 
- Following TIFF compression options throw error "encoder error -2 when writing image file": jpeg, tif_jpeg, tiff_ccitt, tiff_raw_16, group3, group4, tiff_adobe_deflate, tiff_thunderscan, tiff_deflate, tiff_sgilog, tiff_sgilog24  
- Only TIFF compression options that work for input 150 KB image: Default/None (14,792 KB), raw (14,792 KB), tiff_lzw (184 KB, no detail info), packbits (477 KB, no detail info)  