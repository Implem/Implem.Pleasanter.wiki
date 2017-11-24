プリザンターとActive Directoryを連携することで、Active Directoryで管理しているユーザ情報を利用してプリザンターにログインできるようになります。ただし、プリザンターにActive Directoryのユーザ情報を認識させるためには、一度、プリザンターへログインする必要があります。本手順を実行することで、Active Directoryから一括で同期することができるようになり、ログイン処理を省くことができます。

# 前提となる設定
前提として下記の設定が必要になります。
- [プリザンターとActive Directoryを連携する](../wiki/プリザンターとActive-Directoryを連携する)

# 実行方法
ブラウザのURL欄に以下のコマンドを入力することで、LDAP同期処理を行うことができます。ServerNameは実行環境に合わせて変更してください。  
http://ServerName/pleasanter/syncbyldap

# 定期的に実行するための設定
人事異動が発生した場合など、Active Directoryから最新のユーザ情報を連携したい場合には、下記の手順を行うことで定期的に同期処理を実行させることもできます。タスクスケジューラにスクリプトを登録することで、LDAP同期処理の定期的に実行ができます。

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