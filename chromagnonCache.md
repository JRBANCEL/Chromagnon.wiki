## **chromagnonCache.py** is in charge of parsing Chrome cache.

### What is Chrome Cache ?

Chrome cache is a set of files in the same directory :
* **index** : a hash table of the _url_ of the object stored in it. [SuperFastHash](https://github.com/JRBANCEL/PySuperFastHash) is the hash function used.
* **data_n** : files storing small objects (blocks are 256B, 1024B or 4096B)
* **f_xxxxxx** : big objects are stored in their own files