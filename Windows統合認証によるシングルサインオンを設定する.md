# 概要
Active Directoryがある環境では、認証統合を行う事が可能です。また、クライアントPCがドメインに参加している場合、Windows統合認証により、シングルサインオンを実現する事が可能です。

# 前提となる設定
Windows統合認証によるシングルサインオンを行うためには、下記の設定が必要になります。
- [プリザンターとActive Directoryを連携する](../wiki/プリザンターとActive-Directoryを連携する)

# Windows統合認証によるシングルサインオンを設定
1. [Windows認証のインストール](#section1) 
2. [Windows認証の有効化](#section2) 
3. [Webconfigの修正](#section3) 

<a name="section1"></a>
## Windows認証のインストール
1.「サーバマネージャー」を起動してください。

2.「管理(M)」メニューを開き「役割と機能の追加」をクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196901-5bda83ac-d125-11e7-9b23-fbda053d95c4.png)

3.「開始する前に」画面が表示されるので「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196750-9a976c14-d124-11e7-906e-a1d161595a88.png)

4.「インストールの種類の選択」画面が表示されるので「次へ(N)」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/33196751-9acd51b2-d124-11e7-9eb2-da22621cdcbf.png)

5.「サーバの選択」画面が表示されるので対象サーバを選択し「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196752-9b0044be-d124-11e7-8a4e-202fe421aa52.png)

6.「サーバの役割の選択」画面が表示されるので「Windows 認証」にチェックを入れてください。チェックが入ったことを確認し「次へ(N)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196768-b6740730-d124-11e7-8bfd-ca35ca2cc69c.png)

7.「インストールオプションの確認」画面が表示されるので「インストール(I)」ボタンをクリックしてください。  
![image](https://user-images.githubusercontent.com/17098267/33196779-c952951a-d124-11e7-96ac-08da52f1142c.png)

8.インストールの完了を待ちます。
![image](https://user-images.githubusercontent.com/17098267/33196791-da5a60b8-d124-11e7-825e-ee0ccba6e84d.png)

9.インストールの完了後、「閉じる」ボタンをクリックしてください。本手順は完了です。
![image](https://user-images.githubusercontent.com/17098267/33196793-e267b1a2-d124-11e7-9db6-e45bc37f2b12.png)

<a name="section2"></a>
## Windows認証の有効化
1.「インターネット インフォメーション サービス(IIS)マネージャー」を起動します。
![image](https://user-images.githubusercontent.com/17098267/33196976-c394c07a-d125-11e7-8e91-8a1ed26008b8.png)

2.左ペインにて「サイト」-「Default Web Site」-「pleasanter」をクリックしてください。その後、中央ペインにて「認証」をクリックしてください。
![image](https://user-images.githubusercontent.com/17098267/33196993-e9f83e2c-d125-11e7-98d2-52ca4009ea41.png)

4.「Windows 認証」を"有効"。それ以外を"無効"にします。
![image](https://user-images.githubusercontent.com/17098267/33197005-0e371f9c-d126-11e7-973c-5009f467642c.png)

<a name="section3"></a>
## Webconfigの修正
1.Web.configを開いてください。  

|格納場所|
|:--|
|%SystemRoot%\inetpub\wwwroot\pleasanter|

2.下記のとおりファイルを編集し保存してください。

|パラメータ名|値|
|:--|:--|
|authentication mode|Windows|
|form loginUrl|削除|

![image](https://user-images.githubusercontent.com/17098267/33197365-3d587ec2-d128-11e7-8830-eceebd456dd6.png)