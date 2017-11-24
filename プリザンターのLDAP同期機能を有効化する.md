Active Directoryからプリザンターへユーザ情報を同期することができます。

# 前提となる設定
前提として下記の設定が必要になります。
- [プリザンターとActive Directoryを連携する](../wiki/プリザンターとActive-Directoryを連携する)

# 手動で実行する方法
ブラウザのURL欄に以下のコマンドを入力することで、任意のタイミングでLDAP同期処理を行うことができます。  
http://サーバ名/pleasanter/syncbyldap

# 自動で実行するための設定方法
タスクスケジューラにスクリプト登録することで、LDAP同期処理を定期的に実行することができます。

## スクリプトの設置
C:\inetpub\wwwroot\Pleasanter\Tools\SyncByLdap.ps1をD:\Tools等任意のフォルダにコピーします。

## タスクスケジューラの設定
タスクの作成画面で下記の設定を行ってください。タスクを作成したら、タスクを右クリックして実行してください。

|項目|設定内容|説明|
|:--|:--|:--|
|タスク名|SyncByLdap|任意の名称を入力します。|
|ユーザがログオンしているかどうかにかかわらず実行する|有効|ログオフした状態でも動作します。|
|トリガー|任意の周期|定期的にスクリプトを起動します。|
|実行プログラム|%SystemRoot%\System32\  WindowsPowerShell\v1.0\  powershell.exe|PowerShellを実行します。|
|引数の追加|-ExecutionPolicy RemoteSigned <br>-Command ".\SyncByLdap.ps1"|PowerShellから呼び出すスクリプトです。|
|開始|D:\Tools|SyncByLdap.ps1を配置したディレクトリです。|