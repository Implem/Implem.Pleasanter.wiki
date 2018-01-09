APIを使用して既存のレコードを取得する事ができます。APIの操作を行う前に[APIキーの作成](../wiki/API機能：APIキーの作成)を実施してください。

## URL
下記のURLを使用します。{Id}は取得するレコードのIDに置換してください。
http://servername/pleasanter/api_items/{Id}/delete

## リクエスト
HTTP POSTで下記の形式のjsonデータを送信してください。文字コードはUTF-8を使用して下さい。

    {
        "ApiKey": "XXXXXXXXXX..."
    }

## レスポンス
下記の形式のjsonデータが返却されます。Response部分のデータのレイアウトは[こちら](../blob/master/Implem.Pleasanter/Models/Issues/IssueApiModel.cs)を参照してください。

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