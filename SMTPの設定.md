1.Mail.jsonを開いて下さい。  

|環境|格納場所|
|:--|:--|
|Windows|%SystemRoot%\inetpub\wwwroot\pleasanter\App_Data\Parameters|
|Microsoft Azure|.\Implem.Pleasanter\App_Data\Parameters|

2.SMTPサーバを使用する場合には下記の通りjsonファイルを編集し保存して下さい。

|パラメータ名|値|説明|
|:--|:--|:--|
|SmtpProvider|SMTP|メール送信にSMTPサーバを指定。|
|SmtpHost|例）smtp.example.com|SMTPサーバのアドレスを指定。|
|SmtpPort|例）25|SMTPサーバのポートを指定。|
|SendGridSmtpUser|null|SMTPサーバを使用する場合には使用不可。|
|SendGridSmtpPassword|null|SMTPサーバを使用する場合には使用不可。|
|LdapDeptCode|例）departmentNumber|組織コードに使用する属性の名称。|
|SupportFrom|例）\"Pleasanter.org\" <support@pleasanter.org>|サポート用メールアドレスを指定。|
|InternalDomains|例）.example.com|メールの送信先ドメインを制限する場合には、ホワイトリストをカンマ区切りで指定。|

3.Windows環境の場合はIISを再起動して下さい。Microsoft Azure環境の場合は編集したソースコードをデプロイして下さい。