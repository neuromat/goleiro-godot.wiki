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
The first configuration files are the directories located at `user://packets/`.  
Each directory correspond to a team, named in a convenient way by the institution experimenter's sttaff - for example: Araguaia, Bar Sem Lona, Corinthians. It is permitted to create up to eight teams! Each one with 30 characters maximum.

This directories are represented in the application by dynamic buttons showed up in the "Team Selection": the player selects in which one he wants to play. The directories and configuration files are read at the beginning of application, then, possible changes when the application is running will only be recognized in the next start. 

They are so the integration with the Neuroscience Experiments System (NES) - an open-source tool being developed by CEPID NeuroMat that aims to assist neuroscience research laboratories in routine procedures for data collection. NES supports the reproducibility of experiments, enables comparison of data across studies, and keeps data provenance. In addition, it promotes standardized formats for experiments and analyses reporting. See more at http://neuromat.numec.prp.usp.br/pt-br/nes

##                
## Specification for each team
Inside each directory team, there are configuration files, one for each phase game.
Each file should has a JSON (JavaScript Object Notation) format and to be constructed considering all rules of this format (see http://www.json.org/).  

The file names are defined by the user - for example: confFile01, confFile02, confFile03.  
Files in this directory, with no JSON format are ignored.
<br>
Below, a table listing all possible parameters, his meaning and the games where each parameter is utilized:<br />

| **Parameter** | Meaning | Game |
| --------- | ------- | ---- |
|**id**|Name that identifies the characteristics of the game phase; has a definition for each phase; if one parameter it is changed after to start an experiment its better to create a new team with a new id to avoid to compare different situations at the same experiment. | Goalkeeper |
|**level**| Number that identifies the game's phase: it is a number from 0 to the total number of the game phases, usually 3, then, this parameter could be 0, 1 or 2. |
|**limitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. Has a definition for each phase.| Goalkeeper |
|**choices**| Number of choices that the player has playing the game; for now the game is prepared to accept three choices: to defend the goal at left, center or at right. | Goalkeeper |
|**depth**| Corresponds to the tree height: the number of connections in the largest path between the root and a node | Goalkeeper |
|**limitValue**| Obsolet | Goalkeeper |
|**readSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter and, this sequence should follow the `tree`; `false` indicates to the application to follow the tree defined in the `tree` parameter, generating a direction for the batter, considering the proportion declared on the tree, when the context points to a probabilistic direction. Has a definition for each phase.| Goalkeeper |
|**sequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence. <br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence.<br /><br />It is recommended that this sequence follow the tree definition.<br />This parameter has a definition for each phase.| Goalkeeper |
|**sequR**| If the parameter `readSequ` is true, the application will need to know when a move is deterministic or probabilistic, to be able to inform in the results file when one or other occurred. These states are represented by `n` or `Y` respectively. If `readSequ` is false, the application knows, through the `tree`, when the move is random or not.|Goalkeeper |
|**tree**| Context Tree description: context and probability of the batter to direct the ball to the left, to the center or to the right. Has a definition for each phase.|  Goalkeeper,<br />Warming-up with or without time,<br />Memory Game |
|**bmLimitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. | Warming-up with or without time |
|**bmReadSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter; `false` indicates to the application to generate a random direction for the batter between the three possibilities (left, center, right). | Warming-up with or without time |
|**bmSequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence.<br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence. | Warming-up with or without time |
|**bmMinHits**| Warming-up can be played in two distinct ways: 1) by a minimal number of hits, or 2) by a minimal number of hits in sequence, inside a maximum number of plays. This parameter is about the first style:<br /><br />If greater than zero, indicates that the game do not should to stop while a minimum number of success be reached; the player should to hit at least `bmMinHits` to finish the phase, even if this implies to increase the original `bmLimitPlays`. While the player do not reach the goal, the game continues indefinitely until  to use the exit button. `bmMinHits` can be zero. | Warming-up with or without time |
|**bmMinHitsInSequence**| Warming-up can be played in two distinct ways: 1) by a minimal number of hits, or 2) by a minimal number of hits in sequence, inside a maximum number of plays. This parameter is about the second style:<br /><br />If greater than zero, indicates that the game should to continue until a minimum number of success in sequence be reached inside a maximum number of plays, given by `bmMaxPlays`.<br /><br />The player should to hit at least `bmMinHitsInSequence` to finish the phase, even if this implies to increase the original `bmLimitPlays` until a maximum number of `bmMaxPlays` plays. If the player do not reach the goal, receives a "game over" screen.<br /><br />If `bmMinHitsInSequence` is zero, the game will consider the first game way, reading `bmMinHits`, that can be zero, implying the game could finishes with zero hits in `bmLimitPlays` plays. | Warming-up with or without time |
|**bmMaxPlays**| If Warming-up is played considering a minimum hits in sequence (`bmMinHitsInSequence` > 0), this parameter indicates the number of maximum tries where the player can reach the goal - after that, the gamer receives a "game over" screen. | Warming-up with or without time |
|**mdLimitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. | Memory Game |
|**mdReadSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter and, this sequence should follow the `tree`; `false` indicates to the application to follow the tree defined in the `tree` parameter, generating a direction for the batter, considering the proportion declared on the tree, when the context points to a probabilistic direction. | Memory Game |
|**mdSequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence.<br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence. | Memory Game |
|**animationTypeJG**| Accepted values are `long`, `short` or `none`; this parameter indicates the kind of visual and sonore animation that should be executed when the player win or lost the move; respectively, with duration time 2s, 1s or 0s (without animation). It can be different in each game phase.| Goalkeeper |
|**animationTypeOthers**| The same as above, but reference only the other games but no Goalkeeper Game.| Warming-up with or without time, Memory Game |
|**scoreboard**| Accepted values are `true` or `false`; `true` implies to the application to display the counter; if `false` the game will not show the score. Has a definition for each phase.| Goalkeeper, Warming-up with or without time, Memory Game |
|**finalScoreboard**| Accepted values are `long`, `short` or `none`; each one defines how should the final scoreboard be displayed when a phase finishes:<br><br>long: 'xxx hits in yyy plays (zzz.zz%)';<br>short: 'xxx/yyy' representing 'hits/plays'<br> none: nothing about misses or hits is showed.<br><br>Has a definition for each phase.| Goalkeeper, Warming-up with or without time, Memory Game |
|**playsToRelax**| Indicates the number of plays when the application should give a break; the propose of this parameter is to give a relax time for the player when the number of plays is high enough to tire the gamer and/or the researcher. This parameter can be changed for each game phase - if zero, the game do not stop. | Goalkeeper, Warming-up without time, Memory Game |
|**showHistory**| Accepted values are `true` or `false`; `true` indicates to the application to show the history for the eight last moves - a bar at the top that shows a green arrow if the goalkeeper defended the goal, or a black arrow, with the right direction, if not; if this parameter is `false` the game will not show the history. Has a definition for each phase. | Goalkeeper |
|**sendMarkersToEEG**| Accepted values are `true` or `false`; `true` indicates to the application to send a marker throught the paralel port (LPT1 address 0x378) - nowadays, valid only for environment Windows 32bits; the markers obey a definition described by the Abraço Group (INDC/RJ): game start, loop for each move: waited result, random move or not, option chosen; if this parameter is `false` the game do not send data to the parallel port. | Goalkeeper|
|**researchGroup**| Name of research group responsible for the experiments in the Goalkeeper Game; should have between 1 and 32 characters (letters, numbers, plus or minus signal, dot, underscore and parentheses). | All Games |
|**zeroPhaseJG**| Accepted values are `true` or `false`; `true` indicates to the application to execute the phase zero for the Goalkeeper Game: the challenge is to play without the historical reference piece, where the waited directions are showed as the game progresses.<br /><br />There are another two other parameters associated with this - if `zeroPhaseJG` is false they are ignored. | Goalkeeper |
|**zeroPhaseSequ**| Sequence to follow if the parameter `zeroPhaseJG` is true; the sequence should to keep the same pattern adopted until now (zero for left, one for center and two for right) and it is recommended to give a deterministic sequence. | Goalkeeper |
|**zeroPhasePlays**| If the parameter `zeroPhaseJG` is true, it represents the number of plays to complete the game phase. | Goalkeeper |
|**showPlayPauseButton**| Accepted values are `true` or `false`; defines if the game modules should show the play/pause button to activate a non-programmed pause.<br /><br />Inside the game there is a menu to start a game without pause ("Play") or with pause ("Play with pause") to permit to an experimenter explain how the game works - after this initial pause, depending on this parameter, the game puts or not the button play/pause. | All |
|**menus**| It is a way to offer a dynamic menu where the researchers can choose what entries they want to show in a given experiment, or not. It is possible to change the entry title in the menu, respecting the max size for the field (about 30 or 35 characters), and the order in the menu, using the `sequMenu` parameter (if zero, the entry wil not appear in the menu).<br /><br />The parameter `game`can not be changed because it is the reference to the game in the programming code. It is a way to offer a dynamic menu where the researchers can choose what entries they want to show in a given experiment, or not. It is possible to change the entry title in the menu, respecting the max size for the field (about 30 or 35 characters), and the order in the menu, using the `sequMenu` parameter (if zero, the entry will not appear in the menu).<br /><br />The parameter `game`can not be changed because it is the reference to the game inside the programming code. In the example below, the application will just to show the entries "Warming-up without time" and "Goalkeeper".| Application |


An example of file specification:

```
    {"id": "grupo1-v2",
     "level": "0",
     "limitPlays": "40",
     "choices": "3",
     "depth": "2",
     "limitValue": "80",
     "readSequ": "false",
     "sequ": "2210221200102210221200102212001022102210",
     "sequR":"nnnYnnnYnnnYnnnYnnnYnnnYnnnYnnnYnnnYnnnY",
     "tree": [
              { "00": [ 0, 1, 0] },
              { "10": [ 0, 0, 1] },
              { "20": [ 1, 0, 0] },
              {  "1": [.7, 0,.3] },
              { "02": [ 0, 0, 1] },
              { "12": [ 1, 0, 0] },
              { "22": [ 0, 1, 0] },
             ],
     "bmLimitPlays": "5",
     "bmSequ": "012",
     "bmReadSequ": "false",
     "bmMinHits": "2", 
     "mdLimitPlays": "4", 
     "mdReadSequ": "false",
     "mdSequ":"0021",
     "animationTypeJG":"short",
     "animationTypeOthers":"short",
     "scoreboard":"true",
     "finalScoreboard":"long",
     "playsToRelax":"0",
     "showHistory":"true",
     "sendMarkersToEEG":"false",
     "researchGroup":"AMPARO",
     "zeroPhaseJG":"true",
     "zeroPhaseSequ":"102",
     "zeroPhasePlays":"8",
     "menus":[
         {"game":"1","title":"Aquecimento",                 "sequMenu":"1"},
         {"game":"2","title":"Jogo do Goleiro",             "sequMenu":"2"},
         {"game":"3","title":"Memória Declarativa",         "sequMenu":"0"},
         {"game":"4","title":"Aquecimento contra o relógio","sequMenu":"0"},
         {"game":"5","title":"Jogo da Memória",             "sequMenu":"0"}
         ]
    }
```
   
   
   
**The difference between a sequence generated manually or programmatically in trees with probabilistic contexts:** 
    
**manually**: it is possible to construct a minimal and patterned sequence that obeys the tree and its proportionality, but can not be considered as randomic - on the next game play, the batter will kick on the same directions;
    
**programmatically**: it is a randomic sequence at each game - it is not possible to determine previously what will be the direction chosen by the batter; the code works to obey the tree, but, this can require many moves until settle the tree' proportionality and it is more difficult to recognize a pattern in the sequence.

##      