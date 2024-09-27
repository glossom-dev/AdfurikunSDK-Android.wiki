gradle にて implementation されている`com.google.android.gms:play-services-ads`のバージョンが20.4.0未満の場合<br>
(つまり、アドフリくんSDKのバージョン3.11.0を使用している場合)
```
implementation 'com.google.android.gms:play-services-ads:{バージョン番号}'
```

AndroidManifest.xmlに、以下のパーミッションを追加する必要があります。
```
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />
```
