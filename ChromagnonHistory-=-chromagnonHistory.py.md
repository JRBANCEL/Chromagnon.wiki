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
For the moment it focus only on **urls** and **visits**.

### Parameters
