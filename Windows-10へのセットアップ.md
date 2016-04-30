#概要
Windows 10へセットアップするには下記の手順を実施します。  

## 前提となるソフトウェアのインストール及び設定
- [Windowsの機能の有効化](../wiki/Windowsの機能の有効化)
- [SQL Server 2014のインストール](../wiki/SQL Server 2014のインストール)
- [web deploy 3.5のインストール](../wiki/web deploy 3.5のインストール)

## プリザンターのダウンロード

## プリザンターのインストール及び設定
1.zipファイルを解凍して下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14933969/d4007d2c-0edb-11e6-85cc-4d8df33e7a35.png)
  
2.「SetupWebsite」を右クリックし、「管理者として実行(A)」をクリックして下さい。
![image](https://cloud.githubusercontent.com/assets/17098267/14933968/c9085b74-0edb-11e6-8aba-f676f057e237.png)
  
3.「C:\inetpub\wwwroot\pleasanter\App_Data\Parameters」を開き、Rds.jsonの修正を行います。
![image](https://cloud.githubusercontent.com/assets/17098267/14933975/df8794e6-0edb-11e6-825c-82582443590b.png)
![image](https://cloud.githubusercontent.com/assets/17098267/14933976/ebb7f364-0edb-11e6-91cc-a2785cffec39.png)
![image](https://cloud.githubusercontent.com/assets/17098267/14933977/f8944dd0-0edb-11e6-98a8-3caf6ae7519a.png)
![image](https://cloud.githubusercontent.com/assets/17098267/14933979/13a27cf0-0edc-11e6-8d45-4449028be99f.png)
![image](https://cloud.githubusercontent.com/assets/17098267/14933982/2dab0ea0-0edc-11e6-8ae1-8f8470bbe796.png)
![image](https://cloud.githubusercontent.com/assets/17098267/14933983/361bdd12-0edc-11e6-8581-2f7fd0141294.png)
「SetupDatabase.bat」を右クリックし、「管理者として実行(A)」をクリックして下さい。  
  
インターネットインフォメーションサービスにてプリザンターを起動します。
