#### [<b>GDscript</b>](GDscript#gdscript)
  * [Conversions](#conversions)
  <br />
  * [Dictionaries and arrays are passed by reference](#dictionaries_and_arrays_are_passed_by_reference)
  <br />
  * [How to duplicate an array](#how_to_duplicate_an_array)
  <br />


#### [<b>Godot Environment</b>](#godot)
  <br />

##      
      

<br />
## GDscript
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
On each loop, print `level` command shows up the correct value, but `level` contains the same value in all previous positions and, at the end, all positions will show the values from the last dictionary, because we are appending a reference to the data.

To avoid this, it is necessary to create a new dictionary and them, `level` will point to this new reference:
```
    # loop for load files from directory
    path = dir.get_current_dir() + "/" + fileName
    file.open(path, file.READ)
    text = file.get_as_text()

    # when you do something like level.append(info), you aren't making a copy of the data,
    # you are simply appending a reference to the data.
    var dict = {}

    # only matters files in json format
    if dict.parse_json(text) == OK:
       level.append(dict)
       print(level)
```

##      

<br />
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

<br />
## Godot Environment
### Tips