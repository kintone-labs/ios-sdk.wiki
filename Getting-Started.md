Xcode 4.6 を想定しています。

1. Xcode で File > New > Project を選択し、適当な iOS Application を選択します。

    仮に、プロジェクト名を *test* とします。  
    この際、Use Automatic Reference Counting を選択してください。

2. Project の TARGETS で test を選択し、Summary の Deployment Target を 6.0 以上に設定します。

3. kintone SDK framework、resource、ドキュメントファイルをダウンロードします。

    framework と resource ファイルは以下より入手します。  
    https://github.com/kintone/ios-sdk/tree/master/kintoneSDK/Framework

    kintone.\<version\>.zip: フレームワーク本体  
    kintoneResources.bundle.zip: 文言リソースファイル

    API ドキュメントは以下となります。  
    https://github.com/kintone/ios-sdk/blob/master/docs/docs.zip

4. framework を組み込みます。

    3 でダウンロードした kintone.<version>.zip を展開します。  
    Project の TARGETS test にて、Build Phases タブを選択し、Link Binary With Libraries を展開します。  
    \+ より Add Other... を選択し、展開した kintone.framework フォルダを選択します。Link Binary With Libraries に kintone.framework が追加されたことを確認します。

5. resources.bundle を組み込みます。

    3 でダウンロードした kintoneResources.bundle.zip を展開します。  
    Build Phases の Copy Bundle Resources に kintoneResources.bundle を追加します。

6. 必要な framework を追加します。

    kintone SDK では以下の framework を利用しているため、4 の手順で framework を追加します。

    \* MobileCoreServices.framework  
    \* Security.framework  
    \* SystemConfiguration.framework

7. リンカーフラグを追加します。

    kintone SDK では既存クラスの拡張を行っている部分があるため、リンカーフラグを追加する必要があります。

    Project の TARGETS で test を選択し、Build Settings タブを選択します。`Other Linker Flags` に `-ObjC -all_load` を追加します。

8. kintone SDK framework をインポートします。

    必要に応じて `#import <kintone/kintone.h>` を記述し、利用します。