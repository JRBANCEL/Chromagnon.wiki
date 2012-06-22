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
> python chromagnonHistory .../Default/History

### Change separator
**-d** or **-delimiter** flag allows to change the delimiter used in the display.
> python chromagnonHistory .../Default/History -d '|'

### Specify a time window
You can choose to extract only a time window by using **-s**/**-start** and **-e**/**-end** flags. The available formats are **'m/d/Y H:M:S'** or **'m/d/Y'**.

> python chromagnonHistory .../Default/History -s '08/04/2011' -e '01/07/2012 15:30:00'
