APIを使用して既存のレコードを更新する事ができます。APIの操作を行う前に[APIキーの作成](../wiki/API機能：APIキーの作成)を実施してください。

## URL
下記のURLを使用します。{Id}は更新するレコードのIDに置換してください。  
http://servername/pleasanter/api_items/{Id}/update

## リクエスト
HTTP POSTで下記の形式のjsonデータを送信してください。文字コードはUTF-8を使用して下さい。登録するデータのレイアウトは[こちら](../blob/master/Implem.Pleasanter/Models/Issues/IssueApiModel.cs)を参照してください。

    {
        "ApiKey": "XXXXXXXXXX...",
        "Title": "新機能XXを開発する",
        "CompletionTime": "2018/6/30"
    }

## レスポンス
下記の形式のjsonデータが返却されます。

    {
        "Id": 12345,
        "StatusCode": 200,
        "Message": "\"新機能XXを開発する\" を更新しました。"
    }