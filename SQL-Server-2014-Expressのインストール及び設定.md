## 注意事項
SQL Server 2014 Expressはデータベースの最大容量が10GBに制限されています。10GBを超えて使用する場合には上位Editionへの移行またはMicrosoft Azureへの移行が必要です。

## SQL Server 2014 Expressのインストール及び設定
1. [SQL Server 2014 Expressのダウンロード](#section1)  
2. [SQL Server 2014 Expressのインストール](#section2)  
3. [SQL Server 2014 Expressの設定](#section3)  

## SQL Server 2014 Expressのダウンロード<a name="section1">
1.以下のURLにアクセスし、「ダウンロード」ボタンをクリックして下さい。　　
<http://www.microsoft.com/ja-jp/download/details.aspx?id=42299>
![image](https://cloud.githubusercontent.com/assets/17098267/14980331/bf0c4b38-1162-11e6-802d-4cf118cd1e12.png)
  
2.「ExpressAdv 64BIT\SQLEXPRADV_x64_JPN.exe」にチェックを付け、「次へ」ボタンをクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14980337/c70b12b0-1162-11e6-8c3f-87e404ca637f.png)
  
3.ダウンロードが開始されます。
![image](https://cloud.githubusercontent.com/assets/17098267/14980340/ca519124-1162-11e6-83a1-f56d66bb6e57.png)

## SQL Server 2014 Expressのインストール<a name="section2">
1.「SQL Serverの新規スタンドアロン インストールを実行するか、既存のインストールに機能を追加します」をクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/15091911/d9f386bc-1493-11e6-9359-7e7fb0a9ea59.png)
  
2.「ライセンス条項に同意します。(A)」にチェックを付け、「次へ(N)>」ボタンをクリックして下さい。  
![image](https://cloud.githubusercontent.com/assets/17098267/15091904/b1997960-1493-11e6-952c-ef8533dcf31a.png)
  
3.「次へ(N)>」ボタンをクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14933865/a915b1e4-0ed7-11e6-9391-4cc6d9888227.png)
  
4.以下の項目にチェックを付け、「次へ(N)>」ボタンをクリックして下さい。
* 「インスタンス機能」-「データベース エンジンサービス」
* 「共有機能」-「管理ツール-基本」-「管理ツール-完全」
  
![image](https://cloud.githubusercontent.com/assets/17098267/14933866/b2a42a10-0ed7-11e6-8570-24769e413998.png)
  
5.「既定のインスタンス(D)」にチェックを付け、「次へ(N)>」ボタンをクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14933868/bee8b3ae-0ed7-11e6-80d0-1a290dcd2535.png)
  
6.「次へ(N)>」ボタンをクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14933871/c8f31a1a-0ed7-11e6-8e7f-8a5cfb840367.png)
  
7.「混合モード(M)(SQL Server認証とWindows認証)」にチェックを付け、任意のパスワードを設定して下さい。  
(設定した任意のパスワードは、「プリザンターのインストール」にて使用するため控えて下さい。)  
その後、「次へ(N)>」ボタンをクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14933875/e3844c46-0ed7-11e6-9460-4b5dcb3f5866.png)
  
8.正常にインストールされていることを確認し、「閉じる」ボタンをクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14933877/edc42d70-0ed7-11e6-90e4-2fb4f676aace.png)

## SQL Server 2014 Expressの設定<a name="section3">
* [TCP/IPの有効化](#section3.1)

### TCP/IPの有効化<a name="section3.1">
1.スタートボタンをクリックして下さい。その後、Windows10は「すべてのアプリ」、Windows Server 2012 R2は画面左下の「下矢印」をクリックし、「Microsoft SQL Server 2014 Express」-「SQL Server 2014 Express 構成マネージャー」を起動して下さい。
  
2.左ペインにて「SQL Server ネットワークの構成」-「MSSQLSERVERのプロトコル」を選択する。そして、右ペインにて「TCP/IP」を右クリックし、「有効化(E)」をクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/15092646/e9684c4c-14aa-11e6-936e-2c071e25e50b.png)
    
3.左ペインにて「SQL Serverのサービス」を選択する。そして、右ペインにて「SQL Server(MSSQLSERVER)」を選択し、「再起動(T)」をクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/15072556/800af61e-13ce-11e6-9205-ebe2df222241.png)

4.再起動が完了したら本手順は完了です。