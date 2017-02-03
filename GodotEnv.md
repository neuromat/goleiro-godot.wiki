## [Godot Environment](#godot)
  * [Data directories](#data-directories)
  <br />
  * [Cache file](#cache-file)
  <br />
  * [Using sound](#using-sound)
  <br />
  * [Importing dynamic fonts](#importing-dynamic-fonts)
  <br />


##      
## Data directories
Godot only accepts unix style path separators (/), even in Windows. There are two main references:<br />

| **Base** | **Type** | **Reference** |
| :------- | :------- | :------- |
| **Project path** | read-only | res:// |
| **User path** | read-write | user:// |

For example, in GDscript we can refer to:<br />
user://image.png or<br />
user://images/image.png<br />

and the complete path is given for:

| **OS** | Absolute path |
| :----- | :----- |
| Windows | %APPDATA%/Godot/app_userdata/Project Name |
| GNU/Linux | $HOME/.godot/app_userdata/Project Name |

##            
## Cache file
Godot uses a hidden file called ”.fscache” at the root of the project. On it, it caches project files and is used to quickly know when one is modified. **Make sure to not commit this file to git or svn, as it contains local information and might confuse another editor instance in another computer**.


##      
## Using Sound
Use Import > Audio sample menu. You will get a window that let you define the file you want to import, the path you want to store the new resource and also the options applied to the import process. If you want to provide the sound with a script, just attach a script to the node and add this :
```
    extends StreamPlayer
    func _ready():
    self.play()
```
This will certainly be the best choice if you want the stream be related to a game option. If you want to change the stream during the game you can load it:
```
    song2 = load("song2.ogg")
```
and then set it with your player’s  `set_stream()` method before playing it:
```
    set_stream(song2)
```

Use `.wav` to avoid compress/decompress.
Most of time, sound are stereo with a high sampling rate such as 96khz. In fact, using 44khz mono will drastically reduce size file memory efforts. Generally, for most use cases, the difference won’t be audible to users.


##          
## Importing dynamic fonts
The "catch" is load the .ttf/.otf directly, without any import.<br />
Steps from igorskuhar  at https://github.com/godotengine/godot/issues/7260

1. Add the .otf/.ttf font file to the project resources using Finder (Mac) / Explorer (Windows).
2. Select your Label node.
3. Inside Inspector scroll down to Control > Custom fonts > Font and select "New DynamicFont" (see image below).
4. Click the arrow on the right to open DynamicFont properties.
5. Click the Font dropdown menu (it says `<null>`) and select "Load" (see image below).
6. In "Open a File" popup, select your font file from the project resources (the rest of the filesystem is not available at this point).
7. Voila! Your .otf/.ttf font should render in the scene.

<!--- ![NewDynamicFont](https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-1.png) -->
<!--- ![LoadDynamicFont](https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-2.png) -->

| New Dynamic Font | Load Dynamic Font |
| --- | --- |
| <img src="https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-1.png" width="200"> | <img src="https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-2.png" width="200"> |

##          
<br />
