## 概要
本手順では、 **[脱エクセルを実現する情報共有ツール「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** からLINEに通知をするための設定を行います。

## 通知機能の設定
### LINE 通知用のチャネル(BOTアカウント)の作成
１．以下のリンクを参考に通知に使用するLINE Messaging APIのチャネル(BOTアカウント)を作成します。

https://developers.line.me/ja/docs/messaging-api/getting-started/

> 本通知機能ではプッシュメッセージを使用するため、プッシュメッセージ利用可能なプラン「Developer Traial」(無料))または「プロ(API)」(有償)を選択する必要があります。プランの詳細は以下のリンクを参照ください。
>
> https://at.line.me/jp/plan
>
> チャネル作成時には「Developer Traial」および「フリー」のみ選択可能です。「プロ(AIP)」プランを利用する場合は、一旦「フリー」プランで登録後アップグレードする必要があります。
>

２．LINE Developers コンソールで、作成したチャネルの基本設定画面を開きます。

https://developers.line.me/console/


３．以下の内容を確認・設定します

|項目|設定値|備考|
|----|:---:|-----|
|アプリ名|-|チャネル作成時に設定したアプリ名|
|アプリ説明|-|チャネル作成時に設定したアプリの説明|
|Channel ID|-|このチャネルに割り当てられるID|
|Channel Secret|-|チャネル毎に固有な秘密鍵|
|アプリタイプ|-|規定値"BOT"|
|プラン|-|チャネル作成時に選択したプラン名|
|利用可能な機能|-|選択したプラン名に応じた値が表示されます。LINE通知機能ではプッシュメッセージを使用するため、「PUSH_MESSAGE」が表示されていることを確認します|
|メールアドレス|-|LINEからのお知らせメール等の送信先メールアドレス。チャンネル作成時に入力|
|アクセストークン（ロングターム）|-|LINE Messaging APIを使用するために必要なトークン（プリザンター側の設定で必要となります。「再発行」ボタンをクリックして作成しておきます）|
|Webhook送信|利用しない|通知機能を利用するのみの場合、Webhook送信は必要ありません|
|Webhook URL|-|
|Botのグループトーク参加|利用する|LINEグループへ通知する場合は「利用する」に設定します|
|自動応答メッセージ|利用する|送信先ユーザーの指定に必要な「ユーザーID、グループID」を通知する際に使用します|
|友達追加時あいさつ|利用する|送信先ユーザーの指定に必要な「ユーザーID、グループID」を通知する際に使用します|
|QRコード|-|このチャネル(BOTアカウント)を友達登録する際に使用します|

### ユーザーID、グループIDを取得するための設定
LINE通知機能を利用するには、通知を受けるユーザーのユーザーID（作成したBOTアカウント内で有効なID）が必要になります。  
そのユーザーIDを取得するための設定を以下の手順で行います。

#### Botアカウントに、ユーザーID確認用のLIFFアプリを登録する

> LIFFアプリについては以下のリンクをご参照ください。
> - https://developers.line.me/ja/docs/liff/overview/

１．以下のページにアクセスし、チャネル基本設定で確認した「アクセストークン(ロングターム)」を「Channel Access Token」欄に入力し、右側の「Verify」ボタンをクリックします。  
（問題が無ければ、「Verify」ボタンの左側にチェックマークが表示されます。）

- https://pierre3.github.io/add-liff-web/

![registerliffapps](https://user-images.githubusercontent.com/1255359/47482044-68251e80-d870-11e8-9464-a02c8414f75c.png)

２．「Hosted LIFF Pages」内、「My LINE Profile」のリンクの右側の「Set to "Add LIFF"」ボタンをクリックします。  
（「Add LIFF」内の「URL」欄にURLが貼り付けられます。）

３．「Add LIFF」内の「Add」ボタンをクリックします。  
（「LIFF List」内に作成したLIFFアプリのURLが追加されます。）

![registerliffappscopy](https://user-images.githubusercontent.com/1255359/47482855-b0ddd700-d872-11e8-861a-f74c76cc0ea1.png)

４．「LIFF List」に追加されたLIFFアプリの「Copy LIFF URL」をクリックします。  
（LIFFアプリのURLがクリップボードにコピーされます。）

#### Botアカウントの自動応答でLIFFアプリのURLを通知する

１．LINE Developersコンソールのチャネルの基本設定画面に戻り、「自動応答メッセージ」欄の「設定はこちら」のリンクをクリックします。

https://developers.line.me/console/

![autoreply](https://user-images.githubusercontent.com/1255359/47483300-e3d49a80-d873-11e8-8ca3-20fc39fad051.png)

2. 自動応答メッセージの設定画面で、次の通りに設定を行います。

- メッセージ一覧で「メッセージタイトル」"basic"をクリックしてメッセージ編集画面を開きます。
- クリップボードにコピーしたLIFFアプリのURLを「メッセージ欄」に張り付け、以下の画像を参考に自動応答メッセージを作成します。

![automessage](https://user-images.githubusercontent.com/1255359/47484229-2ac38f80-d876-11e8-8dec-8589c2fa8323.png)

3. 自動応答メッセージの設定画面の左側のメニューで「友達追加時あいさつ」をクリックします。
4. 友達追加時あいさつ設定画面の「テキスト」欄にも同様のメッセージを入力し、保存します。

![greet](https://user-images.githubusercontent.com/1255359/47484988-1aacaf80-d878-11e8-81c3-a11b715f3549.png)

### プリザンター(サーバー)の設定
設定ファイルにLINEの「アクセストークン」を設定します。

"Notification.json" を開きます。

|環境|格納場所|
|---|---|
|Windows|%SystemRoot%\inetpub\wwwroot\pleasanter\App_Data\Parameters|
|Microsoft Azure|.\Implem.Pleasanter\App_Data\Parameters|

"LineChannelAccessToken" にチャネルの基本設定で確認した「アクセストークン(ロングターム)」の値を設定して保存します。

```json
{
  "Mail": true,
  "Slack": true,
  "ChatWork": true,
  "LineBot": true,
  "LineChannelAccessToken": "dkd29dxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

以上でLINE通知機能導入時の手順は終了です。

---

## 通知機能の使用手順
通知を受け取るユーザーが行う操作について説明します。

1．BOTアカウントを友達登録する  

チャネル基本設定画面に表示されるQRコードをLINEアプリで読み取り、友達登録します。  
BOTアカウントを友達登録すると、次のような挨拶メッセージが送られてきます。

![img_1613](https://user-images.githubusercontent.com/1255359/47487086-bfc98700-d87c-11e8-8a1f-f7172cae5d35.JPG)

2．ユーザーIDを確認する
挨拶メッセージ内のリンクをタップし、表示される画面でユーザーIDを確認します。
（初回表示時のみLINEの「認証」画面が表示されます。注意事項を確認し問題なければ「同意」をタップして先へ進んでください。）

![img_1615](https://user-images.githubusercontent.com/1255359/47487632-c0aee880-d87d-11e8-9a6a-7c4d7d595e64.JPG)

3．プリザンターの通知機能に登録する

- メニュー[管理]-[テーブルの管理]を選択し、「通知」タブ内の「新規作成」ボタンをクリックします。  
- 「通知種別」で"LINE"を選択します。
- 「アドレス」欄に確認したユーザーIDを入力します。ユーザーIDはカンマ区切りで複数設定可能です。

![userid](https://user-images.githubusercontent.com/1255359/47491120-2357b280-d885-11e8-8b93-e903ecec1cd0.png)

### LINEグループに通知を送信したい場合

１．LINEアプリでグループを作成します。  
２．作成したグループのメンバーに、プリザンター通知用のBOTアカウントを追加します。    
３．Botアカウントとのトーク画面に移動し、Botアカウントから送付されたID確認用のメッセージを長押しし、表示される「コピー」メニューをタップします。  
４．作成したグループのトーク画面を開き、メッセージ入力欄にコピーしたメッセージを張り付け、送信します。  

![img_1616](https://user-images.githubusercontent.com/1255359/47489940-ac211f00-d882-11e8-9194-88da76bb3bd3.JPG)

５．グループのトーク画面にコピーしたメッセージが表示されますので、このメッセージ内のリンクをクリックします。  
６．表示される画面でグループIDを確認します。  


![img_1617](https://user-images.githubusercontent.com/1255359/47490544-e939e100-d883-11e8-8350-46dadcb39564.JPG)


７．プリザンターの通知機能に登録する  

- メニュー[管理]-[テーブルの管理]を選択し、「通知」タブ内の「新規作成」ボタンをクリックします。  
- 「通知種別」で"LINE"を選択します。
- 「グループIDを使用する」チェックボックスにチェックを付けます。
- 「アドレス」欄に確認したグループIDを入力します。グループIDは1つのみ設定可能です。カンマ区切りで複数設定することはできません。

![groupid](https://user-images.githubusercontent.com/1255359/47491197-4eda9d00-d885-11e8-9028-9f7fc5c0f353.png)
