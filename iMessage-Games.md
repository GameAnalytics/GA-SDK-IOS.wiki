You can adapt the SDK to track iMessage extension apps. Due to the nature of extension apps the initializing phase needs to be nested under an initialize check in the `viewDidLoad` method in the `MessagesViewController.m` script.

First declare this bool in `MessagesViewController.h` as in the following example:

```objective-c
#import <Messages/Messages.h>

@interface MessagesViewController : MSMessagesAppViewController{
    bool GA_started;
}

@end
```

Now go to `MessagesViewController.m` script and initialize the SDK.

```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
    if(!GA_started){
        // Do any additional GameAnalytics setup here (custom dimensions, enable/disable logging etc).
        
        //'iOS iMessage Test' game_id = 31879
        [GameAnalytics initializeWithGameKey:@"bd624ee6f8e6efb32a054f8d7ba11618" gameSecret:@"7f5c3f682cbd217841efba92e92ffb1b3b6612bc"];
    }
    GA_started = YES;
}
```

Remember to import the `GameAnalytics.h` header.

> :bulb:  
> The SDK tracks activity within your extension. If your extension contains multiple games than we suggest to track the custom activity for each game using [design events](Design).
> If your extension has multiple games we suggest recording the session time locally and sending it as a value attached to a design event.

&nbsp;

[**NEXT &nbsp;→**](About-Events)