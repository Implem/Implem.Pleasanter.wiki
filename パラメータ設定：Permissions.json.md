本パラメータファイルの設定値は下記の通りです。

|パラメータ名|値|説明|
|:--|:--|:--|
|General|例)31|規定の一般利用者のアクセス権を指定。31は書き込み権限。|
|Manager|例)511|規定の管理者のアクセス権を指定。511は管理者権限。|
|Pattern|json配列|アクセス権のパターンを設定。|
|ReadOnly|例)1|読み取り専用のアクセス権。|
|ReadWrite|例)31|書き込みのアクセス権。|
|Leader|例)255|リーダーのアクセス権。|
|Manager|例)511|管理者のアクセス権。|
|PageSize|例)100|アクセス権設定対象一覧に表示するリストの最大件数。|

設定可能なアクセス権の数字は、下記のソースコードのenum Typesに記載されている数値の論理和。
https://github.com/Implem/Implem.Pleasanter/blob/master/Implem.Pleasanter/Libraries/Security/Permissions.cs