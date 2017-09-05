## 概要
本手順では、 **[脱エクセルを実現する情報共有ツール「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** からchatworkに通知をするための設定を行います。

## 前提条件
chatworkのユーザ登録を行ってください。  
http://www.chatwork.com/ja/

## room IDおよびAPIトークンの取得
chatworkにログインしてください。  
http://www.chatwork.com/ja/

### room IDの取得
1.URLの#!ridより右の番号を控えてください。この番号がroom IDです。
![image](https://user-images.githubusercontent.com/17098267/30058667-f70e70b0-9276-11e7-817f-93830b7955b3.png)

### APIトークンの取得
1.画面右上のユーザ名をクリックし、動作設定を開いてください。
![image](https://user-images.githubusercontent.com/17098267/30058665-f70bd86e-9276-11e7-861f-c338e12a674b.png)

2.「API発行」タブを開いてください。その後、チャットワークのパスワードを入力し、「表示」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/30058664-f6fae964-9276-11e7-891a-d95cc1ccd789.png)

3.表示されたAPIトークンを控えてください。
![image](https://user-images.githubusercontent.com/17098267/30058666-f70e4a40-9276-11e7-9cdc-16556851d35b.png)

## プリザンターの設定
1.通知を設定するテーブルを選択し、「テーブルの管理」-「通知」タブを開いてください。「新規作成」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/30058663-f6d9126c-9276-11e7-89f9-f40f19a71e27.png)

2.通知種別で「chatwork」を選択してください。アドレスおよびトークンに以下を入力し、「追加」ボタンをクリックしてください。
* アドレス　→　https://api.chatwork.com/v2/rooms/{room ID}/messages  
{room ID}部分は、控えていたroom IDに置き換えてください。
* トークン　→　控えていたAPIトークン

![image](https://user-images.githubusercontent.com/17098267/30058752-42ba1762-9277-11e7-9b78-dea4814b7c9e.png)

3.「更新」ボタンをクリックしてください。以上で本手順は完了です。
![image](https://user-images.githubusercontent.com/17098267/30058751-429cd896-9277-11e7-8d31-35af5ff094bd.png)