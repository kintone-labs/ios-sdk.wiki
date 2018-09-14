## Credential information (`CBCredential`)

You set the authentication information to `CBCredential`. By using `CBCredential`, the information such as password is saved in `Keychain` and kintone API can be called easily as well.

```objective-c
CBCredential *credential = [[CBCredential alloc] initWithDomain:@"yourdomain.cybozu.com" username:@"yourname"];
 
// set password
CBError *error = nil;
if (![credential setPassword:@"yourpassword" error:&error]) {
    UIAlertView *alert = [error alertView];
    [alert show];
}
 
// basic authentication
[credential setBasicAuthUser:@"basicAuthUser" error:nil];
[credential setBasicAuthPassword:@"basicAuthPassword" error:nil];
 
// client certificate (optional)
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumenntDirectory, NSUserDomainMask, YES);
NSString *baseDir = ([paths count] > 0) ? [paths objectAtIndex:0] : nil;
NSString *certFile = [baseDir stringByAppendingPathComponent:@"yourCert.pfx"];
[credential importClientCertificateWithPath:certFile password:@"certFilePassword" error:nil];
```

## Domain, kintone application(KintoneSite, KintoneApplication)
By passing `CBCredential` with contains authentication information to `KintoneSite`, you can control the authentication on domains.

APIS can be called for each kintone application by using instances of `KintoneApplication` which can be retrieved from `KintoneSite`.

```objective-c
KintoneSite *kintoneSite = [[KintoneSite alloc] initWithCredential:credential];
KintoneApplication *kintoneApplication = [kintoneSite kintoneApplication:123];
```

## Kintone API General (`KintoneAPI`)

The API only support asynchronous. You should write the success/failure block to process the result.

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    [CBLog logVerbose:@"success"];
};
 
CBNetworkingFailureBlockJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    [CBLog logVerbose:@"failure"];
 
    // show error dialog to the screen
    UIAlertView *alert = [error alertView];
    [alert show];
};
 
[kintoneApplication.kintoneAPI record:1 success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## Retrieving records
The result json date can be parsed to `KintoneRecord` object. Value of each field can be retrieved as `KintoneField`.

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
   KintoneRecord *record = [KintoneRecord kintoneRecordFromJSON:JSON];
 
   // Show all retrieved field
   for (id key in record.fields.keyEnumerator) {
       KintoneField *field = (KintoneField*)record.fields[key];
       [CBLog logVerbose:@"key=%@, value=%@", key, field.value];
   }
 
   // Show the record number
   [CBLog logVerbose:@"record number = %@", record.recordNumber.value];
};
 
CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON)) {
CBNetworkingFailureBlockJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    [CBLog logVerbose:@"failure"];
 
    // show error dialog to the screen
    UIAlertView *alert = [error alertView];
    [alert show];
}
 
[kintoneApplication.kintoneAPI record:1 success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## Add Records

```objective-c
// In this example, a new KintoneField instance was created, but you can use a KintoneField object that was retrieved from KintoneRecord.
 
// single line text field
CBError *error1 = nil;
NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
                             @"code" : @"Single_line_text"};
KintoneField *field1 = [[KintoneField alloc] initWithProperties:properties];
// If properties of field is set correctly, you can check the value illegally by settingValue in KintoneField
BOOL ret1 = [field1 setValue:@"test" error:&error1];
 
// radio button field
CBError *error2 = nil;
properties = @{@"type"    : [KintoneField fieldTypeNameForFieldType:KintoneRadioButtonFieldType],
               @"code"    : @"Single_choice",
               @"options" : @[@"sample1", @"sample2"]};
KintoneField *field2 = [[KintoneField alloc] initWithProperties:properties];
BOOL ret2 = [field2 setValue:@"sample2" error:&error2];
 
if (ret1 && ret2) {
    KintoneRecord *record = [KintoneRecord new];
    [record addField:field1];
    [record addField:field2];
 
    CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
        //
    };
    CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
        //
    };
 
    [kintoneApplication.kintoneAPI insertWithRecord:record success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
} else {
    // validation error
}
```

### Update records

Updating records is almost similar to adding records. 

The record number which will be updated is required as an additional argument.

```objective-c
[kintoneApplication.kintoneAPI update:1
                                   record:record
                                  success:success
                                  failure:failure
                                    queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## Retrieving records in bulk request

You can use `KintoneQuery` to verify the query statement.

The received json data can be retrieved as `NSArray` of `KintoneRecord` by `KintoneRecord` + `kintoneRecordsFromJSON`

```objective-c
// single line text field
NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
                             @"code" : @"Single_line_text"};
KintoneField *field1 = [[KintoneField alloc] initWithProperties:properties];
 
// radio button field
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneRadioButtonFieldType],
               @"code" : @"Single_choice"};
KintoneField *field2 = [[KintoneField alloc] initWithProperties:properties];
 
// Generate the following query
// (Single_line_text = "test") and (Single_choice in ("sample2"))
KintoneQuery *q = [KintoneQuery new];
[q where:
    [q and:
        [q eq:field1 value:@"test"],
        [q in:field2 value:@[@"sample2"]], nil
    ]
];
[q limit:1];
[q offset:1];
 
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    NSArray *records = [KintoneRecord kintoneRecordsFromJSON:JSON];
};
CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    //
};
 
[kintoneApplication.kintoneAPI recordsWithFields:@[field1] query:q.kintoneQuery success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## Add records in bulk request

Adding records in bulk request is almost similar to adding records.

Specify the `KintoneRecord` instances which you want to add to an `NSArray` object.

```objective-c
[kintoneApplication.kintoneAPI bulkInsertWithRecords:@[record1, record2] success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## Update records in bulk request

Updating records in bulk request is almost similar to updating records.
You must set the record number field in the `KintoneRecord` which will be updated.
Then adding these object to a `NSArray` object.

```objective-c
CBError *error1 = nil;
NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
                             @"code" : @"Single_line_text"};
KintoneField *field1 = [[KintoneField alloc] initWithProperties:properties];
BOOL ret1 = [field1 setValue:@"bulk update" error:&error1];
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneRecordNumberFieldType],
               @"code" : @"Record_number"};
KintoneField *field2 = [[KintoneField alloc] initWithProperties:properties];
BOOL ret2 = [field2 setValue:@1 error:&error1];
KintoneField *field3 = [[KintoneField alloc] initWithProperties:properties];
BOOL ret3 = [field3 setValue:@2 error:&error1];
 
if (ret1 && ret2 && ret3) {
    KintoneRecord *record1 = [KintoneRecord new];
    [record1 addField:field1];
    [record1 addField:field2];
 
    KintoneRecord *record2 = [KintoneRecord new];
    [record2 addField:field1];
    [record2 addField:field3];
 
    CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
        //
    };
    CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
        //
    };
 
    [kintoneApplication.kintoneAPI bulkUpdateWithRecords:@[record1, record2] success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
}
```

## Deleting records in bulk requset

You must set the record number to KintoneRecord which will be deleted.
Add `KintoneRecord` instances to a `NSArray` object.

```objective-c

NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneRecordNumberFieldType],
                             @"code" : @"Record_number"};
KintoneField *field1 = [[KintoneField alloc] initWithProperties:properties];
BOOL ret1 = [field1 setValue:@1 error:nil];
KintoneField *field2 = [[KintoneField alloc] initWithProperties:properties];
BOOL ret2 = [field2 setValue:@2 error:nil];
 
if (ret1 && ret2) {
    KintoneRecord *record1 = [KintoneRecord new];
    [record1 addField:field1];
 
    KintoneRecord *record2 = [KintoneRecord new];
    [record2 addField:field2];
 
    CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
        //
    };
    CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
        //
    };
 
    [kintoneApplication.kintoneAPI bulkDeleteWithRecords:@[record1, record2] success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
}
```

## Download files
You can download files by specifying the `fileKey` which was obtained when retrieving the record.
By retrieving the value of the file field from the `KintoneRecord` which was created when retrieving records, you can operate on file information as `KintoneFile`.
The saving destination of the downloaded file can be controlled by using `NSOutputStream`.

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    KintoneRecord *record = [KintoneRecord kintoneRecordFromJSON:JSON];
 
    // attachment files
    KintoneField *field = (KintoneField *)record.fields[@"Attachment"];
    NSArray *files = (NSArray *)field.value;
 
    if (files > 0) { // Have attachment
        KintoneFile *file = (KintoneFile *)files[0];
 
        // Save the downloaded file under "Documents”
        NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
        NSString *baseDir = ([paths count] > 0) ? [paths objectAtIndex:0] : nil;
        NSString *downloadFile = [baseDir stringByAppendingPathComponent:file.name];
        NSOutputStream *output = [NSOutputStream outputStreamToFileAtPath:downloadFile append:NO];
 
        // The response of file downloading is not json, so that block will also be different
        CBNetworkingSuccessBlockForHTTPResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id responseObject) {
            //
        };
        CBNetworkingFailureBlockForHTTPResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error) {
            //
        };
 
        [kintoneApplication.kintoneAPI fileDownload:file.fileKey
                                            success:success
                                            failure:failure
                                           download:nil
                                             output:output
                                              queue:[CBOperationQueue sharedNonConcurrentQueue]];
    }
};
CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    //
};
 
[kintoneApplication.kintoneAPI record:3 success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## File upload

Parse data of file which you want to upload to a `NSData` object.
Specify the parsed data, name and type of file to a `KintoneFile` object.
Upload the `KintoneFile` object with kintone API.
The kintone API will return the `fileKey` if file was uploaded successfully. Add this `fileKey` to above `KintoneFile` object.
Add the `KintoneFile` object to a `KintoneFileField` object.
Add the `KintoneFileField` object to a `KintoneRecord` object.
Use above `KintoneRecord` object to insert/update record with contains this field.

```objective-c

// Upload "Documents/sample.png"
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
NSString *baseDir = ([paths count] > 0) ? [paths objectAtIndex:0] : nil;
NSString *filePath = [baseDir stringByAppendingPathComponent:@"sample.png"];
NSData *data = UIImagePNGRepresentation([UIImage imageWithContentsOfFile:filePath]);
KintoneFile *file = [[KintoneFile alloc] initWithData:data name:@"sample.png" contentType:@"image/png"];
 
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    // Set fileKey in KintoneFile
    [file setFileKeyWithJSONDictionary:JSON];
 
    NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneFileFieldType],
                                 @"code" : @"Attachment"};
    KintoneFileField *field = [[KintoneFileField alloc] initWithProperties:properties];
    // Add file to field
    [field addFile:file];
 
    // Create KintoneRecord that set KintoneFileField
    KintoneRecord *record = [KintoneRecord new];
    [record addField:field];
 
    // Add records. Each block is omitted.
    [kintoneApplication.kintoneAPI insertWithRecord:record success:nil failure:nil queue:[CBOperationQueue sharedNonConcurrentQueue]];
};
CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    //
};
 
[kintoneApplication.kintoneAPI fileUploadWithFile:file success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## Retrieving Form Field information

The retrieved Form Field information can be retrieved as an `NSDictionary` object.
The field code, `KintoneField` are described as key and value respectively.

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    NSDictionary *fields = [KintoneField fieldsFromJSON:JSON];
    [CBLog logVerbose:@"fields = %@", fields];
};
 
[kintoneApplication.kintoneAPI form:success failure:nil queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

## Manipulate sub tables

This part will explain the case of changing the left subtable to the right subtable in a record as below.

| id | field1 | field2 | After manipulating → | field1 | field2 |
|---:|:------:|:------:|:--------------------:|:------:|:------:|
| 1  | val11  | val12  | Update only field1   | val11a | val12  |
| 2  | val21  | val22  | No change            | val21  | val22  |
| 3  | val31  | val33  | Delete               |        |        |
|    |        |        | Add new              | val41  |        |

```objective-c
CBError *error = nil;
 
// Normally you operate based on KintoneRecord retrieved by KintoneAPI -record: success: failure: queue:, but
// Explicitly Generate explicitly KintoneRecord for explanation and set the value.
 
// Update only field 1 of the record id = 1
NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
                             @"code" : @"field1"};
KintoneField *recordField11 = [[KintoneField alloc] initWithProperties:properties];
[recordField11 setValue:@"val11a" error:&error];
 
// Generate record number field
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneRecordNumberFieldType]};
KintoneField *recordNumberField1 = [[KintoneField alloc] initWithProperties:properties];
[recordNumberField1 setValue:@"1" error:&error];
 
// Generate record 1 in sub table
KintoneRecord *record1 = [KintoneRecord new];
[record1 addField:recordField11];
[record1 addField:recordNumberField1];
 
// Set only record number field in order to keep record 2
KintoneField *recordNumberField2 = [[KintoneField alloc] initWithProperties:properties];
[recordNumberField2 setValue:@"2" error:&error];
KintoneRecord *record2 = [KintoneRecord new];
[record2 addField:recordNumberField2];
 
// Do not anything because record 3 was deleted
 
// Record 4 is created newly, so that you do not specify record number
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
               @"code" : @"field1"};
KintoneField *recordField41 = [[KintoneField alloc] initWithProperties:properties];
[recordField41 setValue:@"val41" error:&error];
KintoneRecord *record4 = [KintoneRecord new];
[record4 addField:recordField41];
 
// Set record in sub table to KintoneSubtableField
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSubtableFieldType],
               @"code" : @"Table"};
KintoneField *subTableField = [[KintoneField alloc] initWithProperties:properties];
[subTableField setValue:@[record1, record2, record4] error:&error];
 
// Set sub table in the original record
KintoneRecord *record = [KintoneRecord new];
[record addField:subTableField];
 
// Call the API update record. It is simple, so that block when updating action succeeds/ failed is omitted.
[kintoneAPI update:1 record:record success:nil failure:nil queue:[CBOperationQueue sharedNonConcurrentQueue]];
```