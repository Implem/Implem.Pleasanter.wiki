slackに通知する場合は以下の設定を行ってください。

## 前提条件
slackのユーザ登録およびチームの作成を行ってください。
https://slack.com/

## WebHookの取得
1.以下のURLを開いてください。
https://slack.com/services/new/incoming-webhook

2.通知先として設定するチャネルを選択し、「Add Incoming WebHooks integration」ボタンをクリックしてください。

3.Webhook URLに表示されたURLをコピーしてください。このWebhook URLを用いて通知設定を行います。

## プリザンターの設定
1.通知を設定するテーブルを選択し、「テーブルの管理」-「通知」タブを開いてください。

2.「新規作成」ボタンをクリックしてください。

3.通知種別を「slack」、アドレスに「Webhook URL」を入力してください。その後、「追加」ボタンをクリックしてください。

4.「更新」ボタンをクリックしてください。以上で本手順は完了です。