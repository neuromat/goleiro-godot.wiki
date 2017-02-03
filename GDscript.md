## [GDscript](#GDscript)
  * [Data directories](#data-directories)
  <br />
  * [Conversions](#conversions)
  <br />
  * [Dictionaries and arrays are passed by reference](#dictionaries-and-arrays-are-passed-by-reference)
  <br />
  * [How to duplicate an array](#how-to-duplicate-an-array)
  <br />

##         
### Data directories
It is possible to do reference to a relative current directory path, or an absolute path:
```
    # open user directory 
    var dir = Directory.new()
    # ask for a relative directory path
    if  dir.open( "user://images" ) == OK:
        # return the absolute directory path of user data path(user://)
        print("datadir por OS ", OS.get_data_dir())

```

##         
### Conversions
```
    str(something)
    int(something)
    float(something)
    bool(something)
```

##      
### Dictionaries and arrays are passed by reference
For example:
```
    # loop for load files from directory
    path = dir.get_current_dir() + "/" + fileName
    file.open(path, file.READ)
    text = file.get_as_text()

    # only matters files in json format
    if dict.parse_json(text) == OK:
       level.append(dict)
       print(level)
```
On each loop, print `level` shows up the correct value, but `level` contains also the same value in all previous positions and, at the end, all positions will show the values from the last dictionary, because we are appending a reference to the data.

To avoid this, it is necessary to create a new dictionary and them, `level` will point to this new reference:
```
    # loop for load files from directory
    path = dir.get_current_dir() + "/" + fileName
    file.open(path, file.READ)
    text = file.get_as_text()

    # when you do something like level.append(info), 
    # you aren't making a copy of the data,
    # you are simply appending a reference to the data.
    var dict = {}

    # only matters files in json format
    if dict.parse_json(text) == OK:
       level.append(dict)
       print(level)
```

##      
### How to duplicate an array
`   var array2 = [] + array1`

For example:
```
    var tmpPhases = [] + phases
    tmpPhases.sort();
```
will sort tmpPhases but not phases.
Doing 
```
    tmpPhases = phases
    tmpPhases.sort();
``` 
will sort tmpPhases and phases because you are simply appending a reference to the data.

##      
