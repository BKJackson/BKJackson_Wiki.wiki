
#### Merge two dataframes  
[Source](https://nbviewer.jupyter.org/github/csiro-hydrogeology/pyela-doc/blob/master/tutorials/getting_started.ipynb)  
```
df = pd.merge(df, geoloc, how='inner', on=HYDRO_CODE_COL, sort=False, copy=True, indicator=False, validate=None)  
``` 


#### Calculate number of nans in each column  
```
df.isna().sum()  
```

#### View data types of each column  
```
df.dtypes  
```

#### Flatten json file into a Pandas dataframe  
From [Flatten Nested JSON in Pandas](https://www.kaggle.com/jboysen/quick-tutorial-flatten-nested-json-in-pandas/data)  
```
import json 
import pandas as pd 
from pandas.io.json import json_normalize  

with open('../input/raw_nyc_phil.json') as f:
    d = json.load(f)

nycphil = json_normalize(d['programs'])  
```


#### Set a dataframe column to categorical type and then get summary stats for other columns      
```
iris['species'] = iris['species'].astype('category')  

values = ['count', 'min', 'max', 'mean', 'std']
iris.groupby(by='species').agg(values)  
```

## Pandas String Methods   
### Methods similar to Python string methods
Nearly all Python's built-in string methods are mirrored by a Pandas vectorized string method. Here is a list of Pandas ``str`` methods that mirror Python string methods:

|             |                  |                  |                  |
|-------------|------------------|------------------|------------------|
|``len()``    | ``lower()``      | ``translate()``  | ``islower()``    | 
|``ljust()``  | ``upper()``      | ``startswith()`` | ``isupper()``    | 
|``rjust()``  | ``find()``       | ``endswith()``   | ``isnumeric()``  | 
|``center()`` | ``rfind()``      | ``isalnum()``    | ``isdecimal()``  | 
|``zfill()``  | ``index()``      | ``isalpha()``    | ``split()``      | 
|``strip()``  | ``rindex()``     | ``isdigit()``    | ``rsplit()``     | 
|``rstrip()`` | ``capitalize()`` | ``isspace()``    | ``partition()``  | 
|``lstrip()`` |  ``swapcase()``  |  ``istitle()``   | ``rpartition()`` |

Apply using str attribute:
``` 
names = pd.Series(data)  
names.str.capitalize()
```


#### Get recipe name with the longest ingredient list using np.argmax()  
From the recipes dataframe:  
```
recipes.name[np.argmax(recipes.ingredients.str.len())]
```

#### Count how many of the recipes are for breakfast food  
```
recipes.description.str.contains('[Bb]reakfast').sum()
```  

#### Map words to numbers in a dict using map  
```
# Inspect payment type
df_train.payment_type.str.lower().value_counts(progress=True)  

map_payment_type = {'crd':1, 'cash':2, '1':1, 'cas':2, '2':2, 'no charge':3, 'no':3, '3':3}  

df['payment_type_num'] = df_train.payment_type.str.lower().map(map_payment_type, default_value=-1, allow_missing=True)
```   

   

## Working with Time Series in Pandas    
Pandas date and time data comes in a few flavors:  

- *Time stamps* reference particular moments in time (e.g., July 4th, 2015 at 7:00am).  
- *Time intervals* and *periods* reference a length of time between a particular beginning and end point; for example, the year 2015. Periods usually reference a special case of time intervals in which each interval is of uniform length and does not overlap (e.g., 24 hour-long periods comprising days).  
- *Time deltas* or *durations* reference an exact length of time (e.g., a duration of 22.56 seconds).  


### Native Python datetime and dateutil  
#### Manually build a date using the datetime type  
```
from datetime import datetime
datetime(year=2015, month=7, day=4)
```  
Output: datetime.datetime(2015, 7, 4, 0, 0)  

#### Using the dateutil module, you can parse dates from a variety of string formats    
```
from dateutil import parser
date = parser.parse("4th of July, 2015")
date  
```
Output: datetime.datetime(2015, 7, 4, 0, 0)  

#### Once you have a datetime object, you can do things like printing the day of the week  
```
date.strftime('%A') 
```
Output: 'Saturday'  
Datetime docs for strftime() and strptime() Format codes: [Link](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior)

### Typed arrays of times: NumPy's datetime64  
The weaknesses of Python's datetime format inspired the NumPy team to add a set of native time series data type to NumPy.
The ``datetime64`` dtype encodes dates as 64-bit integers, and thus allows arrays of dates to be represented very compactly.
The ``datetime64`` requires a very specific input format:  
```
import numpy as np
date = np.array('2015-07-04', dtype=np.datetime64)
date
```
Output: array(datetime.date(2015, 7, 4), dtype='datetime64[D]')  

Once we have this date formatted, however, we can quickly do vectorized operations on it:
```
date + np.arange(12)
```
Output: array(['2015-07-04', '2015-07-05', '2015-07-06', '2015-07-07',
       '2015-07-08', '2015-07-09', '2015-07-10', '2015-07-11',
       '2015-07-12', '2015-07-13', '2015-07-14', '2015-07-15'], dtype='datetime64[D]')    


### Working with time zones  
[``pytz``](http://pytz.sourceforge.net/) - contains tools for working with the most migrane-inducing piece of time series data: time zones.  

#### Setting time-based index  
One way:   
```
data['date'] = data.date.astype('datetime64[ns]')
data = data.set_index('date')
```

Another way:     
```
df.index = pd.to_datetime(df.index)  
```  

Get index type  
```
type(df.index)  
```

#### Reorganize a dataframe where time is the index, column names correspond to a categorical column, and mean values are a column of their own  
```
df = df.pivot(index='Date', columns='Source', values='Mean')  
```  


#### Scatter plot to see how to measurements correlate over time  
```
plt.scatter(df['1880':'1900'][['GCAG']], df['1880':'1900'][['GISTEMP']])  
```


## Pandas data I/O  
#### Reading multiple files in one line using Pandas and glob  
```
import glob
import pandas as pd
df = pd.concat([pd.read_csv(f, encoding='latin1') for f in glob.glob('data*.csv'), ignore_index=True])
```

## Pandas Visualization  

#### Quick and easy plot of first 100 samples of a column
```
df.Mean[:100].plot()  
```  

#### Plot two columns within a time index range  
```
plt.plot(df['1880':'1950'][['GCAG', 'GISTEMP']])  
```  


#### Plotting categories with pandas Categorical  
```
from pandas import Categorical

def categorify(df, keys):
    if isinstance(keys, str):
        keys = (keys, )
    
    for key in keys:
        cat_map = {cat: i for i, cat in enumerate(set(df[key]))}
        df[key] = df[key].apply(lambda x: cat_map[x])
```  
Example usage: 
```
df = pd.read_csv('../data/iris.csv')
lib.categorify(df, 'species')
df.plot.scatter('sepal_width', 'sepal_length', c='species', colormap='viridis')  
```

#### Pandas plot with mask, groupby, sum, and sum 
```
nba[nba["fran_id"] == "Knicks"].groupby("year_id")["pts"].sum().plot()
```


### Index as an ordered set  
Pandas objects are designed to facilitate operations such as joins across datasets, which depend on many aspects of set arithmetic.
The ``Index`` object follows many of the conventions used by Python's built-in ``set`` data structure, so that unions, intersections, differences, and other combinations can be computed in a familiar way:  
```
indA = pd.Index([1, 3, 5, 7, 9])
indB = pd.Index([2, 3, 5, 7, 11])  

indA & indB  # intersection  
output: Int64Index([3, 5, 7], dtype='int64')  

indA | indB  # union
output: Int64Index([1, 2, 3, 5, 7, 9, 11], dtype='int64')  

indA ^ indB  # symmetric difference  
Int64Index([1, 2, 9, 11], dtype='int64')  
```


#### Pandas tips    
[Useful Pandas Snippets](https://gist.github.com/bsweger/e5817488d161f37dcbd2)  
[Elegantly Reading Multiple CSVs Into Pandas](https://medium.com/@kadek/elegantly-reading-multiple-csvs-into-pandas-e1a76843b688)  

#### Pandas memory usage  
[df.memory_useage()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.memory_usage.html) - Return the memory usage of each column in bytes.   

#### Combining data frames  
[Tutorial: Concatenation (Combining Data Tables) with Pandas and Python](https://www.dataquest.io/blog/pandas-concatenation-tutorial/)  