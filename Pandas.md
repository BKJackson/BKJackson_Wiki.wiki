

#### Setting time based index  
```
data['date'] = data.date.astype('datetime64[ns]')
data = data.set_index('date')
```

#### Reading multiple files in one line using Pandas 
```
import glob
import pandas as pd
df = pd.concat([pd.read_csv(f, encoding='latin1') for f in glob.glob('data*.csv'), ignore_index=True])
```

#### Pandas tips    
[Useful Pandas Snippets](https://gist.github.com/bsweger/e5817488d161f37dcbd2)  
[Elegantly Reading Multiple CSVs Into Pandas](https://medium.com/@kadek/elegantly-reading-multiple-csvs-into-pandas-e1a76843b688)  

#### Combining data frames  
[Tutorial: Concatenation (Combining Data Tables) with Pandas and Python](https://www.dataquest.io/blog/pandas-concatenation-tutorial/)  