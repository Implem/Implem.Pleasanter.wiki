## 概要
本手順では、 **[脱エクセルを実現する情報共有ツール「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** からchatworkに通知をするための設定を行います。

## 前提条件
chatworkのユーザ登録を行ってください。  
http://www.chatwork.com/ja/

## room IDおよびAPIトークンの取得
1.chatworkにログインしてください。  
http://www.chatwork.com/ja/

### room IDの取得
1.URLの#!ridより右の番号を控えてください。この番号がroom IDです。
![image](https://user-images.githubusercontent.com/17098267/30058667-f70e70b0-9276-11e7-817f-93830b7955b3.png)

### APIトークンの取得
1.画面右上のユーザ名をクリックし、動作設定を開いてください。
![image]()

2.「API発行」タブを開いてください。その後、チャットワークのパスワードを入力し、「表示」ボタンをクリックしてください。
![image]()

3.表示されたAPIトークンを控えてください。
![image]()

## プリザンターの設定
1.通知を設定するテーブルを選択し、「テーブルの管理」-「通知」タブを開いてください。「新規作成」ボタンをクリックしてください。
![image]()

2.通知種別で「chatwork」を選択してください。アドレスおよびトークンに以下を入力し、「追加」ボタンをクリックしてください。
* アドレス  
https://api.chatwork.com/v2/rooms/{room ID}/messages
![image]()

3.「更新」ボタンをクリックしてください。以上で本手順は完了です。
![image]()