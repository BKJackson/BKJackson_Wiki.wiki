
## Sphinx intro guides    
[First Steps with Sphinx](https://www.sphinx-doc.org/en/1.5/tutorial.html)  
[Sphinx Syntax](https://pythonhosted.org/an_example_pypi_project/sphinx.html)  
[An introduction to Sphinx and Read the Docs for Technical Writers](https://www.ericholscher.com/blog/2016/jul/1/sphinx-and-rtd-for-writers/)  

## Example docstrings  
[Example NumPy Style Python Docstrings](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html)  


#### Example from Hitchhiker's Guide [link](https://docs.python-guide.org/writing/documentation/)  
```
def random_number_generator(arg1, arg2):
    """
    Summary line.

    Extended description of function.

    Parameters
    ----------
    arg1 : int
        Description of arg1
    arg2 : str
        Description of arg2

    Returns
    -------
    int
        Description of return value

    """
    return 42
```     

```
class Template(object):
    '''
    Class for rendering templates.

    Usage example::

        >>> t = Template('somefile')
        >>> document = t.render(variables={'ID': 1234})

    Rendered document is always returned as a unicode string.
    '''

    def render(self, **args):
        '''
        Render template. Keyword arguments are passed `as-is` to renderer.
        '''
```