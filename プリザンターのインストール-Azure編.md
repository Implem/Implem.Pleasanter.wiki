# 前提となるソフトウェアの確認
プリザンターをインストールする環境に合わせて、事前の準備を行ってください。
- [プリザンターをMicrosoft Azureにインストールする](../wiki/プリザンターをMicrosoft-Azureにインストールする)

# プリザンターのインストール
1. [プリザンターのダウンロード](#section1)  
2. [プリザンターのインストール](#section2)  

## プリザンターのダウンロード<a name="section1">
1.下記のURLにアクセスし、「Download ZIP」ボタンをクリックしてください。  
https://github.com/Implem/Implem.Pleasanter  
![image](https://cloud.githubusercontent.com/assets/12204265/15097651/e369d1e6-155c-11e6-9f3d-ea010eecb550.png)

## プリザンターのインストール<a name="section2">
1.ZIPファイルを任意のフォルダに解凍してください。その後、「Implem.Pleasanter-master」フォルダを開き「Implem.Pleasanter.sln」ファイルをダブルクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097646/abdc63a6-155c-11e6-8f2a-4d69e8c57d16.png)

2.Visual Studioが起動し「Microsoft Visual Studio」ダイアログが表示されるので「いいえ(N)」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097295/e4756e16-1551-11e6-9207-c599c16ebda4.png)

3.「ソース管理」ダイアログが表示されるので「OK」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097302/155a37fa-1552-11e6-8e1f-fec4fd162258.png)

4.「セキュリティの警告」ダイアログが表示されるので「ソリューション内のすべてのプロジェクトに対して確認メッセージを表示する(A)」のチェックを外し、「OK」ボタンをクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097567/0b21d506-155a-11e6-839a-5502151821ba.png)

5.Visual Studioが起動したら「ソリューションエクスプローラー」を開き「Implem.Pleasanter\App_Data\Parameters\Rds.json」を開きます。jsonファイルが開いたら下記のパラメータを設定し保存してください。  

|パラメータ名|値|説明|
|:--|:--|:--|
|Provider|Azure|リレーショナル・データベースにMicrosoft Azure SQL Databaseを使用。|
|TimeZoneInfo|UTC|リレーショナル・データベースのタイムゾーン。|
|SaConnectionString|********|Microsoft Azure SQL Databaseの接続文字列。|
|OwnerConnectionString|********|Microsoft Azure SQL Databaseの接続文字列。|
|UserConnectionString|********|Microsoft Azure SQL Databaseの接続文字列。|

![image](https://cloud.githubusercontent.com/assets/12204265/15097640/83570bc0-155c-11e6-9562-5a3e4feb9d9a.png)

6.その他の設定を行う場合には下記の手順を実施してください。
- [LDAP認証の設定](../wiki/LDAP認証の設定)
- [メールの設定](../wiki/プリザンターからメールを送信できるように設定する)

7.「ソリューションエクスプローラー」を開き「Implem.CodeDefiner」を右クリックし、「スタートアッププロジェクトに設定(A)」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097626/3dc32dfa-155c-11e6-9461-b9abda848b57.png)

8.「ソリューションエクスプローラー」を開き「Implem.CodeDefiner」を右クリックし、「プロパティ」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097629/4903440c-155c-11e6-94f8-3f0b28cc43d0.png)

9.「デバッグ」をクリックしてください。「コマンドライン引数(N)」に「_rds」と入力してください。その後、キーボードから「CTRL+F5」と操作し「CodeDefiner」を起動してください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097612/bf855602-155b-11e6-8529-4b207caaa2ba.png)

10.「CodeDefiner」がSQL Databaseにテーブルを作成します。処理が完了するまで待ちます。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097601/41f33fec-155b-11e6-8906-9e7ec76943b4.png)

11.「ソリューションエクスプローラー」を開き「Implem.Pleasanter」を右クリックし、「公開(B)」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097656/3a2c3d98-155d-11e6-9dcb-82ff090b17ef.png)

12.「Webを発行」ダイアログが表示されるので「Microsoft Azure Web Apps(W)」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097658/42801942-155d-11e6-829a-2537704b5e5a.png)

13.「Microsoft Azure」のアカウント及び「Web Apps」のインスタンスを選択してください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097677/11904b58-155e-11e6-887f-cc825cce7e1b.png)

14.「接続」画面にパラメータが自動入力されるので、「次へ(X)」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097689/8f06ce72-155e-11e6-90da-730b2506abac.png)

15.「設定」画面で「File Publish Options」を開き「Remove additional files at destination」にチェックを入れ、「発行(P)」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/15097695/e373af98-155e-11e6-9991-1326e064e679.png)

16.Pleasanterの画面が表示されるので、以下の資格情報でログインしてください。
* 「ログインID」: Administrator
* 「パスワード」: pleasanter

![image](https://cloud.githubusercontent.com/assets/17098267/14933982/2dab0ea0-0edc-11e6-8ae1-8f8470bbe796.png)