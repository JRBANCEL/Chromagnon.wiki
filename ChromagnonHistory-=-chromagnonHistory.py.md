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

## How to use ChromagnonHistory
For the moment it uses only **urls** and **visits** tables.

### Default usage
Displays **visit time**, **visit count** and **url** separated by '\t'.
> python chromagnonHistory.py .../Default/History

### Change separator
**-d** or **-delimiter** flag allows to change the delimiter used in the display.
> python chromagnonHistory.py .../Default/History -d '|'

### Specify a time window
You can choose to extract only a time window by using **-s**/**-start** and **-e**/**-end** flags. The available formats are **'m/d/Y H:M:S'** or **'m/d/Y'**.

> python chromagnonHistory.py .../Default/History -s '08/04/2011' -e '01/07/2012 15:30:00'

### Specify output format
Use **-f**/**-format** flag.
* **classical** : values are printed on the same line. Each value is separated by the specified delimiter.
* **column** : values are printed in column. It is human readable.
* **csv** : classical csv
* **json** : classical json

> python chromagnonHistory.py .../Default/History -f column

### Specify fields to display
It is possible to choose which field to display with the **-c**/**-column** flag. Here are the available fields :

* vt : Time of the visit
* fv : Previous Page (index of the visit associated to the previous page)
* tr : Transition Description
* u :  Url (can be shrinked for better display : c.f. infra)
* tl : Page Title
* vc : Visit Counter
* tc : Typed Counter
* lv : Last Visit Time
* cc : Check if page is present in the Cache (Need to specify cache directory via -cache)

> python chromagnonHistory.py .../Default/History -c vt tl u lv

Be careful, the argument parser thinks that a path is a field if it is after **-c** flags. For example, this won't work. Any idea ?

> python chromagnonHistory.py -c vt tl u lv .../Default/History

### Shrink url
As urls are sometimes very long, it is better to cut them for display. It can be done by using **-ul**/**-urlLength**. 

> python chromagnonHistory.py .../Default/History -c vt tl u lv -ul 50

The previous line will cut urls longer than 50 caracters.
