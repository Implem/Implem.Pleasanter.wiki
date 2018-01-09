APIを使用してレコードを作成する事ができます。

## URL
下記のURLを使用します。{SiteId}はレコードを作成するサイトのIDに置換してください。
http://servername/pleasanter/api_items/{SiteId}/create

## リクエスト
下記の形式のjsonデータをUTF-8で送付してください。登録するデータのレイアウトは[こちら](../blob/master/Implem.Pleasanter/Models/Issues/IssueApiModel.cs)を参照してください。

    {
        "ApiKey": "XXXXXXXXXX...",
        "Title": "新機能XXを開発する",
        "CompletionTime": "2018/3/31"
    }