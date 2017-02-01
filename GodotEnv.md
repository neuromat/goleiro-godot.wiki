<h2>Using Sound</h2>
Found in: https://fr.flossmanuals.net/godot-game-engine/sound/
Use the  Import > Audio sample menu. You will get a window that let you define the file you want to import, the path you want to store the new resource and also the options applied to the import process.
f you want to provide the sound with a script, just attach a script to the node and add this :

 extends StreamPlayer
 func _ready():
  self.play()

This will certainly be the best choice if you want the stream be related to a game option. If you want to change the stream during the game you can load it
song2 = load("song2.ogg")

and then set it with your player’s set_stream() method before playing it
set_stream(song2)

Use .wav to avoid compress/decompress.
Most of time, sound are stereo with a high sampling rate such as 96khz. In fact, using 44khz mono will drastically reduce size file memory efforts. Generally, for most use cases, the difference won’t be audible to users.