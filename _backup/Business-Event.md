Business events are used to track in-game transactions using real money.

> :information_source:  
> Many games are hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.  


>:warning:
> Some configuration is needed before receipt validation will be active.  
> Please note that sandbox receipts will be flagged a **valid**.    
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation). 
  

Business event with receipt
-------------------------
When an in-app purchase is completed call the following method.
``` objective-c
 // Objective-C
 [GameAnalytics addBusinessEventWithCurrency:@"USD" amount:999 itemType:@"Weapon" itemId:@"SwordOfFire" cartType:@"Menu" receipt:**receipt string**];

 // Swift
 GameAnalytics.addBusinessEvent(withCurrency: "USD" amount:999 itemType:"Weapon" itemId:"SwordOfFire" cartType:"Menu" receipt:**receipt string**)
```



Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format.  [http://openexchangerates.org/currencies.json](http://openexchangerates.org/currencies.json) | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase.Max 10 unique values.| EndOfLevel
receipt          | base64 string  | The transaction receipt. Nil allowed. | nil


If the receipt is **nil** (or is an invalid receipt) then the GA servers will register that amount as **not validated**. 


In iOS objective-c you can get the receipt string like this (iOS7+).
```objective-c
 // Objective-C
 NSURL *receiptUrl = [[NSBundle mainBundle] appStoreReceiptURL];
 if (![[NSFileManager defaultManager] fileExistsAtPath:[receiptUrl path]]) {
     NSData *receiptData = [NSData dataWithContentsOfURL:receiptUrl];
     NSString *receipt = [receiptData base64EncodedStringWithOptions:0];
 }

 // Swift
 let receiptUrl = Bundle.main.appStoreReceiptURL?.path;
 if (!FileManager.default.fileExists(atPath: receiptUrl!)) {
     var receiptData:Data?
     do{
         receiptData = try Data.init(contentsOf: Bundle.main.appStoreReceiptURL!)
     }
     catch{
         print("ERROR: " + error.localizedDescription)
     }
     let receipt = receiptData?.base64EncodedString(options: Data.Base64EncodingOptions.init(rawValue: 0))
 }
```

For iOS6 you need the transaction object to get the receipt.
```objective-c
    // Objective-C
    NSData *receiptData = [transaction transactionReceipt];
    NSString *receipt = [receiptData base64Encoding];
```  


Business event with auto fetch receipt (iOS7+)
-------------------------
Using an alternative method it is possible to let the SDK **retrieve the receipt automatically** when called directly after a successful in-app purchase. The code performed by the SDK is identical (almost) to the objective-c example above for iOS7+.

> :warning:  
> Using this method on **iOS6.x** devices will cause the business event to be ignored. When supporting iOS6 you should retrieve and specify receipt manually.

``` objective-c
 // Objective-C
 [GameAnalytics addBusinessEventWithCurrency:@"USD" amount:999 itemType:@"Weapon" itemId:@"SwordOfFire" cartType:@"Menu" autoFetchReceipt: YES];

 // Swift
 GameAnalytics.addBusinessEvent(withCurrency: "USD" amount:999 itemType:"Weapon" itemId:"SwordOfFire" cartType:"Menu" autoFetchReceipt: true)
```  


Price (cents) and the currency ISO 4217 format
-------------------------
The amount is an integer with the price cent value. Basically this means multiplying the retrieved price with 100. Also the currency has to conform to the ISO 4217 format.  

In Objective-C you implement IAP using the [SKProduct](https://developer.apple.com/library/mac/documentation/StoreKit/Reference/SKProduct_Reference/) classes. When initializing you would call the **initWithProductIdentifiers** method using the **SKProductsRequest** and get a list of products (valid and invalid). Also when completing the actual purchase you should have the **SKProduct** object.

> :warning:  
> It is possible to use code frameworks that handle IAP flow (like [soom.la](http://soom.la/)) and thereby get this information from that code. Make sure the price is in cents and that the currency strings are returned as required. 

The code below demonstrates how to get price (cents) and currency from an SKProduct object called **skProduct**.

``` objective-c
    // Objective-C
    // price in cents + local currency
    NSNumberFormatter *numberFormatter = [[NSNumberFormatter alloc] init];
    [numberFormatter setLocale:skProduct.priceLocale];
    NSString *currency = [numberFormatter currencyCode];
    NSInteger priceInCents = [[skProduct.price decimalNumberByMultiplyingBy:[NSDecimalNumber decimalNumberWithString:@"100"]] intValue];

    // Swift
    // price in cents + local currency
    let numberFormatter = NumberFormatter.init()
    numberFormatter.locale = skProduct?.priceLocale
    let currency = numberFormatter.currencyCode
    let priceInCents = skProduct?.price.multiplying(by: 100)
```


> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

  
[**NEXT &nbsp;→**](Resource-Event)