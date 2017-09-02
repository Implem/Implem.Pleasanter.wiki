## 概要
本手順では、 **[国産オープンソースのWebデータベース「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** のデータベースとして、ローカル環境にSQL Serverをインストールします。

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
![image](https://user-images.githubusercontent.com/17098267/29605122-b59622ce-8824-11e7-81fb-4c6bc85cda85.png)

5.「Express Advanced」にチェックを付け、「ダウンロード(D)」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29605120-b4aaa8f8-8824-11e7-9b4c-a1099a30be33.png)

6.ダウンロードが完了するまで待ちます。 
![image](https://user-images.githubusercontent.com/17098267/29604014-1aa67938-8821-11e7-973e-2fa52cfa9f94.png)

<a name="section2"></a>
## SQL Server 2016 Express with Advanced Servicesのインストール
1.「SQL Serverの新規スタンドアロン インストールを実行するか、既存のインストールに機能を追加します」をクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29604330-1e3e61c2-8822-11e7-91a5-bd853611eba8.png)
  
2.「ライセンス条項に同意します。(A)」にチェックし「次へ(N)>」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/29604331-1e72383a-8822-11e7-9b4a-0ea11cb16758.png)
  
3.「Microsoft Update を使用して更新プログラムを確認する(推奨)(M)」をチェックし「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29604376-4765bf78-8822-11e7-965e-6a888bf39085.png)

4.以下の項目以外のチェックを外し「次へ(N)>」ボタンをクリックしてください。
* 「インスタンス機能」-「データベース エンジン サービス」
* 「インスタンス機能」-「データベース エンジン サービス」-「検索のためのフルテキスト抽出とセマンティック抽出」

![image](https://user-images.githubusercontent.com/17098267/29604390-5139c95e-8822-11e7-89fd-b38f8edb0a2a.png)  
  
5.「既定のインスタンス(D)」にチェックし「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29604408-649f270a-8822-11e7-9fea-f3249975820c.png)
  
6.「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29604409-64c5ab78-8822-11e7-8041-4faa3003664b.png)
  
7.「混合モード(M)(SQL Server 認証と Windows 認証)」にチェックし、任意のパスワードを設定してください。設定したパスワードは、「プリザンターのインストール」にて使用するため控えてください。その後、「次へ(N)>」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29604410-64de949e-8822-11e7-8ad9-614e694cfda2.png)

8.インストールが完了するまで待ちます。
![image](https://user-images.githubusercontent.com/17098267/29604434-7c0cc8ca-8822-11e7-83f1-24ed8670b952.png)

9.正常にインストールされていることを確認し「閉じる」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29604435-7c1b0f66-8822-11e7-8438-9efc0b980ed6.png)

10.コンピュータを再起動してください。

<a name="section3"></a>
## SQL Server 2016 Express with Advanced Servicesの設定

### TCP/IPの有効化<a name="section3.1">
1.Windows Server 2012 R2はスタートボタンをクリック、「Microsoft SQL Server 2016 Express」-「SQL Server 2016 Express 構成マネージャー」を起動してください。Windows8.1およびWindows10はWindowsキー+Rと操作し、ファイル名を指定して実行ダイアログを表示し「SQLServerManager13.msc」を実行してください。

2.左ペインにて「SQL Server ネットワークの構成」-「MSSQLSERVERのプロトコル」を選択してください。その後、右ペインにて「TCP/IP」を右クリックし「有効化(E)」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175393/71bd102c-3626-11e6-94d0-9df1953ffaca.png)
    
3.左ペインにて「SQL Serverのサービス」を選択してください。そして、右ペインにて「SQL Server(MSSQLSERVER)」を選択し「再起動(T)」をクリックしてください。
![image](https://cloud.githubusercontent.com/assets/12204265/16175399/ae781322-3626-11e6-90e5-d59a2d1499d1.png)

4.再起動が完了したら本手順は完了です。