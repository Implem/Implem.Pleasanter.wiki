本パラメータファイルの設定値は下記の通りです。

|パラメータ名|値|説明|
|:--|:--|:--|
|Name|例）"Implem.Pleasanter"|Pleasanterのサービスの名称を指定。この名称と同じ名前のデータベースに接続する。|
|TimeZoneDefault|例）"Tokyo Standard Time"|Pleasanterの既定のタイムゾーンを指定。|
|DefaultPassword|例）"pleasanter"|インストール時に作成されるAdministratorの初期パスワードを指定。|
|DefaultLanguage|例)"ja"|Pleasanterの規定の言語を指定。|
|AbsoluteUri|例)"http://pleasanter.example.local"|通知やリマインダーに記載されるURLの先頭部分を指定。nullに指定した場合には現在接続中のURLが使用される。|
|RequireHttps|例)true|httpsによる接続を強制する場合はtrue、それ以外はfalseを指定。|
|ShowProfiles|例)true|プロファイル画面の有効化/無効化をtrue/falseで指定。|
|Demo|例)true|デモ環境の有効化/無効化をtrue/falseで指定。|
|DemoUsagePeriod|例)30|デモ環境の利用期限を計算するための日数を指定。|