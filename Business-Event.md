Business events are used to track in-game transactions using real money.

Jailbroken devices can pollute this metric and we therefore provide **receipt validation**. Submit the receipt with the event and the GA servers will then validate the transaction. 

<!--
>:information_source: <br>
> For more information on purchase validation read [here](www.gameanalytics.com) TODO. 
-->
Business event with receipt
-------------------------
When an in-app purchase is completed you should call the following method to add a business event.
``` objective-c
 [GameAnalytics addBusinessEventWithCurrency:@"USD" amount:999 itemType:@"Weapon" itemId:@"SwordOfFire" cartType:@"Menu" receipt:**receipt string**];
```

<br>

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase. | EndOfLevel
receipt          | base64 string  | The transaction receipt. Nil allowed. | nil

<br>
If the receipt is **nil** (or is an invalid receipt) then the GA servers will register that amount as **not validated**. 

<br>
In iOS objective-c you can get the receipt string like this.
```objective-c
 NSURL *receiptUrl = [[NSBundle mainBundle] appStoreReceiptURL];
 if (![[NSFileManager defaultManager] fileExistsAtPath:[receiptUrl path]]) {
     NSData *receiptData = [NSData dataWithContentsOfURL:receiptUrl];
     NSString *receipt = [receiptData base64EncodedStringWithOptions:0];
 }
```


Business event with auto fetch receipt
-------------------------
Using an alternative method the SDK will attempt to **retrieve the receipt automatically** when called directly after a successful in-app purchase. The code performed by the SDK is identical (almost) to the objective-c example above.
``` objective-c
 [GameAnalytics addBusinessEventWithCurrency:@"USD" amount:999 itemType:@"Weapon" itemId:@"SwordOfFire" cartType:@"Menu" autoFetchReceipt: YES];
```

<br>
> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Resource Event)