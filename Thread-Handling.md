For the iOS platform almost every piece of the SDK code is run using a dedicated low-priority serial thread queue to avoid UI lag or sudden performance spikes.
```objective-c
 dispatch_queue_create("gameAnalyticsQueue", DISPATCH_QUEUE_SERIAL);
```

The queue will execute each task sequentially. If the SDK add several tasks to the queue then each will have to wait until it's turn. A task could be adding an event or submitting queued events.

Consider this example with 3 calls.

``` objective-c
// Objective-C
// Configure build version
[GameAnalytics configureBuild:@"alpha 0.1.0"];
// Initialize
[GameAnalytics initializeWithGameKey:@"12341234123412341234123412341234" gameSecret:@"1234123412341234123412341234123412341234"];
// Add Design event
[GameAnalytics addDesignEventWithEventId:@"Some:Event"];

// Swift
// Configure build version
GameAnalytics.configureBuild("alpha 0.1.0");
// Initialize
GameAnalytics.initialize(withGameKey: "12341234123412341234123412341234" gameSecret:@"1234123412341234123412341234123412341234")
// Add Design event
GameAnalytics.addDesignEvent(withEventId: "Some:Event")
``` 

The configureBuild is required to be called **before initialize** is completely finished. The design event call is required **after initialize** is finished. The queuing will make sure that each task is completely finished before proceeding to the next one.


  
[**NEXT &nbsp;→**](There-is-more!)
