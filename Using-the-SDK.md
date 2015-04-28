Now we should be ready for adding code to activate the SDK! 

1. configuration
2. initialization
3. adding events or changing dimensions

The **configuration** and **initialization** steps should be called inside the common iOS method **applicationDidFinishLaunchingWithOptions** located in the **AppDelegate** class.

<br>
Once step 1+2 are called you can add events at different parts of the game code where some relevant action is happening.

<br>
Remember to import the GameAnalytics.h file whenever you need to call the SDK.
``` objective-c
 #import "GameAnalytics.h"
```

<br><br>
[**NEXT &nbsp;→**](Configuration)
