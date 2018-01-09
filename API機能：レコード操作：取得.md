APIを使用して既存のレコードを取得する事ができます。

## URL
下記のURLを使用します。{Id}は取得するレコードのIDに置換してください。
http://servername/pleasanter/api_items/{Id}/delete

## リクエスト
HTTP postで下記の形式のjsonデータを送信してください。文字コードはUTF-8を使用して下さい。

    {
        "ApiKey": "XXXXXXXXXX..."
    }

## レスポンス
下記の形式のjsonデータが返却されます。

    {
        "StatusCode": 200,
        "Response": [
            {
                IssueId: 12345,
                Title: ""
            },
        ]
    }