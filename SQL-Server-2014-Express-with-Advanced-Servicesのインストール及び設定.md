## 概要
本手順では、 **[脱エクセルを実現する情報共有ツール「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** のデータベースとして、ローカル環境にSQL Serverをインストールします。

## 注意事項
SQL Server 2014 Express with Advanced Servicesはデータベースの最大容量が10GBに制限されています。10GBを超えて使用する場合には上位Editionへの移行またはMicrosoft Azureへの移行が必要です。

## SQL Server 2014 Express with Advanced Servicesのインストールおよび設定
1. [SQL Server 2014 Express with Advanced Servicesのダウンロード](#section1)  
2. [SQL Server 2014 Express with Advanced Servicesのインストール](#section2)  
3. [SQL Server 2014 Express with Advanced Servicesの設定](#section3)  

## SQL Server 2014 Express with Advanced Servicesのダウンロード<a name="section1">
1.以下のURLにアクセスし「ダウンロード」ボタンをクリックしてください。　　
<https://www.microsoft.com/ja-jp/download/details.aspx?id=42299&lc=1041>
![image](https://user-images.githubusercontent.com/17098267/29481628-76877ef2-84be-11e7-8034-c48684b9ca1b.png)
  
2.「ExpressAdv 64BIT\SQLEXPRADV_x64_JPN.exe」にチェックを付け、「次へ」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29481627-76825f44-84be-11e7-9f6e-73db8fc43a83.png)
  
3.ダウンロードが完了するまで待ちます。 

4.ダウンロードしたファイルを実行し、任意の場所に展開してください。

## SQL Server 2014 Express with Advanced Servicesのインストール<a name="section2">
1.「SQL Serverの新規スタンドアロン インストールを実行するか、既存のインストールに機能を追加します」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175320/b23d3abc-3623-11e6-9993-005cacb34d96.png)
  
2.「ライセンス条項に同意します。(A)」にチェックし「次へ(N)>」ボタンをクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/12204265/16175325/dabb3854-3623-11e6-9627-1aaae19427de.png)
  
3.「Microsoft Update を使用して更新プログラムを確認する(推奨)(M)」をチェックし「次へ(N)>」ボタンをクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175326/fd3ff8b0-3623-11e6-8d5d-a6f3236b7681.png)

4.「次へ(N)」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175327/48938098-3624-11e6-89cb-8fc4a009a806.png)
  
5.以下の項目以外のチェックを外し「次へ(N)>」ボタンをクリックしてください。
* 「インスタンス機能」-「データベース エンジン サービス」
  
![image](https://cloud.githubusercontent.com/assets/12204265/16175328/6d5eee58-3624-11e6-80bf-310a18c82a22.png)
  
6.「既定のインスタンス(D)」にチェックし「次へ(N)>」ボタンをクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175331/bd95a9fc-3624-11e6-888d-64b8bbbffd06.png)
  
7.「次へ(N)>」ボタンをクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175340/e21581bc-3624-11e6-93d4-4942484a6118.png)
  
8.「混合モード(M)(SQL Server 認証と Windows 認証)」にチェックし、任意のパスワードを設定してください。設定したパスワードは、「プリザンターのインストール」にて使用するため控えてください。その後、「次へ(N)>」ボタンをクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175346/0e246d22-3625-11e6-9cc6-e135fdee5469.png)

9.インストールが完了するまで待ちます。
![image](https://cloud.githubusercontent.com/assets/12204265/16175369/8c9b4f18-3625-11e6-8f21-2fd70ee798b6.png)

10.下記のダイアログが表示された場合には「OK」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175378/efce927a-3625-11e6-9564-c27e8c7258a0.png)
  
11.正常にインストールされていることを確認し「閉じる」ボタンをクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175382/18ae702a-3626-11e6-915e-fc1f24a3988c.png)

12.コンピュータを再起動してください。

## SQL Server 2014 Express with Advanced Servicesの設定<a name="section3">

### TCP/IPの有効化<a name="section3.1">
1.Windows Server 2012 R2はスタートボタンをクリック、「Microsoft SQL Server 2014 Express with Advanced Services」-「SQL Server 2014 Express with Advanced Services 構成マネージャー」を起動してください。Windows10はWindowsキー+Rと操作し、ファイル名を指定して実行ダイアログを表示し「SQLServerManager13.msc」を実行してください。

2.左ペインにて「SQL Server ネットワークの構成」-「MSSQLSERVERのプロトコル」を選択してください。その後、右ペインにて「TCP/IP」を右クリックし「有効化(E)」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175393/71bd102c-3626-11e6-94d0-9df1953ffaca.png)
    
3.左ペインにて「SQL Serverのサービス」を選択してください。そして、右ペインにて「SQL Server(MSSQLSERVER)」を選択し「再起動(T)」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175399/ae781322-3626-11e6-90e5-d59a2d1499d1.png)

4.再起動が完了したら本手順は完了です。