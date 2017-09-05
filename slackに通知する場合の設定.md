## 概要
本手順では、 **[脱エクセルを実現する情報共有ツール「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** からslackに通知をするための設定を行います。

## 前提条件
slackのユーザ登録およびチームの作成を行ってください。  
https://slack.com/

## WebHookの取得
1.以下のURLを開いてください。  
https://slack.com/services/new/incoming-webhook

2.通知先として設定するチャネルを選択し、「Add Incoming WebHooks integration」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/30056001-29ffe13a-926c-11e7-8012-6c6c629e040d.png)

3.Webhook URLに表示されたURLをコピーしてください。このWebhook URLをプリザンターに設定します。
![image](https://user-images.githubusercontent.com/17098267/30056000-29ff469e-926c-11e7-986f-0c79130edf9a.png)

## プリザンターの設定
1.通知を設定するテーブルを選択し、「テーブルの管理」-「通知」タブを開いてください。
![image](snapcrab_implempleasanter web - microsoft edge_2017-9-5_18-42-20_no-00" src="https://user-images.githubusercontent.com/17098267/30056056-5637b78c-926c-11e7-88e1-5d43ed02b084.png)

2.「新規作成」ボタンをクリックしてください。


3.通知種別を「slack」、アドレスに「Webhook URL」を入力してください。その後、「追加」ボタンをクリックしてください。

4.「更新」ボタンをクリックしてください。以上で本手順は完了です。