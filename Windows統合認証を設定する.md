# 概要
# Windows統合認証を設定
## Windows認証のインストール
1.「サーバマネージャー」を起動してください。

2.「管理(M)」メニューを開き「役割と機能の追加」をクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196724-6fc44476-d124-11e7-9ccd-660ecc26dbcd.png)

3.「開始する前に」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196750-9a976c14-d124-11e7-906e-a1d161595a88.png)

4.「インストールの種類の選択」画面が表示されるので「次へ(N)」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/33196751-9acd51b2-d124-11e7-9eb2-da22621cdcbf.png)

5.「サーバの選択」画面が表示されるので対象サーバを選択し「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196752-9b0044be-d124-11e7-8a4e-202fe421aa52.png)

6.「サーバの役割の選択」画面が表示されるので「Windows 認証」にチェックを入れてください。 
![image](https://user-images.githubusercontent.com/17098267/33196768-b6740730-d124-11e7-8bfd-ca35ca2cc69c.png)

7.「Windows 認証」にチェックが入ったことを確認し「次へ(N)」ボタンをクリックしてください。  
![image]()

8.「インストールオプションの確認」画面が表示されるので「インストール(I)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196779-c952951a-d124-11e7-96ac-08da52f1142c.png)

9.インストールの完了を待ちます。
![image](https://user-images.githubusercontent.com/17098267/33196791-da5a60b8-d124-11e7-825e-ee0ccba6e84d.png)

10.インストールの完了後、「閉じる」ボタンをクリックしてください。本手順は完了です。
![image](https://user-images.githubusercontent.com/17098267/33196793-e267b1a2-d124-11e7-9db6-e45bc37f2b12.png)

## Webconfigの修正
1.「コンピューターの管理」を起動します。Windowsキー+Rと操作し、ファイル名を指定して実行ダイアログを表示し「compmgmt.msc」を実行してください。

2.左ペインにて、「コンピューターの管理(ローカル)」-「サービスとアプリケーション」-「インターネットインフォメーションサービス」を選択し、中央ペインにて「サイト」-「Default Web Site」-「pleasanter」をクリックしてください。

3.「認証」をクリックします。

4.「Windows 認証」を"有効"。それ以外を"無効"にします。

## Webconfigの修正
1.下記のフォルダを開きます。

2.メモ帳などで「Web.config」を開きます。

3.下記の項目を修正します。