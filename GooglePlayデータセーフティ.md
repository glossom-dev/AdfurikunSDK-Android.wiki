 ## 収集しているデータについて

 
2022年4月以降、Play Consoleのデータセーフティセクションに、アプリが収集／共有するユーザーデータを登録する必要があります。詳しくは[Play Consoleのヘルプページ](https://support.google.com/googleplay/android-developer/answer/10787469?hl=ja)を参照してください。アドフリくん Android SDKで収集しているデータは以下になります。各アドネットワークSDKで収集しているデータについては[こちら](#各アドネットワークSDKの収集しているデータについて)をご参考下さい。

## ユーザーデータの収集とセキュリティ

| 質問 | 回答 |
|-----|-----|
| ユーザーデータの収集または共有 | ○ |
| 転送時の暗号化  | - |
| 削除のリクエスト方法 | - |

## 取得する各ユーザーデータの種類

## 取得する各ユーザーデータの種類
|カテゴリ|収集有無 / 用途|共有有無 / 用途|一時的処理|収集の必須or選択|
|:----|:----|:----|:----|:----|
| | | | | | |
|**位置情報**| | | | |
|おおよその現在地|-|-|-|-|
|正確な現在地|-|-|-|-|
| | | | | | |
|**個人情報**| | | | | |
|名前|-|-|-|-|
|メールアドレス|-|-|-|-|
|個人識別情報|-|-|-|-|
|住所|-|-|-|-|
|電話番号|-|-|-|-|
|人種、民族|-|-|-|-|
|政治信条、宗教|-|-|-|-|
|性的指向|-|-|-|-|
|その他の個人情報|-|-|-|-|
| | | | | |
|**財務情報**| | | | |
|購入履歴|-|-|-|-|
|クレジット情報|-|-|-|-|
|クレジットカード、デビットカード、銀行口座番号|-|-|-|-|
|その他の財務情報|-|-|-|-|
| | | | | |
|**健康、フィットネス**| | | | |
|健康に関する情報|-|-|-|-|
|フィットネスに関する情報|-|-|-|-|
| | | | | |
|**メッセージ**| | | | |
|メール|-|-|-|-|
|SMS、MMSのメッセージ|-|-|-|-|
|その他のアプリ内メッセージ|-|-|-|-|
| | | | | |
|**写真と動画**| | | | |
|写真|-|-|-|-|
|動画|-|-|-|-|
| | | | | |
|**音声ファイル**| | | | |
|音声などの録音|-|-|-|-|
|音楽ファイル|-|-|-|-|
|その他の音声ファイル|-|-|-|-|
| | | | | |
|**ファイル、ドキュメント**| | | | |
|ファイル、ドキュメント|-|-|-|-|
| | | | | |
|**カレンダー**| | | | |
|カレンダーの予定|-|-|-|-|
| | | | | |
|**連絡先**| | | | |
|連絡先|-|-|-|-|
| | | | | |
|**アプリのアクティビティ**| | | | |
|ページビュー、アプリ内のタップ|-|-|-|-|
|アプリ内の検索履歴|-|-|-|-|
|インストール済みのアプリ|-|-|-|-|
|その他のユーザー作成コンテンツ|-|-|-|-|
|その他の操作|-|-|-|-|
| | | | | |
|**ウェブ閲覧**| | | | |
|ウェブ閲覧履歴|-|-|-|-|
| | | | | |
|**アプリの情報、パフォーマンス**| | | | |
|クラッシュログ|-|-|-|-|
|診断情報|-|-|-|-|
|その他のアプリのパフォーマンスデータ|-|-|-|-|
| | | | | |
|**デバイスまたはその他の識別子**| | | | |
|デバイスまたはその他の識別子|収集 / 広告、マーケティング|共有 / 広告、マーケティング|いいえ|必須|

## 各アドネットワークSDKの収集しているデータについて
- UnityAds
  - https://docs.unity.com/ads/GoogleDataSafety.html
- AdColony
  - https://support.adcolony.com/helpdesk/google-data-safety-form-information/
- Maio
  - https://github.com/imobile-maio/maio-iOS-SDK#収集しているデータについて
- Vungle
  - https://support.vungle.com/hc/en-us/articles/5035287250331-Google-Play-Data-Safety-Questionnaire-for-Liftoff-Monetize
- Five
  - https://adsnetwork-docs.linebiz.com/fivesdk-android/store-release/google-play-data-safety.html
- Nend
  - https://github.com/fan-ADN/nendSDK-Android/wiki/nendSDK-データ収集項目
- AmoAd
  - https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89
- Pangle
  - https://www.pangleglobal.com/integration/app-privacy-details-gp
- AdMob
  - https://support.google.com/admob/answer/9755590?hl=ja
- ironSource
   - https://developers.is.com/ironsource-mobile/general/googles-data-safety-questionnaire-full/
- Mintegral
  - https://dev.mintegral.com/doc/index.html?file=sdk-m_sdk-android&lang=en
- Fyber
   - https://www.digitalturbine.com/privacy-policy/
- Zucks
  - https://ms.zucksadnetwork.com/media/sdk/manual/android/#dataSafetySection
