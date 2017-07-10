Call this method to initialize using the **game key** and **game secret** for your game. 

``` objective-c
// Initialize (Objective-C)
[GameAnalytics initializeWithGameKey:@"[game key]" gameSecret:@"[secret key]"];

// Initialize (Swift)
GameAnalytics.initialize(withGameKey: "[game key]", gameSecret: "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

  
## Session
Once initialize is called it will **start the first session** and automatically handle session changes based on activity events. Read more about sessions [here](Session-Handling) including **manual session handling**.


## Example
Below is common example of the code placed in the **AppDelegate** class.

**Objective-C:**
``` objective-c  
 #import "GameAnalytics.h"

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    // ... other code from your project ...

    // Enable implementation log (disable in production)
    [GameAnalytics setEnabledInfoLog:YES];
    [GameAnalytics setEnabledVerboseLog:YES];

    // Set build version
    [GameAnalytics configureBuild:@"0.1.0"];

    // Set available virtual currencies and item types
    [GameAnalytics configureAvailableResourceCurrencies:@[@"gems", @"gold"]];
    [GameAnalytics configureAvailableResourceItemTypes:@[@"boost", @"lives"]];

    // Set available custom dimensions
    [GameAnalytics configureAvailableCustomDimensions01:@[@"ninja", @"samurai"]];
    [GameAnalytics configureAvailableCustomDimensions02:@[@"whale", @"dolphin"]];
    [GameAnalytics configureAvailableCustomDimensions03:@[@"horde", @"alliance"]];

    // Initialize
    [GameAnalytics initializeWithGameKey:@"[game key]" gameSecret:@"[secret key]"];
    
    return YES;
}
```

**Swift:**
``` swift  
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

    // ... other code from your project ...

    // Enable implementation log (disable in production)
    GameAnalytics.setEnabledInfoLog(true);
    GameAnalytics.setEnabledVerboseLog(true);

    // Set build version
    GameAnalytics.configureBuild("0.1.0");

    // Set available virtual currencies and item types
    GameAnalytics.configureAvailableResourceCurrencies(["gems", "gold"]);
    GameAnalytics.configureAvailableResourceItemTypes(["boost", "lives"]);

    // Set available custom dimensions
    GameAnalytics.configureAvailableCustomDimensions01(["ninja", "samurai"]);
    GameAnalytics.configureAvailableCustomDimensions02(["whale", "dolphin"]);
    GameAnalytics.configureAvailableCustomDimensions03(["horde", "alliance"]);

    // Initialize
    GameAnalytics.initialize(withGameKey:"[game key]", gameSecret:"[secret key]");
    
    return YES;
}
```

It is important at this stage that you make sure the initialisation is done correctly. You can verify this by looking after logs tagged with GameAnalytics that confirm events are being sent. Read more about printing info and verbose logs [here](https://github.com/GameAnalytics/GA-SDK-IOS/wiki/Debugging).

  
[**NEXT &nbsp;→**](iMessage-Games)