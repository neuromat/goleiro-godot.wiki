### [Game tutorial](#game-tutorial)
<br />

### [Configuration files](#configuration-files)
  * [Where they are](#where-they-are)
  <br />
  * [Teams](#teams)
  <br />
  * [Specification for each team](#specification-for-each-team)
  <br />

### [Result files](#result-files)
  * [Where they are](#where-they-are)
  <br />
  * [File name](#file-name)
  <br />
  * [Content](#content)
  <br />

##    

   

<br />
## Game tutorial

<br />

##      


## Configuration Files
  * [**Where they are**](#where-they-are)
  * [**Teams**](#teams)
  * [**Specification for each team**](#specification-for-each-team)

##          
## Where they are
<br />
## Teams
<br />
## Specification for each team
<br />
Each file has a JSON format and should be constructed considering all rules of this format.
<br>
Below, a table listing all possible parameters, his meaning and the games where each parameter is utilized:<br />

| **Parameter** | Meaning | Game |
| --------- | ------- | ---- |
|**id**|Name that identifies the characteristics of the game phase; if one parameter it is changed after to start an experiment its better to create a new team with a new id to avoid to compare different situations at the same experiment. | Goalkeeper |
|**level**| Number that identifies the game's phase: it is a number from 0 to the total number of the game phases, usually 3, then, this parameter could be 0, 1 or 2. |
|**limitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. | Goalkeeper |
|**choices**| Number of choices that the player has playing the game; for now the game is prepared to accept three choices: to defend the goal at left, center and at right. | Goalkeeper |
|**depth**| Corresponds to the tree height: the number of connections in the largest path between the root and a node | Goalkeeper |
|**limitValue**| Obsolet | Goalkeeper |
|**readSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter; `false` indicates to the application to follow the tree defined in the `states` parameter, generating a path option, considering the proportion declared on the tree, when the context points to a probabilistic direction. | Goalkeeper |
|**sequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence.<br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence.<br /><br />It is recommended that this sequence follow the tree definition. | Goalkeeper |
|**tree**|Tree's description: context and probability of the batter to direct the ball to the left, to the center or to the right.|  Goalkeeper,<br />Warming-up with or without time,<br />Memory Game |
|**bmLimitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. | Warming-up with or without time |
|**bmReadSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter; `false` indicates to the application to follow the tree defined in the `states` parameter, generating a path option - considering the proportion declared on the tree, when the context points to a probabilistic direction. | Warming-up with or without time |
|**bmSequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence.<br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence. | Warming-up with or without time |
|**bmMinHits**| Indicates that the game do not should to stop while a minimum number of success be reached; the player should to hit at least `bmMinHits` to finish the phase. `bmMinHits` could be zero. | Warming-up with or without time |
|**mdLimitPlays**| Number of plays to complete the game phase; should be planned considering the proposed sequence. | Memory Game |
|**mdReadSequ**| Accepted values are `true` or `false`; `true` implies that the application should read the sequence informed in the `sequ` parameter; `false` indicates to the application to follow the tree defined in the `states` parameter, generating a path option - considering the proportion declared on the tree, when the context points to a probabilistic direction. | Memory Game |
|**mdSequ**| If the parameter `readSequ` is true, the application will read the sequence declared here, for the correspondent game phase. This sequence should be constructed in a circular manner, ie, when the application reaches the last position and not the total number of plays, it will start from the beggining of the sequence.<br /><br />For example: if the `sequ` is `012` and `limitPlays` is 5, then, the application will consider `01201` as a complete sequence. | Memory Game |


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
     "mdSequ":"0021"
    }
```


##      

## Result Files
  * [**Where they are**](#where-they-are)
  * [**File name**](#file-name)
  * [**Content**](#content)
  
##                
## Where they are
<br />

##          
## File name
<br />
The name is composed in a manner to avoid duplicates:
<br /><b>
Plays_ \<gameAbbrev\> _ \<gameID\> _ \<localMachineName\> _ \<YYMMDD\> _ \<HHMMSS\> _ \<randomNumber\>.csv<br /></b>
where:<br />

| **Subset** | Meaning |
| ---------- | ------- |
| **Plays_** | Prefix for all result files generated by the application. |
| **\<gameAbbrev\>_** | Abbreviation for the game played:<br />JG for Goalkeeper |
| **\<gameID\>_** | Parameter `id` from the configuration file. |
| **\<localMachineName\>_** | Local machine name, where the game was played. |
| **\<YYMMDD\>_** | Date when the player finished the game phase. |
| **\<HHMMSS\>_** | Time when the player finished the game phase.|
| **\<randomNumber\>_** | A random number between 0 and 999 inclusive, with 3 positions. |
| **.csv** | Suffix for "Comma Separated Values" - a format in plain text to store data in a file, where fields are separated by commas and each line is a record. This format was choosen to permit its reading using spreadsheet software or facilitate the data manipulation by scripts. |

<br />
An name example:<br />
Plays_JG_grupo1-v1_HP-HP_170130_182828_440.csv
  <br />

##        
## Content
<br />
Below, a table listing all possible parameters, his meaning and the games where each parameter is utilized:<br />

| **Parameter** | Meaning | Game |
| --------- | ------- | ---- |
| **game** |Abbreviation to identify the game played:<br />_JG_ for Goalkeeper | All |
| **playId** | Parameter `id` from the configuration file. | All |
| **playerAlias** | Nickname informed by the player and, in another cell, localMachineName_date_time_randomNumber contained in the file name associated with this result. <br />For example:<br />clair de lune NOTE-HP_170130_182828_440 | All |
| **totalPlays** | Parameter `limitPlays` from the configuration file. | All |
| **totalCorrect** | Hits reached by the player until the limit `limitPlays`. |
| **successRate** | Percentage of hit between the number of hits and the total number of plays. |
| **gameMode** | Method chosen by the experimenter to select the batter directions.<br />Possible values:<br />readSequence: application consider the parameter `sequ` - a proposed sequence;<br />ReadTree: application consider the given `tree` parameter to generate a sequence | All |
| **status** | Inform how the game had finish.<br />Possible values:<br />OK: the game was played until the end;<br />INTERRUPTED BY USER: the game was interrupted | All |

| waitedResult | optionChosen | correct | movementTime | decisionTime |
| 2 | 2 | True | 1.816672 | 1.816672 |
| 0 | 0 | True | 2.562738 | 2.562738 |
| 1 | 1 | True | 2.951607 | 2.951607 |
| 2 | 2 | True | 2.858088 | 2.858088 |
| 0 | 0 | True | 2.598892 | 2.598892 |
| 1 | 1 | True | 2.883987 | 2.883987 |
| 2 | 2 | True | 3.268978 | 3.268978 |
| 0 | 0 | True | 2.706853 | 2.706853 |
| 1 | 1 | True | 3.256875 | 3.256875 |
| 2 | 2 | True | 5.432883 | 5.432883 |
| 0 | 0 | True | 3.179348 | 3.179348 |
| 1 | 1 | True | 2.786004 | 2.786004 |

An example of result file content:

```
    game,_JG_
    playId,grupo1-v1
    playerAlias,josiperez,HP-HP_170130_182828_440
    totalPlays,12
    totalCorrect,12
    successRate,1
    gameMode, readSequence
    status, OK
    waitedResult,optionChosen,correct,movementTime,decisionTime
    2,2,True,1.816672,1.816672
    0,0,True,2.562738,2.562738
    1,1,True,2.951607,2.951607
    2,2,True,2.858088,2.858088
    0,0,True,2.598892,2.598892
    1,1,True,2.883987,2.883987
    2,2,True,3.268978,3.268978
    0,0,True,2.706853,2.706853
    1,1,True,3.256875,3.256875
    2,2,True,5.432883,5.432883
    0,0,True,3.179348,3.179348
    1,1,True,2.786004,2.786004
 ```

  <br />

##      
