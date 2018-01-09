APIを使用して既存のレコードを削除する事ができます。APIの操作を行う前に[APIキーの作成](../wiki/API機能：APIキーの作成)を実施してください。

## URL
下記のURLを使用します。{Id}は削除するレコードのIDに置換してください。  
http://servername/pleasanter/api_items/{Id}/delete

## リクエスト
HTTP postで下記の形式のjsonデータを送信してください。文字コードはUTF-8を使用して下さい。

    {
        "ApiKey": "XXXXXXXXXX..."
    }

## レスポンス
下記の形式のjsonデータが返却されます。

    {
        "Id": 12345,
        "StatusCode": 200,
        "Message": "\"新機能XXを開発する\" を削除しました。"
    }