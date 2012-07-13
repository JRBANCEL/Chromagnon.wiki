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

### Session Command
It is described in _chrome/browser/sessions/session_command.h_.
```c
// SessionCommand contains a command id and arbitrary chunk of data. The id 
// and chunk of data are specific to the service creating them. 
```

```
+------------+--------------+
| Command Id |    Content   |
+------------+--------------+
 <= 8 bits => <= Variable =>
```

* **Command Id** is **uint8**
* **Content** can be raw data (mmap of a C structure) or a **Pickle** (serialized data)

#### Storage
Of course, when the file is read the size of each **SessionCommand** is needed. That is why the size of the command is written just before the command in the file on 16 bits (**uint16**).

```
+--------------+------------+--------------+
| Command Size | Command Id |    Content   |
+--------------+------------+--------------+
 <= 16 bits  => <= 8 bits => <= Variable =>
```

Given these informations it is trivial to extract a list a commands from a SNSS file. The hardest part is to give a meaning to these commands.

## Parsing SessionCommand
As said in the description **SessionCommand** structure is a general purpose structure : its content can be anything. Nevertheless, there are two main categories of content : 
* The content mapped from a C structure
* A Pickle (serialized object)

### Content mapped from a C structure

You need to identify the structure in the code associated with the **Command Id**. For exemple a **CommandTabClosed** uses the **ClosedPayload** structure defined as follow in _chrome/browser/sessions/session_service.cc_:

```c
struct ClosedPayload {
   SessionID::id_type id;
   int64 close_time;
};
```
**SessionID::id_type** is defined in _chrome/browser/sessions/session_command.h_:

```c
typedef uint8 id_type;
```

There are plenty of such structure defined in _chrome/browser/sessions/session_service.cc_. 

### Content as a Pickle
Everything needed to understand how pickle object are designed is in _base/pickle.*_.

#### Header
```c
struct Header {
    uint32 payload_size;
};
```
The payload size is defined in the header in order to have a customizable header size. 
Indeed, the payload offset in raw data is pickle_size - payload_size.

#### Data
Every basic type can be written in a Pickle : Boolean, Int, String, etc...
Simple types are directly written and Strings are preceded by their size.
A pickle storing an **Int**, a **String** and a **Boolean** looks like that :
```
+-----+-------------+--------+------+
| Int | String Size | String | Bool |
+-----+-------------+--------+------+
```

Currently my problem is that reading Ints doesn't work correctly. There are probably alignment issues... So I am designing a prototype in C and it works much better...


