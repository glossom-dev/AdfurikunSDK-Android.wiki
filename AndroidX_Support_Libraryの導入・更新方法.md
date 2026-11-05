# AndroidX Support Libraryの導入・更新方法
1. `root/app/libs`内に`adfurikunsdk-support-androidx.gradle`が無ければ、新規で作成してください。
2. 導入しているアドフリくんSDKのバージョンに応じて、以下の内容を記載してください。

<details open>
<summary><u><b>4.5.0 ~</b></u></summary>

```
dependencies {
    implementation 'androidx.appcompat:appcompat:1.4.0'                         // AfiO
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0' // AfiO
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"

    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.1.0'                   // Adfurikun
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0' // Adfurikun
}
```

</details>

<details>
<summary><u><b>4.3.0 ~ 4.4.0</b></u></summary>

```
dependencies {
    implementation 'androidx.appcompat:appcompat:1.4.0'                         // AfiO
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0' // AfiO
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"

    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.0.0'                   // Adfurikun
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0' // Adfurikun
}
```

</details>

<details>
<summary><u><b>4.0.0 ~ 4.1.0</b></u></summary>

```
dependencies {
    implementation 'androidx.appcompat:appcompat:1.4.0'                         // AfiO
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0' // AfiO
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"

    implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.8.0'                   // Adfurikun
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0' // Adfurikun
}
```

</details>

<details>
<summary><u><b>3.24.0 ~ 3.24.1</b></u></summary>

```
dependencies {
    implementation 'androidx.appcompat:appcompat:1.4.0'                         // AfiO
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0' // AfiO
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"

    implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.8.0'          // Adfurikun
    implementation 'com.google.android.gms:play-services-ads:23.2.0'    // Adfurikun
}
```

</details>

<details>
<summary><u><b>3.23.0</b></u></summary>

```
dependencies {
    implementation 'androidx.appcompat:appcompat:1.4.0'                         // AfiO
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0' // AfiO
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"

    implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.7.0'          // Adfurikun
    implementation 'com.google.android.gms:play-services-ads:23.2.0'    // Adfurikun
}
```

</details>