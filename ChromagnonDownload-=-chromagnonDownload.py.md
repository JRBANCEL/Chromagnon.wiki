## What is Chrome/Chromium History ?

### Structure
Chrome History is a SQLite3 database with this interesting tables :
* **urls** : list of visited urls
* **visits** : statistics linked to the urls
* **keyword_search_terms** : words typed in the search bar
* **downloads** : informations about downloaded files

For more details : 
> sqlite3 History

> .tables

> .schema urls

### Location
* **FreeBSD** : ~/.config/chromium/Default/History
* **Windows** : TODO
* **Mac OS X** : TODO

## How to use ChromagnonDownload

### Default usage
Displays **start time**, **url** and **path** separated by '\t'.
> python chromagnonDownload.py .../Default/History

### Change separator
**-d** or **-delimiter** flag allows to change the delimiter used in the display.
> python chromagnonDownload.py .../Default/History -d '|'

### Specify output format
Use **-f**/**-format** flag.
* **classical** : values are printed on the same line. Each value is separated by the specified delimiter.
* **column** : values are printed in column. It is human readable.
* **csv** : classical csv
* **json** : classical json

> python chromagnonDownload.py .../Default/History -f column

### Specify fields to display
It is possible to choose which field to display with the **-c**/**-column** flag. Here are the available fields :

* st : Start Time
* p : Path of the downloaded file
* u : url of the downloaded file
* rb : Number of received bytes
* tb : Size of the file in bytes
* pt : Percentage Received (computed from the two previous fields)
* s : State

> python chromagnonDownload.py .../Default/History -c pt u p

Be careful, the argument parser thinks that a path is a field if it is after **-c** flags. For example, this won't work. Any idea ?

> python chromagnonDownload.py -c st u rb .../Default/History

### Shrink url
As urls are sometimes very long, it is better to cut them for display. It can be done by using **-ul**/**-urlLength**. 

> python chromagnonDownload.py .../Default/History -c pt u p -ul 50

The previous line will cut urls longer than 50 caracters.
