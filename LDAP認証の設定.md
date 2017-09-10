# 概要
**[国産オープンソースのWebデータベース「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** とActive Directory等のLDAPサービスと連携するための手順です。

## 設定ファイルの編集
1.Authentication.jsonを開いてください。  

|環境|格納場所|
|:--|:--|
|Windows|%SystemRoot%\inetpub\wwwroot\pleasanter\App_Data\Parameters|
|Microsoft Azure|.\Implem.Pleasanter\App_Data\Parameters|

2.下記の通りjsonファイルを編集し保存してください。

|パラメータ名|値|説明|
|:--|:--|:--|
|Provider|LDAP|LDAPによる外部認証を使用。|
|PasswordExpirationPeriod|0|LDAP認証の場合、本パラメータは無効のため0を指定。|
|LdapSearchRoot|例）LDAP://dc.example.local/dc=example,dc=local|LDAPの検索開始位置を指定。**LDAPは大文字**で記載。|
|LdapSearchProperty|例）sAMAccountName|ログイン名に使用する属性の名称。|
|LdapTenantId|1|変更不可。|
|LdapDeptCode||組織コードに使用する属性の名称。|
|LdapDeptName|例）department|組織名に使用する属性の名称。|
|LdapUserCode|例）employeeNumber|ユーザコードに使用する属性の名称。|
|LdapFirstName|例）givenName|ファーストネームに使用する属性の名称。|
|LdapLastName|例）sn|ラストネームに使用する属性の名称。|
|LdapMailAddress|例）mail|ユーザのメールアドレスに使用する属性の名称。|

3.Windows環境の場合はIISを再起動してください。Microsoft Azure環境の場合は編集したソースコードをデプロイしてください。