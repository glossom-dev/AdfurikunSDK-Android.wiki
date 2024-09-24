# SDK導入について動作確認

各アドネットワークのSDKが正常に導入されているか、Debug Logで確認ができます。

### Debug LogをONにする

[DebugLogの出力方法](DebugLogの出力方法) を参考にしてください。

### Log確認

- アプリ起動時に出力される、下記のようなログをチェックします。
```
    ************ AdfurikunAdNetworkChecker start ************
    *********** AppLovin ***********
    Adapter -- VERIFIED
    AdNetwork Key : 6000
    Sdk Version : 12.6.0
    *** Permission ***
    android.permission.INTERNET -- VERIFIED
    android.permission.ACCESS_NETWORK_STATE -- VERIFIED
    *** Result ***
    Adapter : OK
    Activity : OK
    MetaData : OK
    Permission : OK
    *********** Unity Ads ***********
    Adapter -- VERIFIED
    AdNetwork Key : 6001
    Sdk Version : 4.12.0
    *** Permission ***
    android.permission.INTERNET -- VERIFIED
    android.permission.ACCESS_NETWORK_STATE -- VERIFIED
    *** Result ***
    Adapter : OK
    Activity : OK
    MetaData : OK
    Permission : OK
    *********** maio ***********
    ・
    ・
    ・
    ******** AdfurikunAdNetworkChecker finish ********
```
- こちらのログから、導入されている各アドネットワークの動作に関する検証結果が確認できます。<br>
  アプリで実際に使用するアドネットワークについて、次の4項目が全て'OK'であることをご確認ください。
  - Adapter
  - Activity
  - MetaData
  - Permission
```
    *** Result ***
    Adapter:OK
    Activity:OK
    MetaData:OK
    Permission:OK
```
- もし'OK'ではなく'NG'と出力された場合は、下記をご確認ください。

|項目|対応方法|
|:-|:-|
|Adapter|該当AdNetworkを配置します|
|Activity|Activitesの項目に必須なActivityが表示されます<br>--MISSINGとなっているActivityをAndroidManifest.xmlに追加してください|
|MetaData|MetaDataの項目に必須なMetaDataが表示されます<br>--MISSINGとなっているMetaDataをAndroidManifest.xmlに追加してください|
|Permission|Permissionの項目に必須なPermissionが表示されます<br>--MISSINGとなっているPermissionをAndroidManifest.xml追加してください|

> [!NOTE]
> アドフリくんで使用できる全てのアドネットワークの検証結果が出力されます。<br>
> アプリでご使用にならないアドネットワークの検証結果も出力される場合がございますが、そちらは'NG'でも問題ございません。
