## [Configuration Files](#configuration-files)
  * [Where they are](#where-they-are)
  * [Teams](#teams)
  * [Specification for each team](#specification-for-each-team)
  <br />

##        
## Where they are
They are at the relative path `user://packets`. 
The absolute path is operating system dependent.

##               
## Teams
The first configuration files are the directories located at `<gameName>_Data/CustomTrees/`.  
Each directory correspond to a team, named in a convenient way by the institution experimenter's sttaff - for example: Araguaia, Bar Sem Lona, Corinthians, Consolação. It is permitted to create up to twenty teams! Each one with 30 characters maximum.

This directories are represented in the application by dynamic buttons showed up in the "Team Selection": the player selects in which one he wants to play. The directories and configuration files are read at the beginning of application, then, possible changes when the application is running will only be recognized in the next start. 

They are integrated with the Neuroscience Experiments System (NES) - an open-source tool being developed by CEPID NeuroMat that aims to assist neuroscience research laboratories in routine procedures for data collection. NES supports the reproducibility of experiments, enables comparison of data across studies, and keeps data provenance. In addition, it promotes standardized formats for experiments and analyses reporting. See more at http://neuromat.numec.prp.usp.br/pt-br/nes

##                
## Specification for each team
Inside each directory team, there are configuration files, one for each game phase.
Each file should has a JSON (JavaScript Object Notation) format and to be constructed considering all rules of this format (see http://www.json.org/).  

The file names has the format: tree1.txt, tree2.txt and so on, until tree8.txt.  
<br />
Below, a table listing all possible parameters, his meaning and the games where each parameter is utilized:<br />

| **Parameter** | Meaning | Game |
| --------- | ------- | ---- |
|**id**|Name that identifies the characteristics of the game phase; has a definition for each phase; if one parameter it is changed after to start an experiment its better to create a new team with a new id to avoid to compare different situations at the same experiment. | Goalkeeper, Warming-up with or without time, Memory Game |
|**level**| Number that identifies the game's phase: it is a number from 0 to the total number of the game phases, usually 3, but can grow up until 8. |
|**limitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. Has a definition for each phase.| Goalkeeper |
|**choices**| Number of choices that the player has playing the game; for now the game is prepared to accept three choices (to defend the goal at left, center or at right) or two choices (to defend at left or at right). | Goalkeeper, Warming-up with or without time, Memory Game |
|**depth**| Corresponds to the tree height: the number of connections in the largest path between the root and a node | Goalkeeper |
|**limitValue**| Obsolet | Goalkeeper |
|**readSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter and, this sequence should follow the `tree`; `false` indicates to the application to follow the tree defined in the `tree` parameter, generating a direction for the kicker, considering the proportion declared on the tree, when the context points to a probabilistic direction. Has a definition for each phase.| Goalkeeper |
|**sequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence. <br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence.<br /><br />It is recommended that this sequence follow the tree definition.<br />This parameter has a definition for each phase.| Goalkeeper |
|**sequR**| If the parameter `readSequ` is true, the application will need to know when a move is deterministic or probabilistic, to be able to inform in the results file when one or other occurred. These states are represented by `n` or `Y` respectively. If `readSequ` is false, the application knows, through the `tree`, when the move is random or not.|Goalkeeper |
|**tree**| Context Tree description: context and probability of the kicker to direct the ball to the left, to the center or to the right. Has a definition for each phase.|  Goalkeeper,<br />Warming-up with or without time,<br />Memory Game |
|**minHitsInSequence**| Number of correct plays in sequence that shows the player recognized the tree proposed; if this number of hits is reached, the player can change phase, without complete `limitPlays` plays. If this parameter is zero, then, the game continues until `limitPlays` regardless the player hits or misses the plays.<br /><br />Note: this parameter has sense in deterministic trees, giving that it is impossible to determine the sequence generated randomly by the game. |Goalkeeper|
|**bmLimitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. | Warming-up with or without time |
|**bmReadSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter; `false` indicates to the application to generate a random direction for the kicker between the three possibilities (left, center, right). | Warming-up with or without time |
|**bmSequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence.<br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence. | Warming-up with or without time |
|**bmMinHits**| Warming-up can be played in two distinct ways: 1) by a minimal number of hits, or 2) by a minimal number of hits in sequence, inside a maximum number of plays. This parameter is about the first style:<br /><br />If greater than zero, indicates that the game do not should to stop while a minimum number of success be reached; the player should to hit at least `bmMinHits` to finish the phase, even if this implies to increase the original `bmLimitPlays`. While the player do not reach the goal, the game continues indefinitely until  to use the exit button. `bmMinHits` can be zero. | Warming-up with or without time |
|**bmMinHitsInSequence**| Warming-up can be played in two distinct ways: 1) by a minimal number of hits, or 2) by a minimal number of hits in sequence, inside a maximum number of plays. This parameter is about the second style:<br /><br />If greater than zero, indicates that the game should to continue until a minimum number of success in sequence to be reached inside a maximum number of plays, given by `bmMaxPlays`.<br /><br />The player should to hit at least `bmMinHitsInSequence` to finish the phase, even if this implies to increase the original `bmLimitPlays` until a maximum number of `bmMaxPlays` plays. If the player do not reach the goal, receives a "game over" screen.<br /><br />If `bmMinHitsInSequence` is zero, the game will consider the first game way, reading `bmMinHits`, that can be zero, implying the game could finishes with zero hits in `bmLimitPlays` plays. | Warming-up with or without time |
|**bmMaxPlays**| This parameter indicates the number of maximum tries where the player can reach the goal (based on `bmMinHits` or `bmMinHitsInSequence`), beyond the planned number of plays, defined in `bmLimitPlays` - after that, the gamer receives a "game over" screen. | Warming-up with or without time |
|**mdLimitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. | Memory Game |
|**mdReadSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter and, this sequence should follow the `tree`; `false` indicates to the application to follow the tree defined in the `tree` parameter, generating a direction for the kicker, considering the proportion declared on the tree, when the context points to a probabilistic direction. | Memory Game |
|**mdSequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence.<br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence. | Memory Game |
|**mdMinHitsInSequence**| Number of correct plays in sequence that shows the player memorized the symbols proposed; if this number of hits is reached, the player end the game, without complete `mdLimitPlays` plays. If this parameter is zero, then, the game continues until `mdLimitPlays` regardless the player hits or misses the plays. | Memory Game |
|**mdMaxPlays**| This parameter indicates the number of maximum tries where the player can reach the goal (hit the sequence of 4 symbols three times in a row), beyond the planned number of plays, defined in `mdLimitPlays` - after that, the gamer receives a "game over" screen. | Memory Game |
|**animationTypeJG**| Accepted values are `long`, `short` or `none`; this parameter indicates the kind of visual and sonore animation that should be executed when the player win or lost the move; respectively, with duration time 2s, 1s or 0s (without animation). It can be different in each game phase.| Goalkeeper |
|**animationTypeOthers**| The same as above, but reference only the other games but no Goalkeeper Game.| Warming-up with or without time, Memory Game |
|**scoreboard**| Accepted values are `true` or `false`; `true` implies to the application to display the counter; if `false` the game will not show the score. Has a definition for each phase.| Goalkeeper, Warming-up with or without time, Memory Game |
|**finalScoreboard**| Accepted values are `long`, `short` or `none`; each one defines how should the final scoreboard be displayed when a phase finishes:<br /><br />long: 'xxx hits in yyy plays (zzz.zz%)';<br />short: 'xxx/yyy' representing 'hits/plays'<br /> none: nothing about misses or hits is showed.<br /><br />Has a definition for each phase.| Goalkeeper, Warming-up with or without time, Memory Game |
|**playsToRelax**| Indicates the number of plays for the application to give a break; the propose of this parameter is to give a planned relax time for the player when the number of plays is high enough to tire the gamer and/or the researcher. This parameter can be changed for each game phase - if zero, the game do not stop. | Goalkeeper, Warming-up without time, Memory Game |
|**showHistory**| Accepted values are `true` or `false`; `true` indicates to the application to show the history for the eight last moves - a bar at the top that shows a green arrow if the goalkeeper defended the goal, or a black arrow, with the right direction, if not; if this parameter is `false` the game will not show the history. Has a definition for each phase. | Goalkeeper |
|**sendMarkersToEEG**| Accepted values are `serial`, `parallel` or `none`:<br /><br /> `parallel` indicates to the application to send a marker throught the paralel port (LPT1 address 0x378) - nowadays, valid only for Windows environment (32 or 64bits); the markers obey a definition described by the Abraço Group (INDC/RJ): game start, loop for each move: waited result, random move or not, option chosen;<br /><br />`serial` indicates to send a marker using the serial port as defined in the `portEEGserial` parameter(see below); valid for all standalone environments (Windows, Mac and Linux);<br /><br />`none` says to the game to not send data to the EEG. | Goalkeeper|
|**portEEGserial**| Accepted values has the format COMx where x represents the serial port number that communicates the Goalkeeper Game and the EEG. It is necessary to indicate the COM port number because it depends on the installed hardware in a specific environment - could be COM1, COM2, COM3, etc.<br /><br />This parameter is only considered if sendMarkersToEEG is marked as `serial`. | Goalkeeper|
|**researchGroup**| Name of research group responsible for the experiments in the Goalkeeper Game; should have between 1 and 32 characters (letters, numbers, plus or minus signal, dot, underscore and parentheses). Can be used to isolate a specific experiment. | All Games |
|**zeroPhaseJG**| Note: considering that the Goalkeeper Game increased the number of permitted phases, these zeroPhaseGame* parameters can be substitute by to create a  new phase inside the team, using `showHistory` as `false`.<br /><br />Accepted values are `true` or `false`; `true` indicates to the application to execute the phase zero for the Goalkeeper Game: the challenge is to play without the historical reference piece, where the waited directions are showed as the game progresses.<br /><br />There are another two other parameters associated with this - if `zeroPhaseJG` is false they are ignored. | Goalkeeper |
|**zeroPhaseSequ**| Sequence to follow if the parameter `zeroPhaseJG` is true; the sequence should to keep the same pattern adopted until now (zero for left, one for center and two for right) and it is recommended to give a deterministic sequence. | Goalkeeper |
|**zeroPhasePlays**| If the parameter `zeroPhaseJG` is true, it represents the number of plays to complete the game phase. | Goalkeeper |
|**showPlayPauseButton**| Accepted values are `true` or `false`; defines if the game modules should show the play/pause button to activate a non-programmed pause.<br /><br />Inside the game there is a menu to start a game without pause ("Play") or with pause ("Play with pause") to permit to an experimenter explain how the game works - after this initial pause, depending on this parameter, the game puts or not the button play/pause. | All |
|**menus**| It is a way to offer a dynamic menu where the researchers can choose what entries they want to show in a given experiment, or not. The entries `game` and `title` are just for reference and should not be changed; the order in the menu can be defined using the `sequMenu` parameter (if zero, the entry wil not appear in the menu).<br /><br />The parameter `game`can not be changed because it is the reference to the game in the programming code. It is a way to offer a dynamic menu where the researchers can choose what entries they want to show in a given experiment, or not. It is possible to change the entry title in the menu, respecting the max size for the field (about 30 or 35 characters), and the order in the menu, using the `sequMenu` parameter (if zero, the entry will not appear in the menu).<br /><br />The parameter `game`can not be changed because it is the reference to the game inside the programming code. In the example below, the application will just to show the entries "Warming-up without time" and "Goalkeeper".| Application |


An example of file specification:

```
{"id":"grupo1-v1",
 "limitPlays":"12",
 "choices":"3",
 "depth":"1",
 "limitValue":"80",
 "readSequ":"false",
 "sequ": "201",
 "sequR":"nnn",
 "states":[
    {"path":"0","probEvent0":"0","probEvent1":"1"},
    {"path":"1","probEvent0":"0","probEvent1":"0"},
    {"path":"2","probEvent0":"1","probEvent1":"0"}
    ],
 "bmSequ":"0201",
 "bmLimitPlays":"8",
 "bmReadSequ":"false",
 "bmMinHits":"0",
 "bmMinHitsInSequence":"5",
 "bmMaxPlays":"15",
 "mdSequ":"0021",
 "mdLimitPlays":"4", 
 "mdReadSequ":"false",
 "animationTypeJG":"short",
 "animationTypeOthers":"long",
 "scoreboard":"true",
 "researchGroup":"TESTES",
 "finalScoreboard":"long",
 "playsToRelax":"4",
 "showHistory":"true",
 "sendMarkersToEEG":"serial", 
 "portEEGserial":"COM4",
 "zeroPhaseJG":"false",
 "zeroPhaseSequ":"102",
 "zeroPhasePlays":"8",
 "showPlayPauseButton":"true",
 "menus":[
    {"game":"1","title":"Aquecimento",                 "sequMenu":"1"},
    {"game":"2","title":"Jogo do Goleiro",             "sequMenu":"2"},
    {"game":"3","title":"Memória Declarativa",         "sequMenu":"0"},
    {"game":"4","title":"Aquecimento contra o relógio","sequMenu":"0"},
    {"game":"5","title":"Jogo da Memória",             "sequMenu":"3"}
    ]
}

```
   
   
   
**The difference between a sequence generated manually or programmatically in trees with probabilistic contexts:** 
    
**manually**: it is possible to construct a patterned sequence that obeys the tree and its proportionality, but can not be considered as randomic - on the next game play, the kicker will shoot on the same directions; usually, the statisticians execute a tree until to find a block with `limitPlays` moves that obeys the proportion considering an appropriate distance for the required probability error margin.
    
**programmatically**: it is a randomic sequence at each game - it is not possible to determine previously what will be the direction chosen by the kicker; the code works to obey the tree, but, this can require many moves until settle the tree' proportionality and it is more difficult to recognize a pattern in the sequence.

##      