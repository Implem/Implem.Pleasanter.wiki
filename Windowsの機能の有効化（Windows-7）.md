<a name="top"></a>
## 概要
本手順では、 **[国産オープンソースのWebデータベース「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** の動作に必要となるIISおよびASP.NETの有効化を行います。

## Windowsの機能の有効化（Windows 7）
1. [Windowsの機能の有効化](#section1)  
2. [.NET Framework 4.6のインストール](#section2)  
3. [ASP.NET 4のインストール](#section3)  

<a name="section1"></a>
## Windowsの機能の有効化
1. スタートボタンをクリックし、「コントロールパネル(P)」をクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/29481362-5ded40b4-84bb-11e7-9319-e2ccaf6963b8.png)

1. 「プログラム」をクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/29481384-b948ad9a-84bb-11e7-8ef7-41496723bede.png)
  
1. 「Windowsの機能の有効化または無効化」をクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/29482119-0649ae14-84c6-11e7-890c-f7e79edb611c.png)
  
1. 以下の項目にチェックを付けてください。  
Microsoft .NET Framework 3.5.1（下記画像のように設定）  
![image](https://user-images.githubusercontent.com/12204265/36409325-398efe18-164e-11e8-8c10-5530e0762835.png)

1. 以下の項目にチェックを付けてください。  
インターネット インフォメーション サービス（下記画像のように設定）  
![image](https://user-images.githubusercontent.com/12204265/36412212-980931d0-165c-11e8-9c09-91e08b5a79c5.png)

1. 以下の項目にチェックを付けてください。  
インターネット インフォメーション サービス - World Wide Webサービス - HTTP共通機能 - 静的コンテンツ（下記画像のように設定）  
![image](https://user-images.githubusercontent.com/12204265/36412289-e52d07de-165c-11e8-84bd-6749b6d3af55.png)

1. 以下の項目にチェックを付け、「OK」ボタンをクリックしてください。  
インターネット インフォメーション サービス - World Wide Webサービス - アプリケーション開発機能 - ASP.NET（下記画像のように、4つのチェックが自動的に入ります）  
![image](https://user-images.githubusercontent.com/12204265/36409422-cde41b70-164e-11e8-927b-d8be6be329a6.png)

1. インストールが完了するまで待ちます。  
![image](https://user-images.githubusercontent.com/17098267/29481474-8cb21c70-84bc-11e7-8a09-11a2b39c9336.png)

1. インストールが完了したら本手順は完了です。  

<a name="section2"></a>
## .NET Framework 4.6のインストール
1. 以下のURLにアクセスし「ダウンロード」ボタンをクリックしてください。  
<https://www.microsoft.com/ja-jp/download/details.aspx?id=48130>
![image](https://user-images.githubusercontent.com/17098267/29482313-196ff706-84ca-11e7-849d-ee7851f83be9.png)
  
1. ダウンロードしたファイルを実行してください。  
  
1. 「同意する(A)」にチェックを付け、「インストール(I)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/29482314-1975c618-84ca-11e7-9d1c-2adb7a67cfb8.png)

1. インストールが完了するまで待ちます。  
![image](https://user-images.githubusercontent.com/17098267/29482316-19788a88-84ca-11e7-8cc2-2902afa0184b.png)

1. 「完了(F)」ボタンをクリックしてください。本手順は完了です。  
![image](https://user-images.githubusercontent.com/17098267/29482312-196c009c-84ca-11e7-89f9-547489de675f.png)

<a name="section3"></a>
## ASP.NET 4のインストール
1.  コマンドプロンプトを管理者として実行します。  
スタートメニューを開き、「すべてのプログラム」-。「アクセサリ」-「コマンドプロンプト」を開いてください。「コマンドプロンプト」を右クリックし、「管理者として実行（A）」をクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/29482091-99a1f456-84c5-11e7-9e19-054d4ed79d1a.png)

1. 以下を入力して実行します。
「C:\Windows\Microsoft.NET\Framework64\v4.0.30319\aspnet_regiis -i」  
![image](https://user-images.githubusercontent.com/17098267/29482092-99b8c438-84c5-11e7-8731-ed9cc8369710.png)

1. 「ASP.NET（4.0.30319）のインストールが完了しました」と表示されたら本手順は完了です。  

[<< 前の手順へ](../wiki/プリザンターをWindows-7にインストールする)　　[↑トップに戻る](#top)　　[次の手順へ >>](../wiki/SQL-Server-2014-Express-with-Advanced-Servicesのインストール及び設定)  
  
[トップページ](../wiki/プリザンターの使い方マニュアル)  
  
[プリザンターをWindows 7にインストールする](../wiki/プリザンターをWindows-7にインストールする)  