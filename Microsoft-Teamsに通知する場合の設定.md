## 概要
本手順では、 **[脱エクセルを実現する情報共有ツール「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** からMicrosoft Teamsに通知をするための設定を行います。

## 前提条件
Microsoft Teams アプリにてチームおよび通知用のチャネルを作成しておきます。
https://www.cloudsolution.jp/office365/blog/how-to-use-teams


## Incoming Webhook コネクタの追加とURLの取得
通知用のチャネルにコネクタ「Incoming Webhook」を追加します。  

- チャネル横の「...」アイコンをクリックします。
- 「コネクタ」をクリックします。
- チャネルのコネクタ画面で「Incoming Webhook」コネクタの「構成」をクリックします。

![teams_connect](https://user-images.githubusercontent.com/1255359/48110483-bf26ec80-e28f-11e8-909c-450e905b3994.png)

- コネクタの名前を入力して「作成」をクリック後、以下の画面でURLをコピーします。

![teams_connect2](https://user-images.githubusercontent.com/1255359/48110494-d49c1680-e28f-11e8-8c7f-8936e542c3b6.png)

## プリザンターの設定
1.通知を設定するテーブルを選択し、「テーブルの管理」-「通知」タブを開き、「新規作成」ボタンをクリックしてください。

![image](https://user-images.githubusercontent.com/17098267/30058663-f6d9126c-9276-11e7-89f9-f40f19a71e27.png)

2.通知種別で「Microsoft Teams」を選択し、アドレス欄にIncoming Webhookコネクタの追加時にコピーしたURLを張り付けます。

![teams_settings](https://user-images.githubusercontent.com/1255359/48111188-b3d5c000-e293-11e8-85b0-a69cf4c254ef.png)

3.「更新」ボタンをクリックしてください。以上で本手順は完了です。

![image](https://user-images.githubusercontent.com/1255359/48111152-8c7ef300-e293-11e8-86fc-94c48d5a8dbd.png)