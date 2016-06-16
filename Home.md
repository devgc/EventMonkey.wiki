# EventMonkey - A Windows Event Processing Utility
A multiprocessing utility that processes Windows event logs and stores into SQLite database with an option to send records to Elastic for indexing.

## Dependencies
* libevt and libevtx
 * Get the compiled binaries:<br/>
https://github.com/log2timeline/l2tbinaries
 * Source code:<br/>
https://github.com/libyal/libevtx<br/>
https://github.com/libyal/libevt<br/>

- lxml
 - `pip install lxml`

- bs4 (beautifulsoup4)
 - `pip install bs4`
 - Project Info:<br/>
https://pypi.python.org/pypi/beautifulsoup4

- progressbar2
 - `pip install progressbar2`
 - Project Info:<br/>
https://pypi.python.org/pypi/progressbar2

- elasticsearch
 - `pip install elasticsearch`


## Output
Stores records into a SQLite database. Also, has the option to send records to Elastic for indexing. View [output page](Output)