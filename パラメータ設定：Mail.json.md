本パラメータファイルの設定値は下記の通りです。

|パラメータ名|値|説明|
|:--|:--|:--|
|SmtpHost|例）"smtp.example.com"|SMTPサーバのアドレスを指定。|
|SmtpPort|例）25|SMTPサーバのポートを指定。|
|SmtpUserName|例）"UserName"|SMTP-AUTHのユーザ名を指定。ユーザ認証を行わない場合にはnullを指定。|
|SmtpPassword|例）"Password"|SMTP-AUTHのパスワードを指定。ユーザ認証を行わない場合にはnullを指定。|
|FixedFrom|例）"fixed@example.com"|メールアドレスを指定した場合、メール送信時のfromアドレスとなります。nullを設定した場合には、ログインユーザのメールアドレスがfromとなります。|
|AllowedFrom|例）[ "support@example.com" ]|FixedFromがnull以外の場合に、AllowedFromに列挙されたメールアドレスに該当する場合には、FixedFromが使用されずログインユーザのメールアドレスがfromとなります。|
|SupportFrom|例）"support@example.com"|サポート用メールアドレスを指定。|
|InternalDomains|例）".example1.com,.example2.com"|メールの送信先ドメインを制限する場合には、ホワイトリストをカンマ区切りで指定。|