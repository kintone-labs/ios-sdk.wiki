### 認証情報 (`CBCredential`)

認証情報は `CBCredential` にセットします。`CBCredential` を利用することにより、Keychain にパスワード等が保存され、kintone API も簡単に呼び出せるようになります。

```objective-c
CBCredential *credential = [[CBCredential alloc] initWithDomain:@"yourdomain.cybozu.com" user:@"yourname"];
// set password
CBError *__autoreleasing error = nil;
if (![credential setPassword:@"yourpassword" error:&error]) {
    UIAlertView *alert = [error alertView];
    [alert show];
}
// basic authentication
[credential setBasicAuthUser:@"basicAuthUser" error:nil];
[credential setBasicAuthPassword:@"basicAuthPassword" error:nil];
// client certificate
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
NSString *baseDir = ([paths count] > 0) ? [paths objectAtIndex:0] : nil;
NSString *certFile = [baseDir stringByAppendingPathComponent:@"yourCert.pfx"];
[credential importClientCertificateWithPath:certFile password:@"certFilePassword" error:nil];
```

### ドメイン、kintone アプリ (`KintoneSite`, `KintoneApplication`)

認証情報をセットした `CBCredential` を `KintoneSite` に渡すことにより、ドメイン単位での認証をコントロールできるようになります。また、`KintoneSite` より取得できる `KintoneApplication` インスタンスを利用することで、kintone アプリ毎に API を呼び出せるようになります。

```objective-c
KintoneSite *kintoneSite = [[KintoneSite alloc] initWithCredential:credential];
KintoneApplication *kintoneApplication = [kintoneSite kintoneApplication:123];
```

### kintone API 全般 (`KintoneAPI`)

API は非同期のみサポートしています。block で成功レスポンス、失敗レスポンス後の処理を記述できます。

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    [CBLog logVerbose:@"success"];
};
CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    [CBLog logVerbose:@"failure"];
        
    // show error dialog if failure
    UIAlertView *alert = [error alertView];
    [alert show];
};
    
[kintoneApplication.kintoneAPI record:1 success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

### レコードの取得

受信した json データは `KintoneRecord kintoneRecordFromJSON:` により `KintoneRecord` オブジェクトとして取得できます。各フィールド値は fields プロパティにセットされた `KintoneField` から取得できます。

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    KintoneRecord *record = [KintoneRecord kintoneRecordFromJSON:JSON];
    // 取得した全フィールドを表示します
    for (id key in record.fields.keyEnumerator) {
        KintoneField *field = (KintoneField *)record.fields[key];
        [CBLog logVerbose:@"key = %@, value = %@", key, field.value];
    }
    // レコード番号を表示します
    [CBLog logVerbose:@"record number = %@", record.recordNumber.value];
};
CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    //
};
    
[kintoneApplication.kintoneAPI record:1 success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

### レコードの登録

```objective-c
// この例では新規に KintoneField インスタンスを作成していますが、KintoneRecord 等から KintoneField が取得できるようなら
// そちらが利用できます

// single line text field
CBError *__autoreleasing error1 = nil;
NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
                             @"code" : @"Single_line_text"};
KintoneField *field1 = [[KintoneField alloc] initWithProperties:properties];
// field の properties が正しくセットされていれば、KintoneField へ setValue することにより値の不正チェックができます
BOOL ret1 = [field1 setValue:@"test" error:&error1];

// radio button field
CBError *__autoreleasing error2 = nil;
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
}
else {
    // validation error
}
```

### レコードの更新

レコードの登録とほぼ同様です。追加の引数として更新対象のレコード番号が必要となります。

```objective-c
    [kintoneApplication.kintoneAPI update:1
                                   record:record
                                  success:success
                                  failure:failure
                                    queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

### レコードの一括取得

`KintoneQuery` を利用することにより、query の検証も行えます。  

受信した json データは `KintoneRecord +kintoneRecordsFromJSON:` により、`KintoneRecord` の `NSArray` として取得できます。

```objective-c
// single line text field
NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
                             @"code" : @"Single_line_text"};
KintoneField *field1 = [[KintoneField alloc] initWithProperties:properties];
// radio button field
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneRadioButtonFieldType],
               @"code" : @"Single_choice"};
KintoneField *field2 = [[KintoneField alloc] initWithProperties:properties];

// 以下の query を生成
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

### レコードの一括登録

レコードの登録とほぼ同様です。  
登録したい `KintoneRecord` を `NSArray` として指定します。

```objective-c
[kintoneApplication.kintoneAPI bulkInsertWithRecords:@[record1, record2] success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

### レコードの一括更新

レコードの更新とほぼ同様です。  
更新する `KintoneRecord` にレコード番号のフィールドをセットし、`NSArray` として指定します。

```objective-c
CBError *__autoreleasing error1 = nil;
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

### レコードの一括削除

削除対象のレコード番号がセットされた `KintoneRecord` を `NSArray` として指定します。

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

### ファイルダウンロード

ファイルのダウンロードは、一旦レコードの取得等で入手した fileKey を指定することでダウンロードできます。  
レコードの取得で作成した `KintoneRecord` よりファイルフィールドの value を取得すると `KintoneFile` としてファイル情報を操作できるようになります。  
ダウンロードするファイルの保存先は、`NSOutputStream` を利用することで制御できます。

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    KintoneRecord *record = [KintoneRecord kintoneRecordFromJSON:JSON];
        
    // attachment files
    KintoneField *field = (KintoneField *)record.fields[@"Attachment"];
    NSArray *files = (NSArray *)field.value;
        
    if (files > 0) { // 添付ファイルあり
        KintoneFile *file = (KintoneFile *)files[0];
            
        // "Documents" 配下にダウンロードファイルを保存します
        NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
        NSString *baseDir = ([paths count] > 0) ? [paths objectAtIndex:0] : nil;
        NSString *downloadFile = [baseDir stringByAppendingPathComponent:file.name];
        NSOutputStream *output = [NSOutputStream outputStreamToFileAtPath:downloadFile append:NO];

        // ファイルダウンロードのレスポンスは json ではないため、block も別のものとなります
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

### ファイルアップロード

事前にファイルをアップロードし、取得した fileKey をセットした `KintoneFile` を `KintoneFileField` に追加します。このフィールドを含む `KintoneRecord` を登録することでファイルをアップロードできます。

```objective-c
// "Documents/sample.png" をアップロードします
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
NSString *baseDir = ([paths count] > 0) ? [paths objectAtIndex:0] : nil;
NSString *filePath = [baseDir stringByAppendingPathComponent:@"sample.png"];
NSData *data = UIImagePNGRepresentation([UIImage imageWithContentsOfFile:filePath]);
KintoneFile *file = [[KintoneFile alloc] initWithData:data name:@"sample.png" contentType:@"image/png"];
    
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    // fileKey を KintoneFile にセットします
    [file setFileKeyWithJSONDictionary:JSON];
        
    NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneFileFieldType],
                                 @"code" : @"Attachment"};
    KintoneFileField *field = [[KintoneFileField alloc] initWithProperties:properties];
    // file をフィールドに追加します
    [field addFile:file];
        
    // KintoneFileField をセットした KintoneRecord を作成します
    KintoneRecord *record = [KintoneRecord new];
    [record addField:field];

    // レコードを登録します。各 block は省略しています。
    [kintoneApplication.kintoneAPI insertWithRecord:record success:nil failure:nil queue:[CBOperationQueue sharedNonConcurrentQueue]];
};
CBNetworkingFailureBlockForJSONResponse failure = ^(NSURLRequest *request, NSHTTPURLResponse *response, CBError *error, id JSON) {
    //
};
    
[kintoneApplication.kintoneAPI fileUploadWithFile:file success:success failure:failure queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

### フォーム情報の取得

取得したフォーム情報は `KitoneField +fieldsFromJSON:` によりフィールドの code を key とし `KintoneField` を値とした `NSDictionary` として取得できます。

```objective-c
CBNetworkingSuccessBlockForJSONResponse success = ^(NSURLRequest *request, NSHTTPURLResponse *response, id JSON) {
    NSDictionary *fields = [KintoneField fieldsFromJSON:JSON];
    [CBLog logVerbose:@"fields = %@", fields];
};

[kintoneApplication.kintoneAPI form:success failure:nil queue:[CBOperationQueue sharedNonConcurrentQueue]];
```

### サブテーブルの操作

あるレコードにおいて、以下のような左側のサブテーブルを右側のように変更する場合について説明します。

| id | field1 | field2 | 操作後 →       | field1  | field2 |
|---:|:------:|:------:|:-------------:|:-------:|:------:|
| 1  | val11  | val12  | field1 のみ更新 | val11a | val12  |
| 2  | val21  | val22  | そのまま        | val21  | val22  |
| 3  | val31  | val33  | 削除           |        |        |
|    |        |        | 新規追加        | val41  |        |

```objective-c
CBError *__autoreleasing error = nil;

// 通常は KintoneAPI -record:success:failure:queue: 等により取得した KintoneRecord をベースに操作することになりますが、
// 説明のため KintoneRecord を明示的に生成し、値をセットしています。

// id = 1 のレコードの field 1 だけ更新します
NSDictionary *properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
                             @"code" : @"field1"};
KintoneField *recordField11 = [[KintoneField alloc] initWithProperties:properties];
[recordField11 setValue:@"val11a" error:&error];
    
// レコード番号フィールドを生成します
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneRecordNumberFieldType]};
KintoneField *recordNumberField1 = [[KintoneField alloc] initWithProperties:properties];
[recordNumberField1 setValue:@"1" error:&error];
    
// サブテーブルのレコード 1 を生成します
KintoneRecord *record1 = [KintoneRecord new];
[record1 addField:recordField11];
[record1 addField:recordNumberField1];

// レコード 2 はキープするため、レコード番号フィールドのみセットします
KintoneField *recordNumberField2 = [[KintoneField alloc] initWithProperties:properties];
[recordNumberField2 setValue:@"2" error:&error];
KintoneRecord *record2 = [KintoneRecord new];
[record2 addField:recordNumberField2];

// レコード 3 は削除するため、何もしません

// レコード 4 は新規生成のため、レコード番号は指定しません
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSingleLineTextFieldType],
               @"code" : @"field1"};
KintoneField *recordField41 = [[KintoneField alloc] initWithProperties:properties];
[recordField41 setValue:@"val41" error:&error];
KintoneRecord *record4 = [KintoneRecord new];
[record4 addField:recordField41];
    
// サブテーブルのレコードを KintoneSubtableField にセットします
properties = @{@"type" : [KintoneField fieldTypeNameForFieldType:KintoneSubtableFieldType],
               @"code" : @"Table"};
KintoneField *subTableField = [[KintoneField alloc] initWithProperties:properties];
[subTableField setValue:@[record1, record2, record4] error:&error];
    
// 元のレコードにサブテーブルをセットします
KintoneRecord *record = [KintoneRecord new];
[record addField:subTableField];

// レコード更新 API を呼び出します。簡単のため、成功/失敗時の block は省略しています。
[kintoneAPI update:1 record:record success:nil failure:nil queue:[CBOperationQueue sharedNonConcurrentQueue]];
```