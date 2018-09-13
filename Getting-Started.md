This Wiki is based on Xcode version 9.2

## 1) Create a new project
In Xcode, select `File` > `New` > `Project`. Then choose an appropriate iOS application.

![Add linkder flag](images/gettingstarted_step1.png)

In this Wiki, we will name the project "test".

![Add linkder flag](images/gettingstarted_step1b.png)

## 2) Set the deployment version
Select the `test` project, select the `General` tab, and set the `Deployment Target` to 11.2 or later.

![Add linkder flag](images/gettingstarted_step2.png)


## 3) Download necessary files
Download the following files from this [this link](https://github.com/kintone/ios-sdk/tree/master/kintoneSDK/Framework):

+ Framework: `kintone.<version>.zip`
+ Wording source file: `kintoneResources.bundle.zip`

![Add linkder flag](images/gettingstarted_step3.png)


## 4) Add a framework to the project
Extract `kintone.<version>.zip` which was downloaded in step 3.

Select the `test` project, select the `Build Phases` tab, and open the `Link Binary With Libraries` option.

Click the + button, select `Add Other...` and search for the extracted `kintone.framework` folder. Click `Open` to add the framework.

![Add linkder flag](images/gettingstarted_step4.png)

Next, click the `Build Settings` tab, open the `Search Path` option, then the `Framework Search Paths` option.

Add the full path of the folder which is the direct parent of the `kintone.framework` folder.

![Add linkder flag](images/gettingstarted_step4b.png)


## 5) Add resource file to project
Extract `kintoneResources.bundle.zip` which was downloaded in step 3.

Select the `test` project, select the` Build Phases` tab, and open the `Copy Bundle Resources` option.

Click the + button, select `Add Other...` and search for the extracted `kintoneResources.bundle` folder. Click `Open` to add the resource file.

![Add linkder flag](images/gettingstarted_step5.png)


## 6) Add the necessary frameworks
The Kintone SDK uses some iOS frameworks, which must be added to the project.

Select the `test` project, select the `Build Phases` tab, and open the `Link Binary With Libraries` option.

Click the + button and add the following libraries:

+ MobileCoreServices.framework
+ Security.framework.
+ SystemConfiguration.framework

![Add linkder flag](images/gettingstarted_step6.png)


## 7) Add a linker flag
`kintone.framework` extends default iOS classes, which must be added as a linker flag.

Select the `test` project, select the `Build Settings` tab, and open the `Other Linker Flags` option.

Add flags with the following value `-ObjC -all_load`.

![Add linkder flag](images/gettingstarted_step7.png)


## 8) Import kintone SDK framework
Write `#import <kintone/kintone.h>` if needed and use it.