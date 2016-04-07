Sessions are the concept of a user spending focused time on your game - from game start to the user leaving the game.

On iOS a new session will start once the game is launched (or when the app is "going to foreground"). A session will end once the game is "going to background".

**Session start**
 1. Generate new session.
 2. Add a session start event ("user" event).
 3. Start the periodic activation of submitting queued events.
 4. Next event submit will fix potential missing session_end from earlier sessions.

**Session end**
 1. Stop the periodic activation of submitting queued events.
 2. Add a session_end event.
 3. Run a background task to submit queued events.


<br>
> :warning: <br>
> If you are deploying **testflight** builds then please note that user id's are handled a bit differently.
> The **testflight** environment is lacking any useful identifiers (they are random each app launch).
> The SDK will create a random user_id internally and use it for each app launch. If the game is removed and installed again, then a new user_id will be created though and it will register as a new user.
> Once it is deployed to the app store (or run locally on an actual device) it will track users (returning etc.) correctly.

<br><br>
[**NEXT &nbsp;→**](Event Queue)
