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
3. Inside Inspector scroll down to Control > Custom fonts > Font and select "New DynamicFont".
4. Click the arrow on the right to open DynamicFont properties.
5. Click the Font dropdown menu (it says `<null>`) and select "Load".
6. In "Open a File" popup, select your font file from the project resources (the rest of the filesystem is not available at this point).
7. Voila! Your .otf/.ttf font should render in the scene.

| New Dynamic Font | Load Dynamic Font |
| ================ | ================= |
| <!--- ![NewDynamicFont](https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-1.png) --> | 
<img src="https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-1.png" width="200"> | 
| <!--- ![LoadDynamicFont](https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-2.png) --> | 
<img src="https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-2.png" width="200"> |

<br />

| New Dynamic Font | Load Dynamic Font |
| ================ | ================= |
| <img src="https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-1.png" width="200"> | <img src="https://github.com/neuromat/goleiro-godot/blob/master/images/wiki-dynamicFont-2.png" width="200"> |

##          
<br />
