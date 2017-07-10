During the game it is possible to set information about your users that will then be annotated to all other events.

* gender
* Facebook ID
* birthyear (age)

> :information_source: 
> These user values will persist cross session/game-launch. 
> Set them to nil to reset.

 
Set gender.
``` objective-c
 // Objective-C
 [GameAnalytics setGender:@"female"];
 
 // Swift
 GameAnalytics.setGender("female")
```

Set birthyear.
``` objective-c
 // Objective-C
 [GameAnalytics setBirthYear:1980];

 // Swift
 GameAnalytics.setBirthYear(1980)
```

Set Facebook ID.
``` objective-c
 // Objective-C
 [GameAnalytics setFacebookId:@"123456789012345"];

 // Swift
 GameAnalytics.setFacebookId("123456789012345")
```

 

Field        | Type     | Description | Example 
:------------| :------- | :------------- | :---------
gender       | string   | Gender of player. | female,  male
birthYear    | integer   | The year the player was born. | 1980
facebookId   | string   | Facebook Id of the player. | 123456789012345

<!--
 
> :information_source:  
> Read more about user information [here](www.gameanalytics.com)
-->
  
[**NEXT &nbsp;→**](Debugging)