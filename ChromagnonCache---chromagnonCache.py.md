## What is Chrome/Chromium Cache ?

### Structure
Chrome cache is a set of files in the same directory :
* **index** : a hash table of the _url_ of the object stored in it. [SuperFastHash](https://github.com/JRBANCEL/PySuperFastHash) is the hash function used.
* **data_n** : files storing small objects (blocks are 256B, 1024B or 4096B)
* **f_xxxxxx** : big objects are stored in their own files

### Location
* **Unix** : ~/.cache/chromium/Default/Cache
* **Windows** : TODO
* **Mac OS X** : TODO

## How to use ChromagnonCache ?
You can display the help
> python chromagnonCache.py -h

### Print all the cache entries
> python chromagnonCache.py _path_to_cache_directory_

### Export the whole cache to a directory to browse it with a web browser
> python chromagnonCache.py _path_to_cache_directory_ -o _path_to_export_directory_

### Export the whole cache to **log2timeline** csv format
> python chromagnonCache.py _path_to_cache_directory_ -l2t > l2t_cache.csv

> log2timeline -f l2t_csv l2t_cache.csv

## Known problems
* Each entry does bookkeeping in a structure named **Rankings** : ChromagnonCache doesn't take that into account for the moment.