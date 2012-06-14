## What is Chrome/Chromium Cache ?

### Structure
Chrome cache is a set of files in the same directory :
* **index** : a hash table of the _url_ of the object stored in it. [SuperFastHash](https://github.com/JRBANCEL/PySuperFastHash) is the hash function used. Each entry of the hash table is the address of the stored object (can be in block file or a dedicated file : c.f. infra).
* **data_n** : files storing small objects (blocks are 256B, 1024B or 4096B)
* **f_xxxxxx** : big objects are stored in their own file

For more details see the [official documentation](http://www.chromium.org/developers/design-documents/network-stack/disk-cache).

### Location
* **Unix** : ~/.cache/chromium/Default/Cache
* **Windows** : TODO
* **Mac OS X** : TODO

## How to use ChromagnonCache ?
You can display the help
> python chromagnonCache.py -h

### Print a summary of all the cache entries
> python chromagnonCache.py _path_to_cache_directory_

### Export the whole cache to a directory to browse it with a web browser
> python chromagnonCache.py _path_to_cache_directory_ -o _path_to_export_directory_

### Export the whole cache to **log2timeline** csv format
> python chromagnonCache.py _path_to_cache_directory_ -l2t > l2t_cache.csv

> log2timeline -f l2t_csv l2t_cache.csv

### Working on specified urls
The three actions described before can be executed on a **set of urls** instead of the **whole cache** by using the **-u** flag. Since the urls are hashed to be found in the cache instead of using an exhaustive search, it is fast.

> python chromagnonCache.py _path_to_cache_directory_ -u "http://www.google.fr/" "http://whatever.com/script.js" "..." "..."

> python chromagnonCache.py _path_to_cache_directory_ -o _path_to_export_directory_ -u "http://www.google.fr/" "http://whatever.com/script.js" "..." "..."

> python chromagnonCache.py _path_to_cache_directory_ -l2t -u "http://www.google.fr/" "http://whatever.com/script.js" "..." "..." > l2t_cache.csv

## Known problems | TODO
* Each entry does bookkeeping in a structure named **Rankings** : ChromagnonCache doesn't take that into account for the moment. Rankings contains mainly informations to manage the data structure, so it is not really forensically relevant.
