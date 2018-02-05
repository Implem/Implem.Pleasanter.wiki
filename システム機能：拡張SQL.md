プリザンターの標準機能では実現できないデータの更新を可能にするために、レコードの作成時、更新時、削除時等のSQLを拡張します。本機能を利用するにはSQLの知識が必要です。誤って使用するとプリザンターが利用できなくなったり、データが壊れたりする可能性がありますので、十分なテストを行った上でご利用ください。

## 拡張SQLの設定方法
.\Pleasanter\App_Data\Parameters\ExtendedSqls\ 配下に以下の内容を含むjsonファイルを作成し、IISを再起動してください。ファイルの拡張子は必ずjsonにしてください。ExtendedSqls配下はフォルダで階層化する事が可能です。この場合、配下の全てのjsonファイルが設定ファイルとして読み込まれます。

|パラメータ名|値の例|説明|
|:--|:--|:--|
|Description|例）"このSQLは・・・を実行します"|SQLの説明。動作には影響しません。|
|Disabled|例）false|trueの場合は無効化され動作しません。|
|SiteIdList|例）[2]|このSQLを実行するサイトのサイトIDを指定します。複数のサイトを指定する場合はサイトIDをカンマ区切りで指定します。|
|IdList|例）[10,20,30]|このSQLを実行するレコードのIDをカンマ区切りで指定します。指定しない場合にはnullを設定します。|
|OnCreating|例）false|trueの場合レコード作成前に実行します。|
|OnCreated|例）false|trueの場合レコード作成後に実行します。|
|OnUpdating|例）false|trueの場合レコード更新前に実行します。|
|OnUpdated|例）true|trueの場合レコード更新後に実行します。|
|OnDeleting|例）false|trueの場合レコード削除前に実行します。|
|OnDeleted|例）false|trueの場合レコード削除後に実行します。|
|OnBulkDeleting|例）false|trueの場合レコード一括削除前に実行します。|
|OnBulkDeleted|例）false|trueの場合レコード一括削除後に実行します。|
|OnImporting|例）false|trueの場合レコードインポート前に実行します。|
|OnImported|例）false|trueの場合レコードインポート後に実行します。|
|CommandText|例）"update [Issues] set ....."|実行するSQLを記述します。|

## CommandTextに使用可能なプレースホルダー
CommandText内の下記の記述はプレースホルダーとして置換されます。

|プレースホルダー|値の例|説明|
|:--|:--|:--|
|{{SiteId}}|例）2|サイトIDに置換されます。|
|{{Id}}|例）10|レコードのIDに置換されます。|
|{{Timestamp}}|例）20171106 09:00:00.000|フォームから投入されたレコード更新前のタイムスタンプに置換されます。OnUpdatingの場合のみ使用できます。レコードの更新競合のチェックに利用できます。|

## CommandTextを外部ファイルから読み込む
jsonファイルと同じディレクトリに、jsonファイルに拡張子.sqlを追加したテキストファイルを作成すると、CommandTextを外部ファイルから読み込む事が可能です。sample.jsonの外部ファイルのファイル名はsample.json.sqlです。

## サンプル
設定ファイルのサンプルは[こちら](https://github.com/Implem/Implem.Pleasanter/blob/master/Implem.Pleasanter/App_Data/Parameters/ExtendedSqls/Sample.json.txt)。拡張子はjsonに変更して使用してください。

## 補足事項
セキュリティ上の理由により拡張SQLはプリザンターの画面から設定できません。