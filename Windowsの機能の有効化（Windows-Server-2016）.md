## 概要
本手順では、 **[国産オープンソースのWebデータベース「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** の動作に必要となるIISおよびASP.NETの有効化を行います。

## Windowsの機能の有効化
1.「サーバマネージャー」を起動してください。

2.「管理(M)」メニューを開き「役割と機能の追加」をクリックしてください。  
![ws000000](https://cloud.githubusercontent.com/assets/12204265/15094762/05326a68-14ea-11e6-9156-76f980c6da70.PNG)

3.「開始する前に」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![ws000001](https://cloud.githubusercontent.com/assets/12204265/15094771/3ab67490-14ea-11e6-8567-2628e8e760c5.PNG)

4.「インストールの種類の選択」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![ws000002](https://cloud.githubusercontent.com/assets/12204265/15094776/5f47d240-14ea-11e6-88d7-6b53eed1db0e.PNG)

5.「サーバの選択」画面が表示されるので対象サーバを選択し「次へ(N)」ボタンをクリックしてください。  
![ws000003](https://cloud.githubusercontent.com/assets/12204265/15094851/f32c3612-14eb-11e6-85dc-3039e83d92c7.PNG)

6.「サーバの役割の選択」画面が表示されるので「Webサーバ(IIS)」にチェックを入れてください。  
![ws000006](https://cloud.githubusercontent.com/assets/12204265/15094784/85ec27b6-14ea-11e6-903f-ae5e82ce0850.PNG)

7.「Webサーバ(IIS)に必要な機能を追加しますか？」画面が表示されるので「機能の追加」ボタンをクリックしてください。  
![ws000005](https://cloud.githubusercontent.com/assets/12204265/15094783/85c34602-14ea-11e6-8090-4fab687ec0a0.PNG)

8.「Webサーバ(IIS)」にチェックが入ったことを確認し「次へ(N)」ボタンをクリックしてください。  
![ws000006](https://cloud.githubusercontent.com/assets/12204265/15094864/72af2f0c-14ec-11e6-8c6a-ca8bb4f10b22.PNG)

9.「機能の選択」画面が表示されるので「.NET Framework 3.5 Features」にチェックを入れ「次へ(N)」ボタンをクリックしてください。
![ws000007](https://cloud.githubusercontent.com/assets/12204265/15094786/86101658-14ea-11e6-9411-d6240d46de19.PNG)  

10.「Webサーバの役割(IIS)」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![ws000008](https://cloud.githubusercontent.com/assets/12204265/15094785/86103476-14ea-11e6-85aa-028628d82ed1.PNG)

11.「役割サービスの選択」画面が表示されるので「アプリケーション開発」配下の「ASP.NET 4.5」にチェックを入れてください。  
![ws000009](https://cloud.githubusercontent.com/assets/12204265/15094790/8613f638-14ea-11e6-8e17-8cbfcd16aa68.PNG)

12.「ASP.NET 4.5に必要な機能を追加しますか？」画面が表示されるので「機能の追加」ボタンをクリックしてください。  
![ws000010](https://cloud.githubusercontent.com/assets/12204265/15094787/8610b0d6-14ea-11e6-88bb-4887876ede72.PNG)

13.「ASP.NET 4.5」にチェックが入ったことを確認し「次へ(N)」ボタンをクリックしてください。  
![ws000011](https://cloud.githubusercontent.com/assets/12204265/15094789/86116d64-14ea-11e6-82d9-281aaa0dd3e8.PNG)

14.「インストールオプションの確認」画面が表示されるので「インストール(I)」ボタンをクリックしてください。  
![ws000012](https://cloud.githubusercontent.com/assets/12204265/15094788/8610afbe-14ea-11e6-9d2e-def393b331e4.PNG)

15.インストールの完了を待ちます。
![ws000013](https://cloud.githubusercontent.com/assets/12204265/15094791/863c65f0-14ea-11e6-981a-2f75e080516a.PNG)

16.インストールの完了後、「閉じる」ボタンをクリックしてください。本手順は完了です。