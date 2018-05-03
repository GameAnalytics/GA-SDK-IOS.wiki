By default the SDK will handle session start/end **automatically**, but it is also possible to **manually control** this yourself.

 
> :warning: 
>  Be aware that the initialization will **always** automatically start the first session even with manual session handling.

 
## Automatic session handling
The automatic session handling will track the focused time the user is spending in your game - from game launch to the user leaving the game.

**session start**  
On iOS a new session will start once the SDK is initialized or when the game is **going to foreground**.

**session end**  
A session will end once the game is **going to background**.

 
## Manual session handling
You can enable/disable **manual session handling** if you wish to control when sessions end/start.  

``` obj-c 
// Objective-C
[GameAnalytics setEnabledManualSessionHandling:YES];

// Swift
GameAnalytics.setEnabledManualSessionHandling(true)
```

You will then need to call **endSession** and **startSession** at the appropriate times.  

> :warning: 
> With manual session handling it is recommended to also call **endSession** when the game event **going to background** is fired. This will ensure a correct session close when users click the home or on/off button.  

 
### endSession()  

``` obj-c 
// Objective-C
[GameAnalytics endSession];

// Swift
GameAnalytics.endSession()
```

This will end a session if:
- manual session handling is enabled
- a session **is active**
- SDK is initialized (initialize will start a session automatically)

 
### startSession()  

``` obj-c 
// Objective-C
[GameAnalytics startSession];

// Swift
GameAnalytics.startSession()
```

This will start a new session if:
- manual session handling is enabled
- SDK is initialized (initialize will start a session automatically)

If a current session is active then it will **end the current session and start a new one**.  

 
## Behind the scenes
This is what happens when the session is starting or ending.  

**Session start**
 1. Generate new session.
 2. Add a session start event (a "user" event).
 3. Start the periodic activation of submitting queued events.
 4. Next event submit will fix potential missing session_end from earlier sessions.

**Session end**
 1. Stop the periodic activation of submitting queued events.
 2. Add a session_end event.
 3. Submit queued events.

 
> :warning:  
> If you are deploying **testflight** builds then please note that user id's are handled a bit differently.
> The **testflight** environment is lacking any useful identifiers (they are random each app launch).
> The SDK will create a random user_id internally and use it for each app launch. If the game is removed and installed again, then a new user_id will be created though and it will register as a new user.
> Once it is deployed to the app store (or run locally on an actual device) it will track users (returning etc.) correctly.

  
[**NEXT &nbsp;→**](Event-Queue)
