# EventMonkey - A Windows Event Processing Utility
A multiprocessing utility that processes Windows event logs and stores into SQLite database with an option to send records to Elastic for indexing.

## Usage
```
usage: EventMonkey.py [-h] -n EVIDENCENAME -p EVENTS_PATH -o OUTPUT_PATH
                      [--threads THREADS_TO_USE] [--eshost ESHOST]

EventMonkey (A Windows Event Parsing Utility)

optional arguments:
  -h, --help            show this help message and exit
  -n EVIDENCENAME, --evidencename EVIDENCENAME
                        Path to Event Files
  -p EVENTS_PATH, --path EVENTS_PATH
                        Path to Event Files
  -o OUTPUT_PATH, --output_path OUTPUT_PATH
                        Output Path
  --threads THREADS_TO_USE
                        Number of threads to use (default is all cpu's)
  --eshost ESHOST       Elastic Host IP
```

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

## Example
Search for a devices' serial number!
![Image of Device Serial Number Search](https://github.com/devgc/EventMonkey/blob/master/examples/SearchDeviceSerial.png)

