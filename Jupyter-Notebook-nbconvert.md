#### Running notebooks from the command line  

    $ jupyter nbconvert --to notebook --inplace --execute mynotebook.ipynb  

General format (options: LaTeX, PDF, executable script, notebook, and others)

    $ jupyter nbconvert --to FORMAT notebook.ipynb  

    $ jupyter nbconvert --to script mynotebook.ipynb   

Default output format is HTML  

    $ jupyter nbconvert notebook.ipynb  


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

