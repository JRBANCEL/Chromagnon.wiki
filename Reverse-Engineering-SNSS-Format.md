## Why ?
At least the following list of file uses this format
* Current Session
* Current Tabs
* Last Session
* Last Tabs

These files stores everything related to tabs and session state. It is a very rich source of information for forensic investigations. It seems that no open source software is available to parse this format, so I started working on it.

## Architecture
A SNSS file is a **Header** and a list of **SessionCommand**.

### Header
It is defined in _chrome/browser/sessions/session_backend.cc_.
```c
struct FileHeader {
    int32 signature;
    int32 version;
};
```

**signature** is a magic number used to identify the format. 
```c
static const int32 kFileSignature = 0x53534E53;
```

**version** is the version number of the format used for compatibility reasons.
```c
static const int32 kFileCurrentVersion = 1;
```
