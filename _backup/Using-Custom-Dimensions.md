GameAnalytics support the use of 3 custom dimensions.

* Custom01
* Custom02
* Custom03

During the game it is possible to set the **active** value for each custom dimension dynamically. Once a dimension is set it will be **persisted** across sessions/game-start and automatically be added to these event categories.
* Business
* Resource
* Progression

Setting each custom dimension.
``` objective-s
 // Objective-C
 [GameAnalytics setCustomDimension01:@"ninja"];
 [GameAnalytics setCustomDimension02:@"dolphin"];
 [GameAnalytics setCustomDimension03:@"horde"];

 // Swift
 GameAnalytics.setCustomDimension01("ninja")
 GameAnalytics.setCustomDimension02("dolphin")
 GameAnalytics.setCustomDimension03("horde")
```

Field            | Type    | Description | Example
:---------------- | :------- | :------------- | :-----------
customDimension  | string  | One of the available dimension values set in the [configuration phase](Configuration). Will persist cross session. Set to nil to reset. | ninja

To reset a custom dimension during a session simply set the dimension name to `nil`. For instance, to reset the custom dimension 01 the following call needs to be written:

```
// Objective-C
[GameAnalytics setCustomDimension01:nil];

// Swift
GameAnalytics.setCustomDimension01(nil)
```

 
> :information_source:  
> Read more about custom dimensions [here](http://www.gameanalytics.com/docs/custom-dimensions).

  
[**NEXT &nbsp;→**](User-Information)