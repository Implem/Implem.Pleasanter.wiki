> **※ 2018年11月よりAPIの仕様が一部変更となりました。**
> - URLの形式が '/pleasanter/api_items/xxxx' から '/pleasanter/api/items/xxxx' に変更されました。
> - Content-Type の指定が'application/x-www-form-urlencoded' から 'application/json'に変更されました。  
> 
> 上記以外の仕様（JSONの形式等）に変更はありません。また、[以前のAPI仕様](../wiki/API機能：レコード操作：作成（旧バージョン）)も継続してご使用頂くことができます。

---
APIを使用して新規にレコードを作成する事ができます。APIの操作を行う前に[APIキーの作成](../wiki/API機能：APIキーの作成)を実施してください。

## URL
下記のURLを使用します。{SiteId}はレコードを作成するテーブルのサイトIDに置換してください。  
http://servername/pleasanter/api/items/{SiteId}/create

## リクエスト
HTTP POSTで下記の形式のjsonデータを送信してください。Content-Type は'application/json'、文字コードはUTF-8を使用して下さい。  
登録するデータのレイアウトは[こちら](../blob/master/Implem.Pleasanter/Models/Issues/IssueApiModel.cs)を参照してください。

```json
{
    "ApiKey": "XXXXXXXXXX...",
    "Title": "新機能XXを開発する",
    "CompletionTime": "2018/3/31"
}
```


## レスポンス
下記の形式のjsonデータが返却されます。

```json
{
    "Id": 12345,
    "StatusCode": 200,
    "Message": "\"新機能XXを開発する\" を作成しました。"
}
```