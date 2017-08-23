## 概要
本手順では、 **[脱エクセルを実現する情報共有ツール「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** のデータベースとして、ローカル環境にSQL Serverをインストールします。

## 注意事項
SQL Server 2016 Express with Advanced Servicesはデータベースの最大容量が10GBに制限されています。10GBを超えて使用する場合には上位Editionへの移行またはMicrosoft Azureへの移行が必要です。

## SQL Server 2016 Express with Advanced Servicesのインストールおよび設定
1. [SQL Server 2016 Express with Advanced Servicesのダウンロード](#section1)  
2. [SQL Server 2016 Express with Advanced Servicesのインストール](#section2)  
3. [SQL Server 2016 Express with Advanced Servicesの設定](#section3)  

<a name="section1"></a>
## SQL Server 2016 Express with Advanced Servicesのダウンロード
1.以下のURLにアクセスし「ダウンロード」ボタンをクリックしてください。　　
<https://www.microsoft.com/ja-JP/download/details.aspx?id=54284 >
![image](https://user-images.githubusercontent.com/17098267/29604018-1ad18c5e-8821-11e7-93cb-5ca3524b0448.png)

2.「実行(R)」ボタンをクリックしてください。 
![image](https://user-images.githubusercontent.com/17098267/29604015-1aca15d2-8821-11e7-9491-06150286759f.png)
  
3.「次のプログラムにこのコンピュータへの変更を許可しますか？」と表示されるので「はい(Y)」ボタンをクリックしてください。

4.「メディアのダウンロード」をクリックしてください。 
![image](https://user-images.githubusercontent.com/17098267/29604017-1acea372-8821-11e7-88b6-eba6a5141a38.png)

5.「Express Advanced」にチェックを付け、「ダウンロード(D)」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29604016-1acc4186-8821-11e7-9b66-99a3e2d22c15.png)

6.ダウンロードが完了するまで待ちます。 
![image](https://user-images.githubusercontent.com/17098267/29604014-1aa67938-8821-11e7-973e-2fa52cfa9f94.png)

## SQL Server 2016 Express with Advanced Servicesのインストール<a name="section2">
1.「SQL Serverの新規スタンドアロン インストールを実行するか、既存のインストールに機能を追加します」をクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29481772-355b13f6-84c0-11e7-8938-74800e1a049f.png)
  
2.「ライセンス条項に同意します。(A)」にチェックし「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/29481777-4bf2c4ce-84c0-11e7-9a85-ba7a8c2316e7.png)
  
3.「Microsoft Update を使用して更新プログラムを確認する(推奨)(M)」をチェックし「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29483234-f2b492ee-84dc-11e7-8a03-b775d1a557ac.png)

4.以下の項目以外のチェックを外し「次へ(N)>」ボタンをクリックしてください。
* 「インスタンス機能」-「データベース エンジン サービス」
* 「インスタンス機能」-「データベース エンジン サービス」-「検索のためのフルテキスト抽出とセマンティック抽出」

![image](https://user-images.githubusercontent.com/17098267/29481781-6fb8e3fc-84c0-11e7-8470-5f1bf4c6cf0e.png)  
  
5.「既定のインスタンス(D)」にチェックし「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29481787-7e325af8-84c0-11e7-9261-d3636a2ee834.png)
  
6.「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29481790-88589984-84c0-11e7-9e8d-17ff195db10c.png)
  
7.「混合モード(M)(SQL Server 認証と Windows 認証)」にチェックし、任意のパスワードを設定してください。設定したパスワードは、「プリザンターのインストール」にて使用するため控えてください。その後、「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29483237-f2ef497a-84dc-11e7-8998-eba9f03d672d.png)

8.インストールが完了するまで待ちます。
![image](https://user-images.githubusercontent.com/17098267/29483235-f2e14370-84dc-11e7-9a06-c3a8d674a494.png)

9.正常にインストールされていることを確認し「閉じる」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29483236-f2e6cb2e-84dc-11e7-935d-0b2c62998f5e.png)

10.コンピュータを再起動してください。

## SQL Server 2016 Express with Advanced Servicesの設定<a name="section3">

### TCP/IPの有効化<a name="section3.1">
1.Windows7はWindowsキー+Rと操作し、ファイル名を指定して実行ダイアログを表示し「SQLServerManager12.msc」を実行してください。

2.左ペインにて「SQL Server ネットワークの構成」-「MSSQLSERVERのプロトコル」を選択してください。その後、右ペインにて「TCP/IP」を右クリックし「有効化(E)」をクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29481870-a71a73f0-84c1-11e7-948e-c107645217d2.png)
    
3.左ペインにて「SQL Serverのサービス」を選択してください。そして、右ペインにて「SQL Server(MSSQLSERVER)」を選択し「再起動(T)」をクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29481871-a72082e0-84c1-11e7-9aa6-53225c59a945.png)

4.再起動が完了したら本手順は完了です。