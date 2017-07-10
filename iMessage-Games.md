You can adapt the SDK to track iMessage extension apps. Due to the nature of extension apps the initializing phase needs to be nested under an initialize check in the `viewDidLoad` method in the `MessagesViewController.m`  (or `MessagesViewController.swift` for Swift) script.

#### Objective-C
First declare this bool in `MessagesViewController.h` as in the following example:

```objective-c
@interface MessagesViewController : MSMessagesAppViewController{
    bool GA_started;
}
```

Now open the `MessagesViewController.m` script and initialize the SDK.

```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
    if(!GA_started){
        // Do any additional GameAnalytics setup here (custom dimensions, enable/disable logging etc).
        //..
        [GameAnalytics initializeWithGameKey:@"[game key]" gameSecret:@"[secret key]"];
    }
    GA_started = YES;
}
```

Remember to import the `GameAnalytics.h` header.

#### Swift
```swift
class MessagesViewController: MSMessagesAppViewController {

// other part of class

var GA_started:Bool = false

override func viewDidLoad() {
    super.viewDidLoad()
    if(!GA_started){
        // Do any additional GameAnalytics setup here (custom dimensions, enable/disable logging etc).
        //..
        GameAnalytics.initialize(withGameKey:"[game key]", gameSecret:@"[secret key]");
    }
    GA_started = true;
}

// rest of class
}
```

> :bulb:  
> The SDK tracks the activity within your extension; if your extension contains multiple games then we suggest to track the custom activity of each game using [design events](Design).
>
> If your extension has multiple games we suggest recording the session time locally and sending it as a value attached to a design event.

&nbsp;

[**NEXT &nbsp;→**](About-Events)