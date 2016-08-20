#### Python Subpages
* [Python Web Development](https://github.com/BKJackson/BKJackson_Wiki/wiki/Python-Web-Development)  

#### Python & NLP
[Introduction to Natural Language Processing with Python](https://www.youtube.com/watch?v=IMKweOTFjXw) Jess Bowden, May 31, 2016  
[PDFMiner](http://euske.github.io/pdfminer/index.html) Python PDF parser and analyzer.  
[PyPDF2](https://pythonhosted.org/PyPDF2/) A utility to read and write PDFs with Python.      

#### Python Regular Expression Matching
\* : match zero or more  
\+ : match one or more  
? : match none or one  
{n,m} : match from n to m of the preceding group of characters  
\. (dot) : wildcard, matches any single character except for newline  (\n)  
\\d : any integer from 0 to 9 (opposite: \\D)  
\\w : any letter, number, or underscore (opposite: \\W)  
\\s : any space, tab, or newline character (opposite: \\S)  
[a-zA-Z0-9] : make your own ranges for character matching (opposite: ^[a-zA-Z0-9])   
^\d+ :  match string that begins with one or more digits (returns digits)  
\\d+$ : match string that ends with one or more digits (returns digits)  

Using re.compile(), search(), findall(), and group():  

    import re
    phoneNumRegex = re.compile(r'\d\d\d-\d\d\d-\d\d\d\d')   # Remember to use a raw (r'...') string
    mo = phoneNumRegex.search('My number is 415-555-4242.')   # Returns first instance
    print('Phone number found: ' + mo.group())
    phoneNumRegex.findall('Cell: 415-555-9999 Work: 212-555-0000') # Returns a list of strings  

#### Unicode, & Character Sets
[Python 3.5.2 Unicode HOWTO](https://docs.python.org/3.5/howto/unicode.html) Python Docs  
[The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets](http://joelonsoftware.com/articles/Unicode.html) Joel Spolsky (2003) Might be a bit out of date.  
[Pragmatic Unicode, or, How do I stop the pain?](http://nedbatchelder.com/text/unipain.html)      

    # Python 3: str: a sequence of bytes
    my_string = "Hello World" 
    type(my_string)   # <class 'str'>
    my_bytes = b"Hello World"   # <class 'bytes'>
    "Hello" == b"Hello"  # False

    # unicode: a sequence of code points (unicode)
    # Note: u = 4 hex units, U = 8 hex units
    my_unicode = u"Hi \u2119\u01b4\u2602\u210c\xf8\u1f24"
    type(my_unicode)  # <type 'unicode'> 

    # .encode() and .decode()
    my_unicode.encode()  # Converts unicode to bytes. Only meant for unicode!
    my_string.decode()   # Converts bytes to unicode. Only meant for bytes going to unicode!

    # Moving between bytes and unicode, and back again.
    # Note: 'ascii' encoding can only handle 127 characters, unlike utf-8.
    my_utf8 = my_unicode.encode('utf-8')
    my_unicode2 = my_utf8.decode('utf-8')

    # Error handling options (similar with .decode())
    my_unicode.encode('ascii', 'replace')
    my_unicode.encode('ascii', 'xmlcharrefreplace')
    my_unicode.encode('ascii', 'ignore')

    # Reading files
    # Reading in default text mode will return a unicode string
    open("hello.txt", "r").read()   # Returns unicode
    # Reading in binary mode returns a byte string
    open("hello.txt", "rb").read()  # Returns bytes
    # Reading a file encoded in utf-8, you'll get the correct unicode encoding
    open("hi_utf8.txt", "r", encoding="utf-8").read()    # Returns unicode
    # Reading a file encoded in utf-f using "rb" returns bytes
    open("hi_utf8.txt", "rb").read()     # Returns bytes

Pro Tips   
Pro tip #1: Bytes on the outside, unicode on the inside. Encode and decode at edges.  
Pro tip #2: Know whether you have a byte or unicode string. Other types of encodings: utf-8, iso8859-1 (read: iso Latin 1)  
Pro tip #3: Test your unicode in some kind of generator.     

Facts of Life  
1: I/O is always bytes  
2: Need more than 256 symbols  
3: Need both bytes and unicode  
4: Can't infer encodings, so figure out how you're going to get that information.  
5: Declared encodings can be wrong    

#### Saving Images with PIL (Python Imaging Library)  
scipy.misc.toimage followed by PIL Image.save() is nearly 2x faster than skimage.io.imsave or scipy.misc.imsave.  Also, skimage.io.imsave and scipy.misc.imsave do not easily pass parameters to underlying image save methods, including pil plugin. (Added: 3/16/2016)

Saving PIL image to TIFF format: 
- Following TIFF compression options throw error "encoder error -2 when writing image file": jpeg, tif_jpeg, tiff_ccitt, tiff_raw_16, group3, group4, tiff_adobe_deflate, tiff_thunderscan, tiff_deflate, tiff_sgilog, tiff_sgilog24  
- Only TIFF compression options that work for input 150 KB image: Default/None (14,792 KB), raw (14,792 KB), tiff_lzw (184 KB, no detail info), packbits (477 KB, no detail info)  

### Misc Python Topics  
[Creative tips and tricks for Matplotlib with examples] (http://www.labri.fr/perso/nrougier/teaching/matplotlib/matplotlib.html), by N. Rougier.  
[Awesome Python](https://github.com/vinta/awesome-python) A curated list of awesome Python frameworks, libraries, software and resources.  
[Streamparse](https://github.com/Parsely/streamparse) Lets you run Python code against real-time streams of data with Apache Storm.  
[PySpark Python Programming Guide](https://spark.apache.org/docs/0.9.0/python-programming-guide.html)  
[Spark Programming Guide](https://spark.apache.org/docs/0.9.0/scala-programming-guide.html)  
[Python Generator comprehensions](http://nedbatchelder.com//blog/201605/generator_comprehensions.html)  
[Scipy Lecture Notes](http://www.scipy-lectures.org) Handy collection of quick tutorials.  
[Python's Data Science Stack](https://speakerdeck.com/jakevdp/pythons-data-science-stack-jsm-2016)  

#### Speeding up Python
[Why Python is Slow: Looking Under the Hood](https://jakevdp.github.io/blog/2014/05/09/why-python-is-slow/)  
[Speeding up Python with Numba - Examples](http://numba.pydata.org/numba-doc/dev/user/examples.html)  

#### Programming in Python
[The Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)  
[Porting Python 2 code to Python 3](http://www.diveintopython3.net/porting-code-to-python-3-with-2to3.html) Includes handy, easy-to-skim tables with equivalent Python 2 and 3 commands.  
[How To Package Your Python Code](https://python-packaging.readthedocs.org/en/latest/) Hello, world! level tutorial.    
[Automate the Boring Stuff with Python](https://automatetheboringstuff.com)   
[Problem Solving with Algorithms and Data Structures in Python](http://interactivepython.org/runestone/static/pythonds/index.html)  
[The Hitchhiker’s Guide to Python](https://python-guide.readthedocs.io/en/latest/) Includes coding style, OOP, web dev, more.   
[Python progression path - From apprentice to guru](http://stackoverflow.com/questions/2573135/python-progression-path-from-apprentice-to-guru)    
[Open Sourcing a Python Project the Right Way](https://jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/)  
[Separate IO from Algorithms](http://www.machinalis.com/blog/separate-io-from-algorithms/) Tips for creating easy-to-maintain code.   


#### Pandas
[Combining DataFrames with Pandas](http://www.datacarpentry.org/python-ecology-lesson/04-merging-data) Tutorial includes writing joins, saving new DataFrames.  By Data Carpentry.   

#### Python Project Boilerplates
[Python Boilerplate Template](https://pypi.python.org/pypi/python_boilerplate_template)   
[Open Sourcing a Python Project the Right Way](https://jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/) Jeff Knupp  
[A Python Project Skeleton](http://learnpythonthehardway.org/book/ex46.html) From Learn Python the Hard Way (book)  
[Structuring Your Python Project](http://docs.python-guide.org/en/latest/writing/structure/) From The Hitchhiker's Guide to Python (book)             
[A Sample Python Repo](https://github.com/kennethreitz/samplemod) Kenneth Reitz    


#### OOP in Python  
[Python Practice Book](http://anandology.com/python-practice-book/index.html) Lean, simple book. Includes OOP and functional programming.  
[Improve Your Python: Python Classes and Object Oriented Programming](https://jeffknupp.com/blog/2014/06/18/improve-your-python-python-classes-and-object-oriented-programming/) Good summary in one webpage.  By Jeff Knupp.   
[Intro to OOP in Python 3](https://en.wikibooks.org/wiki/Non-Programmer%27s_Tutorial_for_Python_3/Intro_to_Object_Oriented_Programming_in_Python_3)  
[Zetcode OOP Python Tutorial](http://zetcode.com/lang/python/oop/)  
[OOP Python - Tutorials Point](http://www.tutorialspoint.com/python/python_classes_objects.htm)  
[Python 3 Course: OOP](http://www.python-course.eu/python3_object_oriented_programming.php)   

#### Testing
[Improve Your Python: Understanding Unit Testing](http://jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/) By Jeff Knupp.      
[pytest](http://pytest.org/latest/) Python testing tool that helps you write better programs.  

#### Anaconda & Conda
[Official Conda docs](http://conda.pydata.org/docs/index.html)  
[Anaconda Navigator](https://docs.continuum.io/anaconda/navigator) Replaces old Launcher app.  
[Managing Python with Conda](http://conda.pydata.org/docs/py2or3.html)  

    $ conda search --outdated
    $ conda update --all  

[Anaconda package list](http://docs.continuum.io/anaconda/pkg-docs)  

    $ conda list  

[A Handy Chart Comparing conda vs. pip vs. virtualenv](http://conda.pydata.org/docs/_downloads/conda-pip-virtualenv-translator.html)  
[Create virtual environments for python with conda](http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)  

    $ conda create -n py27env python=2.7 anaconda 
    $ source activate py27env  # OSX
    $ activate py27env # Windows
    $ conda info -e
    $ source deactivate  
    $ conda env remove -n py27env

[What is the difference between pip and conda?](http://stackoverflow.com/questions/20994716/what-is-the-difference-between-pip-and-conda) See also the note on installing python packages from source using conda build.  
[How to keep track of pip installed packages in an Anaconda (conda) env](http://stackoverflow.com/questions/18640305/how-to-keep-track-of-pip-installed-packages-in-an-anaconda-conda-env?rq=1) See pip installed with conda ~/anaconda/bin/pip.  
[A Sample Python Environment Workflow with Conda](http://stiglerdiet.com/blog/2015/Nov/24/my-python-environment-workflow-with-conda/) A blog article by Tim Hopper.  
[Building conda packages doc](http://conda.pydata.org/docs/building/meta-yaml.html)  
[Continuum.io Conda Google Group](https://groups.google.com/a/continuum.io/forum/#!forum/conda)  
[Continuum.io Anaconda Google Group](https://groups.google.com/a/continuum.io/forum/#!forum/anaconda)  

#### Python on Windows  
[Reading and Writing Files](https://automatetheboringstuff.com/chapter8/)