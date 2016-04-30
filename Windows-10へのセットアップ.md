#概要
Windows 10へセットアップするには下記の手順を実施します。  

## 前提となるソフトウェアのインストール及び設定
1.コントロールパネル-「Windowsの機能の有効化または無効化」からインストール  
* 　ASP.NET 4.6(要求のフィルタリングも有効化された)  
* 　.NET 拡張機能 3.5  
* 　IIS 管理コンソール  
* 　静的なコンテンツ  

2.SQL Server 2014 Express ADV 64bit  
　[インストール時の設定]  
　→内田さんのスクリーンショットを参照  
　→既定のインスタンスで設定  
　→混合モード  
  
　[インストール後の設定]  
　tcp/ipの設定  
　→サービスの再起動  
　saのパスワード設定  
  
3.web deploy 3.5  
<https://www.microsoft.com/ja-jp/download/details.aspx?id=39277>

## プリザンターのダウンロード
1.下記のサイトからzipファイルをダウンロードします。  
<http://pleasanter.org/>

## プリザンターのインストール及び設定
1.zipを解凍。  
2.SetupWebsite.batを管理者として実行。  
3.以下にParameters.jsonが作成されるので、saのパスワードをセット。  
C:\inetpub\wwwroot\pleasanter\App_Data\Definitions\parameters.json    
4.SetupDatabase.batを管理者として実行。    
<5.http://localhost/pleasanter　を開く。 style=color:red>   

| Left align | Right align | Center align |
|:-----------|------------:|:------------:|
| This       |        This |     This     |
| column     |      column |    column    |
| will       |        will |     will     |
| be         |          be |      be      |
| left       |       right |    center    |
| aligned    |     aligned |   aligned    |

*   A list item with a blockquote:

    > This is a blockquote
    > inside a list item.

![image](https://cloud.githubusercontent.com/assets/17098267/14933722/4d89bce8-0ed3-11e6-9251-357adf29324b.png)
