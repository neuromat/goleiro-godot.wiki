* [Tutorial](#tutorial)
* [Configuration files](#configuration-files)
* [Result files](#result-files)
<br />

##      

<br />
## Tutorial

<br />

##      


## Configuration Files
  <ul>
  * Where they are
  * Teams
  * Specification for each team

| **Parameter** | Meaning | Game |
| --------- | ------- | ---- |
|**id**|Name that identifies the characteristics of the game phase; if one parameter it is changed after to start an experiment its better to create a new team with a new id to avoid to compare different situations at the same experiment. | Goalkeeper |
|**limitPlays**| Number of plays to complete the game phase. | Goalkeeper |
|**choices**| Number of choices that the player has playing the game; for now the game is prepared to accept three choices: to defend the goal at left, center and at right. | Goalkeeper |
|**depth**|2| Goalkeeper |
|**limitValue**|80| Goalkeeper |
|**readSequ**|false| Goalkeeper |
|**sequ**|2210221200102210221200102212001022102210| Goalkeeper |
|**states**|[|  Goalkeeper |
|{ path|00, probEvent0| 0, probEvent1|1}|
|{ path|10, probEvent0| 0, probEvent1|0}|
|{ path|20, probEvent0| 1, probEvent1|0}|
|{ path| 1, probEvent0|.7, probEvent1|0}|
|{ path|02, probEvent0| 0, probEvent1|0}|
|{ path|12, probEvent0| 1, probEvent1|0}|
|{ path|22, probEvent0| 0, probEvent1|1}|
|]|
|**bmSequ**|012| Warming-up with or without time |
|**bmLimitPlays**|5| Warming-up with or without time |
|**bmReadSequ**|false| Warming-up with or without time |
|**bmMinHits**|2 | Warming-up with or without time |
|**mdSequ**|0021| Memory Game |
|**mdLimitPlays**|4 | Memory Game |
|**mdReadSequ**|false| Memory Game |

An example of file specification:

```
    {"id":"grupo1-v2",
     "limitPlays":"40",
     "choices":"3",
     "depth":"2",
     "limitValue":"80",
     "readSequ":"false",
     "sequ":"2210221200102210221200102212001022102210",
     "states":[
        { "path": "00", "probEvent0":  "0", "probEvent1": "1"},
        { "path": "10", "probEvent0":  "0", "probEvent1": "0"},
        { "path": "20", "probEvent0":  "1", "probEvent1": "0"},
        { "path":  "1", "probEvent0": ".7", "probEvent1": "0"},
        { "path": "02", "probEvent0":  "0", "probEvent1": "0"},
        { "path": "12", "probEvent0":  "1", "probEvent1": "0"},
        { "path": "22", "probEvent0":  "0", "probEvent1": "1"}
        ],
     "bmSequ": "012",
     "bmLimitPlays": "5",
     "bmReadSequ": "false",
     "bmMinHits": "2", 
     "mdSequ":"0021",
     "mdLimitPlays": "4", 
     "mdReadSequ": "false"
    }
```

  </ul>

##      

## Result Files
  <ul>
  * Where they are
  * File name
<br>
Plays_JG_grupo1-v1_HP-HP_170130_182828_440.csv
  <br />

  * Content
  <br />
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

  </ul>

##      
