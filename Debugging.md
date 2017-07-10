The SDK is designed to be as silent as possible and use very few resources. You will therefore not get much information by default in the Xcode console.  

We have 2 different debug log types that can be enabled / disabled independently.
* info log
* verbose log

Info log
-----------
Short messages will be output when enabled explaining when some action is being performed by the SDK. Sometimes cropping text / values to make it more readable.

Enable info log when implementing the SDK - remember to **turn it off** in production!
``` objective-c
 // Objective-C
 [GameAnalytics setEnabledInfoLog:YES];

 // Swift
 GameAnalytics.setEnabledInfoLog(true)
```

``` ShellSession
 Info/GameAnalytics: Add DESIGN event: {eventId:someEvent, value:0}
 Info/GameAnalytics: Add DESIGN event: {eventId:someOtherEvent, value:100}
 Info/GameAnalytics: Add ERROR event: {severity:info, message:This is some in}
```

Verbose Log
-------------
Console output when each event is added (all fields) in JSON string format. This is the data being submitted to the GA servers for each event.

Enable verbose log when troubleshooting events.
``` objective-c
 // Objective-C
 [GameAnalytics setEnabledVerboseLog:YES];

 // Swift
 GameAnalytics.setEnabledVerboseLog:YES(true)
```

This can result in a lot of text. When troubleshooting/debugging events it is therefore recommended to enable/disable when performing the action that need inspection.

Troubleshooting example.
``` objective-c
 // Objective-C
 // enable verbose log
 [GameAnalytics setEnabledVerboseLog:YES];
 // add event you need to troubleshoot / inspect
 [GameAnalytics addDesignEventWithEventId:@"Some:Event" value:@100];
 // disable verbose log 
 [GameAnalytics setEnabledVerboseLog:NO];

 // Swift
 // enable verbose log
 GameAnalytics.setEnabledVerboseLog:YES(true)
 // add event you need to troubleshoot / inspect
 GameAnalytics.addDesignEvent(withEventId: "Some:Event" value:100)
 // disable verbose log 
 GameAnalytics.setEnabledVerboseLog:YES(false)
```

  
[**NEXT &nbsp;→**](Verify-Implementation)
