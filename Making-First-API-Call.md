## Overview
This tutorial goes through the steps to create a simple iOS application for Kintone.

This iOS application will have two screens - one for setting credentials, and another for displaying data from a Kintone App.

+ Login Page
![Login Page](images/login_page.png)


+ Display Page
![Display Page](images/display_page.png)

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

![Drap component](images/STEP1_dragcomponents.png)

#### Connect the UI elements to the ViewController class
Open the `Assistant Editor`. 2 small screens will be displayed, with the left one displaying `Main.storyboard` and the right one displaying the `ViewController.h` file.

![Open assistant editor](images/STEP1_openAssistantEditor.png)

Open `ViewController.h`, and insert `#import <kitone/kintone.h>` into the editor.

Select a Text field, hold the `control` key, and drag and drop the Text field into `ViewController.h` to make an outlet connection.

![Component and code](images/STEP1_components_and_code.gif)

Continue this process for the other four Text fields.

After that, select the Button field, hold the `control` key, and drag and drop the Text field into `ViewController.h`.

Choose the Connection type as `Action`, and Type as `UIButton` to handle touch events.

![Component and code 2](images/STEP1_components_and_code2.gif)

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

![add code step 2](images/step2_addcode.PNG)

### Step 3: Query the data

:information_source: The Kintone framework uses the KintoneAPI object for making REST API calls to the Kintone domain.

:information_source: The requests are made asynchronously, and are pushed to a thread queue to be handled one by one.

:information_source: Success/failure blocks provided by the Kintone framework are to be used to handle requests.


Add the below codes to query data from the Kintone domain.
+ `ViewController.m`
```objective-c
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

+ `ViewController.m`
```objective-c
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

![add code step 3](images/step3_addcode.PNG)


### Step 4: Create the data display page
#### Create the UI
+ Select the `test` project, then `Main.storyboard`. Drag the `Table View Controller` element to the storyboard next to the `View Controller`.
+ Select `Table View Controller`, click to the `Table Cell` element, select the `Attribute` tab and fill in the `Identifier` field with the value `cell`.

![create the ui](images/step4_createtheUI.gif)

#### Create a segue transition from the View Controller to the Table View Controller
+ Select the `View Controller`. Click the top yellow circle icon, hold the `Control` key and drag the mouse to the `Table View Controller`.
+ A popup will show a list of options - choose the value `Present modally`.
Name the new segue `showData`

![create the transition](images/step4_createaseguetransition_sm.gif)

#### Create the Table View Controller class
+ Select `File` -> `New` -> `File...` -> `Cocoa Touch Class` to create a new class to handle the `Table View Controller` page.
+ Choose `UITableViewController` for the `Subclass of` option.
+ In the `Main.storyboard`, select the `Table View Controller` element, click the `Identity` tab and choose `TableViewController` (the name of the newly created class).

![create table controller class](images/step4_cr_tbl_vie_ctrl_clss_sml.gif)


### Step 5: Display the data
#### Prepare data fields in the TableViewController class
Create fields to store data:

+ TableViewController.h
```objective-c
#import <UIKit/UIKit.h>
#import <kintone/kintone.h>
 
@interface TableViewController : UITableViewController
@property (strong, nonatomic) NSArray *data;
@property (weak, nonatomic) NSString *fieldCode;
@end
```

+ ViewController.h
```objective-c
...
@property (weak, nonatomic) NSArray *records;
@end
```

Create setter and getter methods for the fields:
+ TableViewController.m
```objective-c
...
@implementation TableViewController
@synthesize data, fieldCode;
...
```

+ ViewController.m
```objective-c
...
@implementation ViewController
@synthesize records;
...
```

#### Transition the page from ViewController to TableViewController with data

Prepare passing the record data to the `TableViewController` when the transition occurs:
+ ViewController.m
```objective-c
- (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
{
    if ([[segue identifier] isEqualToString:@"showData"])
    {
        TableViewController *dataController = [segue destinationViewController];
 
        [dataController setData:self.records];
        [dataController setFieldCode:_fieldCode.text];
    }
}
```

Transition to the ViewController when the query succeeds:
+ ViewController.m
```objective-c
- (void)getData:(KintoneAPI*)kintoneAPI
  withFieldCode:(NSString*)fieldCode
{
    CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
        NSLog(@"Success");
        [self setRecords:JSON[@"records"]];
        [self performSegueWithIdentifier:@"showData" sender:self];
    };
...
```

#### Display the data list in TableViewController
Modify `numberOfSectionsInTableView` and `numberOfRowsInSection` as below:
+ TableViewController.m
```objective-c
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView {
    return 1;
}
 
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return [self.data count];
}
```

Uncomment the `cellForRowAtIndexPath` method, and then modify as below:
```objective-c
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
 
    NSDictionary *dict = [self.data objectAtIndex:indexPath.row][self.fieldCode];
    cell.textLabel.text = dict[@"value"];
 
    return cell;
}
```

## Run The App
Build and run the iOS App.

After inserting the domain data, credentials, the target Kintone App ID and the target field code, click on the Get Data button.

The iOS App should retrieve all data stored in the specified field of the specified Kintone App, and display it in a table.

![Built app](images/buildapp.png)

<img src="images/credentials.png" alt="Credential screen" style="width:400px"><img src="images/testrun2.png" alt="detail screen" style="width:400px">