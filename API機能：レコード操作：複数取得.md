> **※ 2018年11月よりAPIの仕様が一部変更となりました。**
> - URLの形式が '/pleasanter/api_items/xxxx' から '/pleasanter/api/items/xxxx' に変更されました。
> - Content-Type の指定が'application/x-www-form-urlencoded' から 'application/json'に変更されました。  
> 
> 上記以外の仕様（JSONの形式等）に変更はありません。また、[以前のAPI仕様](../wiki/API機能：レコード操作：複数取得（旧バージョン）)も継続してご使用頂くことができます。

---

APIを使用して既存の複数のレコードを取得する事ができます。APIの操作を行う前に[APIキーの作成](../wiki/API機能：APIキーの作成)を実施してください。

## URL
下記のURLを使用します。{SiteId}はレコードを取得するテーブルのサイトIDに置換してください。  
http://servername/pleasanter/api/items/{SiteId}/get

## リクエスト
HTTP POSTで下記の形式のjsonデータを送信してください。Content-Typeに'application/json'、文字コードはUTF-8を使用して下さい。  
ページサイズを超えるレコードがある場合には、Offsetをインクリメントして複数回に分けて取得してください。レコードの取得条件はViewに指定してください。Viewは省略可能です。View部分のデータのレイアウトは[こちら](../blob/master/Implem.Pleasanter/Libraries/Settings/View.cs)を参照してください。

```json
{
    "ApiKey": "XXXXXXXXXX...",
    "Offset": 0,
    "View": {
        "NearCompletionTime": true,
        "ColumnFilterHash": {
            "ClassA": "[\"設計\",\"構築\"]",
            "NumA": "[\"3000,3999\"]",
            "DateA": "[\"2018/02/01 0:00:00,2018/2/28 23:59:59.997\"]",
            "CheckA": "true"
        }
    }
}
```

## レスポンス
下記の形式のjsonデータが返却されます。Response部分のデータのレイアウトは[こちら](../blob/master/Implem.Pleasanter/Models/Issues/IssueApiModel.cs)を参照してください。

```json
{
    "StatusCode": 200,
    "Response":
    {
        "Offset": 0,
        "PageSize": 200,
        "TotalCount": 3,
        "Data": [
            {
                "IssueId": 12345,
                "Title": "新機能XXを開発する"
            },
            {
                "IssueId": 12346,
                "Title": "新機能YYを開発する"
            },
            {
                "IssueId": 12347,
                "Title": "新機能ZZを開発する"
            }
        ]
    }
}
```