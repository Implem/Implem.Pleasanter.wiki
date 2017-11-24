リマインダーを使用すると指定した時間にタスクの状況などを通知することが可能です。リマインダーを動作させるためには、常駐プログラムによりプリザンターのURLにリクエストを送信し続けます。

## スクリプトの設置
C:\inetpub\wwwroot\Pleasanter\Tools\SyncByLdap.ps1をD:\Tools等任意のフォルダにコピーします。

## タスクスケジューラの設定
スクリプトをタスクスケジューラに登録します。タスクの作成画面で下記の設定を行ってください。タスクを作成したら、タスクを右クリックして実行してください。

|項目|設定内容|説明|
|:--|:--|:--|
|タスク名|SyncByLdap|任意の名称を入力します。|
|ユーザがログオンしているかどうかにかかわらず実行する|有効|ログオフした状態でも動作します。|
|トリガー|システム起動時|サーバの起動時に開始します。|
|実行プログラム|%SystemRoot%\System32\  WindowsPowerShell\v1.0\  powershell.exe|PowerShellを実行します。|
|引数の追加|-ExecutionPolicy RemoteSigned <br>-Command ".\Reminder.ps1"|PowerShellから呼び出すスクリプトです。|
|開始|D:\Tools|Reminder.ps1を配置したディレクトリです。|
