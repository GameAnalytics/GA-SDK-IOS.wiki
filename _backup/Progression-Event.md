Progression events are used to track **attempts at completing** some part of a game (level, area). A defined area follow a 3 tier hierarchy structure (could be world:stage:level) to indicate what part of the game the player is trying to complete.

When a player is starting a progression attempt a **start** event should be added. 
When the player then finishes the attempt a **fail** or **complete** event should be added along with a score if needed.

Add a progression **start** event.
``` objective-c
 // Objective-C
 [GameAnalytics addProgressionEventWithProgressionStatus:GAProgressionStatusStart progression01:@"world01" progression02:@"stage01" progression03:@"level01"];

 // Swift
 GameAnalytics.addProgressionEvent(with: GAProgressionStatusStart progression01:"world01" progression02:"stage01" progression03:"level01")
```

Add a progression **start** event using only Progression1.
``` objective-c
 // Objective-C
 [GameAnalytics addProgressionEventWithProgressionStatus:GAProgressionStatusStart progression01:@"world01" progression02:nil progression03:nil];

 // Swift
 GameAnalytics.addProgressionEvent(with: GAProgressionStatusStart progression01:"world01" progression02:nil progression03:nil)
```

Add a progression **complete** event with or without score.  
``` objective-c
 // Objective-C
 [GameAnalytics addProgressionEventWithProgressionStatus:GAProgressionStatusComplete progression01:@"world01" progression02:@"stage01" progression03:@"level01" score:15000];

 // Swift
 GameAnalytics.addProgressionEvent(with: GAProgressionStatusComplete progression01:"world01" progression02:"stage01" progression03:"level01" score:15000)
```

It is not required to use all 3 if your game does not have them. 
* progression01
* progression01 and progression02
* progression01 and progression02 and progression03

 

Field         | Type     | Description | Example
:------------ | :------- | :------------- | :-----------
progressionStatus    | enum     | Status of added progression | GAProgressionStatusStart GAProgressionStatusFail GAProgressionStatusComplete
progression01        | string   | Required progression location. | World01 
progression02        | string   | Not required. Use if needed. | Stage01
progression03        | string   | Not required. Use if needed. | Level01
score                | integer  | An optional score when a user **completes** or **fails** a progression attempt. | 1023

 
> :information_source:  
> For more information on the progression event go [here](http://www.gameanalytics.com/docs/ga-data/).

  
[**NEXT &nbsp;→**](Error-Event)