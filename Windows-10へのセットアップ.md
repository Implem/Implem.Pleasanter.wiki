#概要
Windows 10へセットアップするには下記の手順を実施します。  

# [事前準備]
1.コントロールパネル-「Windowsの機能の有効化または無効化」からインストール  
　ASP.NET 4.6(要求のフィルタリングも有効化された)  
　.NET 拡張機能 3.5  
　IIS 管理コンソール  
　静的なコンテンツ  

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
(SetupWebsite.batのImplem.Pleasanter.deploy.cmdを正常終了させるために必要)

[Implemの導入]
１．zipを解凍。
２．SetupWebsite.batを管理者として実行。
３．以下にParameters.jsonが作成されるので、saのパスワードをセット。
　　C:\inetpub\wwwroot\pleasanter\App_Data\Definitions\parameters.json
４．SetupDatabase.batを管理者として実行。
５．http://localhost/pleasanter　を開く。
