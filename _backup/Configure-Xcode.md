To use the SDK in Xcode it is needed to add both the SDK library and it's dependencies. In the "Build Phases" section add the following to "Link Binary With Libraries" for **Xcode7** (using .tbd libraries).  

- AdSupport.framework
- SystemConfiguration.framework
- libsqlite3.tbd
- libz.tbd
- libGameAnalytics.a

![](http://public.gameanalytics.com/resources/images/sdk_doc/native_ios/xcode_libs.png?nocaching=2)

Using Swift?
------------
To use the SDK in a Swift project it is needed to add a **bridging header**. But don't worry - this is very easy.

Create a header file called **GameAnalytics-Bridging-Header.h** and add this line.
``` objective-c
#import "GameAnalytics.h"
```

In the **Build Settings** for the Xcode Swift project locate the section called "**Swift Compiler - General**" and the field "**Objective-C Bridging Header**". Add a link to the **GameAnalytics-Bridging-Header.h** file (path is relative to the .xcodeproj file). It should now work in Swift throughout the project.

![](http://public.gameanalytics.com/resources/images/sdk_doc/native_ios/swift_bridging.png?m=1)


Now you are ready to write some code!

  
[**NEXT &nbsp;→**](Using-the-SDK)
