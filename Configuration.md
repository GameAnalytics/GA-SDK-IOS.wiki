The **configuration phase** happens **before initialization** is called. The available options are listed here.
- build
- list of available (allowed) custom dimensions
- list of available (allowed) resource currencies
- list of available (allowed) resource item types

<br>
**Build**

Build is used to specify the current version of your game. Specify it using a string. Recommended to use a 3 digit version like [major].[minor].[patch] 
``` objective-c
 // Set build version
 [GameAnalytics configureBuild:@"alpha 0.1.0"];
```

<br>
**Specifying allowed values**

For certain types it is required to define a whitelist containing possible unique values during the configuration phase. When the SDK is being used (after initialization) **only the specified values** will be allowed. **20** values are allowed for each list.

<br>
> :information_source: <br>
> Processing many unique dimension values can be taxing on our servers. A few games can seriously increase our cost and stability due to an ill conceived implementation. We will block games if too many unique dimension values are submitted. Therefore we have this requirement in the SDK to guide users into planning their dimension values.

<br>
``` objective-c
 [GameAnalytics configureAvailableResourceCurrencies:@[@"gems", @"gold"]];
 [GameAnalytics configureAvailableResourceItemTypes:@[@"boost", @"lives"]];

 // Set available custom dimensions
 [GameAnalytics configureAvailableCustomDimensions01:@[@"ninja", @"samurai"]];
 [GameAnalytics configureAvailableCustomDimensions02:@[@"whale", @"dolphin"]];
 [GameAnalytics configureAvailableCustomDimensions03:@[@"horde", @"alliance"]];
```
<!--
**Engine Version**

If you use an engine framework (like [Cocos2d](http://cocos2d.org/)) then it is possible to specify this here.
``` objective-c
 // Set engine version
 [GameAnalytics configureEngineVersion:@"cocos2d 2.2.6"];
```
-->
<br><br>
[**NEXT &nbsp;→**](Initializing)
