## 概要
本手順では、 **[国産オープンソースのWebデータベース「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** のデータベースとして、ローカル環境にSQL Serverをインストールします。

## 注意事項
SQL Server 2017 Express with Advanced Servicesはデータベースの最大容量が10GBに制限されています。10GBを超えて使用する場合には上位Editionへの移行またはMicrosoft Azureへの移行が必要です。

## SQL Server 2017 Express with Advanced Servicesのインストールおよび設定
1. [SQL Server 2017 Express with Advanced Servicesのダウンロード](#section1)  
1. [SQL Server 2017 Express with Advanced Servicesのインストール](#section2)  
1. [SQL Server 2017 Express with Advanced Servicesの設定](#section3)  

<a name="section1"></a>
## SQL Server 2017 Express with Advanced Servicesのダウンロード
1. 以下のURLにアクセスしExpress エディションの「今すぐダウンロード」ボタンをクリックしてください。  
<https://www.microsoft.com/ja-jp/sql-server/sql-server-downloads>
![image](https://user-images.githubusercontent.com/12204265/36057182-9597b57c-0e4e-11e8-84b0-c89668562a64.png)

1. ファイルのダウンロードが完了したら「実行(R)」ボタンをクリックしてください。 
![image](https://user-images.githubusercontent.com/12204265/36057205-df6daeae-0e4e-11e8-854b-6ac3675cfcce.png)
  
1. 「次のプログラムにこのコンピュータへの変更を許可しますか？」と表示されるので「はい(Y)」ボタンをクリックしてください。  

1. 「メディアのダウンロード(D)」をクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057223-06fc1910-0e4f-11e8-857d-5cdb293aeadb.png)

1. 「Express Advanced」にチェックを付け、「ダウンロード(D)」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/12204265/36057236-2b8e4668-0e4f-11e8-9881-cced5c74598f.png)

1. ダウンロードが完了するまで待ちます。  
![image](https://user-images.githubusercontent.com/12204265/36057269-6e4a5924-0e4f-11e8-997e-2939b5019e27.png)

1. 「ダウンロードに成功しました。」と表示されたら「フォルダーを開く」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057332-184e2ea0-0e50-11e8-9bbb-05e9d68345b6.png)

<a name="section2"></a>
## SQL Server 2017 Express with Advanced Servicesのインストール
1. 「SQLEXPRADV_x64_JPN」をダブルクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057377-a21aa05a-0e50-11e8-8659-5ad454d87ec3.png)

1. 「展開されたファイルのディレクトリの選択」ダイアログが表示されるので「OK」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057404-f0b87692-0e50-11e8-9773-62ef1da51451.png)

1. 展開の準備が完了するまで待ちます。  
![image](https://user-images.githubusercontent.com/12204265/36057419-1d914568-0e51-11e8-8cde-133719544cd3.png)

1. 「SQL Serverの新規スタンドアロン インストールを実行するか、既存のインストールに機能を追加」をクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057429-65b7dd66-0e51-11e8-8b70-1c43d472e69f.png)
  
1. 「ライセンス条項に同意します。(A)」にチェックし「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057441-88bcdef6-0e51-11e8-9651-c8923055c6a3.png)
  
1. 「Microsoft Update を使用して更新プログラムを確認する(推奨)(M)」をチェックし「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057451-a0632f56-0e51-11e8-944d-b131078451bd.png)

1. 「インストール ルール」の画面で「次へ(N)」をクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057490-2665c5f0-0e52-11e8-8290-7191b7ef1448.png)

1. 「データベース エンジン サービス」および「検索のためのフルテキスト抽出とセマンティック抽出」のみにチェックを行い「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057513-6a4ffe70-0e52-11e8-9c69-5df9936bf161.png)
  
1. 「既定のインスタンス(D)」にチェックし「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057532-9a52731e-0e52-11e8-8337-b48fce928fb7.png)

1. 「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057953-7a24c7b6-0e59-11e8-8774-efc0c7e52641.png)
  
1. 「混合モード(M)(SQL Server 認証と Windows 認証)」にチェックし、任意のパスワードを設定してください。設定したパスワードは、「プリザンターのインストール」にて使用するため控えてください。その後、「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/12204265/36057966-adf1f06e-0e59-11e8-82a2-1059cd77b3e0.png)

1. インストールが完了するまで待ちます。  
![image](https://user-images.githubusercontent.com/12204265/36057976-dbe5182a-0e59-11e8-8c85-18a7c5f8c30a.png)

1. 正常にインストールされていることを確認し「閉じる」ボタンをクリックしてください。  

![image](https://user-images.githubusercontent.com/12204265/36058017-0631da4a-0e5b-11e8-8dc6-32c5c14c4473.png)




1. コンピュータを再起動してください。

<a name="section3"></a>
## SQL Server 2017 Express with Advanced Servicesの設定

### TCP/IPの有効化<a name="section3.1">
1.スタートボタンをクリック、「Microsoft SQL Server 2017」-「SQL Server 2017 構成マネージャー」を起動してください。

2.左ペインにて「SQL Server ネットワークの構成」-「MSSQLSERVERのプロトコル」を選択してください。その後、右ペインにて「TCP/IP」を右クリックし「有効化(E)」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175393/71bd102c-3626-11e6-94d0-9df1953ffaca.png)
    
3.左ペインにて「SQL Serverのサービス」を選択してください。そして、右ペインにて「SQL Server(MSSQLSERVER)」を選択し「再起動(T)」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175399/ae781322-3626-11e6-90e5-d59a2d1499d1.png)

4.再起動が完了したら本手順は完了です。