## Overview
This tutorial goes through the steps to create a simple iOS application for Kintone.

This iOS application will have two screens - one for setting credentials, and another for displaying data from a Kintone App.


## Setup The Environment
Create a new `Single View Application` from `File` -> `New` -> `Project` -> `Single View App`.

Follow the [Getting Started](https://github.com/kintone/ios-sdk/wiki/Getting-Started) tutorial and add the Kintone framework, bundle and dependencies.


## Create The iOS Application
### Step 1: Create the Login page
#### Build the UI elements
Select `Main.storyboard` and create the following using the drag and drop interface:
+ Five Labels displaying Domain, Username, Password, App ID and Field Code.
+ Five Text fields under each label.
+ A Button field.

#### Connect the UI elements to the ViewController class
Open the `Assistant Editor`. 2 small screens will be displayed, with the left one displaying `Main.storyboard` and the right one displaying the `ViewController.h` file.

Open `ViewController.h`, and insert `#import <kitone/kintone.h>` into the editor.
Select a Text field, hold the `control` key, and drag and drop the Text field into `ViewController.h` to make an outlet connection.

Continue this process for the other four Text fields.
After that, select the Button field, hold the `control` key, and drag and drop the Text field into `ViewController.h`. Choose the Connection type as `Action`, and Type as `UIButton` to handle touch events.

The code in `ViewController.h` should result as below:

```objective-c
#import <UIKit/UIKit.h>
#import <kintone/kintone.h>
 
@interface ViewController : UIViewController
 
@property (weak, nonatomic) IBOutlet UITextField *domain;
@property (weak, nonatomic) IBOutlet UITextField *username;
@property (weak, nonatomic) IBOutlet UITextField *password;
@property (weak, nonatomic) IBOutlet UITextField *appId;
@property (weak, nonatomic) IBOutlet UITextField *fieldCode;
 
- (IBAction) getRecords:(UIButton *)sender;
 
@end
```

### Step 2: Initialize the KintoneAPI object for using the Kintone REST API
Add the below function for registering credential information:

+ `ViewController.m`
```objective-c
- (CBCredential*)createCredentialWithDomain:(NSString*)domain
                                   username:(NSString*)username
                                   password:(NSString*)password
{
    CBCredential *credential = [[CBCredential alloc] initWithDomain:domain user:username];
    // set password
    CBError *error = nil;
    if (![credential setPassword:password error:&error]) {
        UIAlertView *alert = [error alertView];
        [alert show];
    }
    // basic authentication
    [credential setBasicAuthUser:username error:nil];
    [credential setBasicAuthPassword:password error:nil];
    return credential;
}
```

Add the below method to use the Kintone API:
+ `ViewController.m`
```objective-c
- (KintoneAPI*)connectWithCredential:(CBCredential*)credential
                               appId:(NSString*)appId
{
    KintoneSite *kintoneSite = [[KintoneSite alloc] initWithCredential:credential];
    KintoneApplication *kintoneApplication = [kintoneSite kintoneApplication:[appId intValue]];
    return kintoneApplication.kintoneAPI;
}
```

### Step 3: Query the data

```
+ The Kintone framework uses the KintoneAPI object for making REST API calls to the Kintone domain.
+ The requests are made asynchronously, and are pushed to a thread queue to be handled one by one.
+ Success/failure blocks provided by the Kintone framework are to be used to handle requests.
```

Add the below codes to query data from the Kintone domain.
+ `ViewController.m`
```
- (void)getData:(KintoneAPI*)kintoneAPI
  withFieldCode:(NSString*)fieldCode
{
    CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
        NSLog(@"Success");
    };
    CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
        UIAlertView *alert = [error alertView];
        [alert show];
    };
    [kintoneAPI records:@[fieldCode] query:@"" success:success failure:failure queue:[CBOperationQueue sharedConcurrentQueue]];
}
```

```
- (IBAction)getRecords:(UIButton *)sender
{
    NSString *domain = _domain.text;
    NSString *username = _username.text;
    NSString *password = _password.text;
    NSString *appID = _appId.text;
    NSString *fieldCode = _fieldCode.text;
 
    CBCredential *credential = [self createCredentialWithDomain:domain username:username password:password];
    KintoneAPI *kintoneAPI = [self connectWithCredential:credential appId:appID];
    [self getData:kintoneAPI withFieldCode:fieldCode];
}
```


## Run The App
Build and run the iOS App.

After inserting the domain data, credentials, the target Kintone App ID and the target field code, click on the Get Data button.

The iOS App should retrieve all data stored in the specified field of the specified Kintone App, and display it in a table.