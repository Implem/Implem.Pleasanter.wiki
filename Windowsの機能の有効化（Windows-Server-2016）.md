## 概要
本手順では、 **[国産オープンソースのWebデータベース「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** の動作に必要となるIISおよびASP.NETの有効化を行います。

## Windowsの機能の有効化
1.「サーバマネージャー」を起動してください。

2.「管理(M)」メニューを開き「役割と機能の追加」をクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32476618-d29bd76a-c3bb-11e7-97af-042f88d92e91.png)

3.「開始する前に」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477185-a9dc8118-c3bf-11e7-9fa6-351ce03b65a5.png)

4.「インストールの種類の選択」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477186-aa04439c-c3bf-11e7-8a70-042aef9e44e7.png)

5.「サーバの選択」画面が表示されるので対象サーバを選択し「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477184-a9b4ac42-c3bf-11e7-82a4-bcfa1ea10793.png)

6.「サーバの役割の選択」画面が表示されるので「Webサーバ(IIS)」にチェックを入れてください。  
![image](https://user-images.githubusercontent.com/17098267/32477236-06b35bdc-c3c0-11e7-8f38-4e7cf7ff3b00.png)

7.「Webサーバ(IIS)に必要な機能を追加しますか？」画面が表示されるので「管理ツールを含める(存在する場合)」にチェックを付け、「機能の追加」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477249-201c9c8c-c3c0-11e7-9d3a-611a138dbca7.png)

8.「Webサーバ(IIS)」にチェックが入ったことを確認し「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477266-3a74d630-c3c0-11e7-8bb8-51fba5c770ae.png)

9.「機能の選択」画面が表示されるので「.NET Framework 3.5 Features」にチェックを入れ「次へ(N)」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/32477276-489c46ee-c3c0-11e7-84f6-ca6a94d09f83.png)

10.「Webサーバの役割(IIS)」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477287-54c4961a-c3c0-11e7-8701-388f115c214d.png)

11.「役割サービスの選択」画面が表示されるので「アプリケーション開発」配下の「ASP.NET 4.6」にチェックを入れてください。  
![image](https://user-images.githubusercontent.com/17098267/32477298-652c407a-c3c0-11e7-8498-6fa5890ff0d0.png)

12.「ASP.NET 4.6に必要な機能を追加しますか？」画面が表示されるので「機能の追加」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477303-75f61a3e-c3c0-11e7-8815-f679ccb7391e.png)

13.「ASP.NET 4.6」にチェックが入ったことを確認し「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477312-8313453e-c3c0-11e7-8ccf-593cfab0e016.png)

14.「インストールオプションの確認」画面が表示されるので「インストール(I)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/32477317-8d901564-c3c0-11e7-83ee-f57ce743ab31.png)

15.インストールの完了を待ちます。
![image](https://user-images.githubusercontent.com/17098267/32477325-9886fc58-c3c0-11e7-9a73-0dd4b19c8c4c.png)

16.インストールの完了後、「閉じる」ボタンをクリックしてください。本手順は完了です。