> **※ 2018年11月よりAPIの仕様が一部変更となりました。**
> - URLの形式が '/pleasanter/api_items/xxxx' から '/pleasanter/api/items/xxxx' に変更されました。
> - Content-Type の指定が'application/x-www-form-urlencoded' から 'application/json'に変更されました。  
> 
> 上記以外の仕様（JSONの形式等）に変更はありません。また、[以前のAPI仕様](../wiki/API機能：レコード操作：取得（旧バージョン）)も継続してご使用頂くことができます。

---

APIを使用して既存のレコードを取得する事ができます。APIの操作を行う前に[APIキーの作成](../wiki/API機能：APIキーの作成)を実施してください。

## URL
下記のURLを使用します。{Id}は取得するレコードのIDに置換してください。
http://servername/pleasanter/api/items/{Id}/get

## リクエスト
HTTP POSTで下記の形式のjsonデータを送信してください。Content-Typeに'application/json'、文字コードはUTF-8を使用して下さい。

```json
{
    "ApiKey": "XXXXXXXXXX..."
}
```

## レスポンス
下記の形式のjsonデータが返却されます。Response部分のデータのレイアウトは[こちら](../blob/master/Implem.Pleasanter/Models/Issues/IssueApiModel.cs)を参照してください。

```json
{
    "StatusCode": 200,
    "Response":
    {
        "Data": [
            {
                "IssueId": 12345,
                "Title": "新機能XXを開発する"
            }
        ]
    }
}
```