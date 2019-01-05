本パラメータファイルの設定値は下記の通りです。

|パラメータ名|値|説明|
|:--|:--|:--|
|Provider|例)"Local"|通常は"Local"を指定。Azure SQL Databaseを利用する場合には"Azure"を指定。|
|TimeZoneInfo|例)"Tokyo Standard Time"|データベースのタイムゾーンを指定。Azure SQL Databaseを利用する場合には"UTC"を指定。|
|SaConnectionString|sa権限の接続文字列|データベースインスタンスにsa権限で接続するための接続文字列を指定。|
|OwnerConnectionString|dbowner権限の接続文字列|Pleasanterのデータベースにdbowner権限で接続するための接続文字列を指定。|
|UserConnectionString|dbreader,dbwriter権限の接続文字列|Pleasanterのデータベースにdbreader,dbwriter権限で接続するための接続文字列を指定。|
|SqlCommandTimeOut|例)600|SQLコマンドのタイムアウト時間を秒単位で指定。|
|MinimumTime|例)3|データベースが識別可能な最小時間単位をミリ秒で指定。本パラメータは変更不可。|
|DeadlockRetryCount|例)4|デッドロック発生時の最大再試行回数。|
|DeadlockRetryInterval|例)1000|デッドロック発生時に再試行を行うまでの間隔。|