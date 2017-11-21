# 概要
プリザンターとActive Directory等のLDAPサービスと連携するための手順です。本手順を行うことでLDAP上のユーザID、パスワードでログインできるようになります。

## 設定ファイルの編集
1.Authentication.jsonを開いてください。  

|環境|格納場所|
|:--|:--|
|Windows|%SystemRoot%\inetpub\wwwroot\pleasanter\App_Data\Parameters|
|Microsoft Azure|.\Implem.Pleasanter\App_Data\Parameters|

2.下記の通りjsonファイルを編集し保存してください。

|パラメータ名|値|説明|
|:--|:--|:--|
|Provider|LDAP|LDAPによる外部認証を使用。（必須）|
|PasswordExpirationPeriod|0|LDAP認証の場合、本パラメータは無効のため0を指定。|
|LdapSearchRoot|例）<br>"LDAP://dc.example.local/<br>dc=example,dc=local"|LDAPの検索開始位置を指定。**LDAPは大文字**で記載。（必須）|
|LdapSearchProperty|例）"sAMAccountName"|ログイン名に使用する属性の名称。（必須）|
|LdapTenantId|1|変更不可。|
|LdapDeptCode|例）"departmentNumber"|組織コードに使用する属性の名称。|
|LdapDeptCodePattern|例）null|組織コードの文字の一部を取得する正規表現。|
|LdapDeptName|例）"department"|組織名に使用する属性の名称。|
|LdapDeptNamePattern|例）null|組織名の文字の一部を取得する正規表現。|
|LdapUserCode|例）"employeeNumber"|ユーザコードに使用する属性の名称。|
|LdapUserCodePattern|例）null|ユーザコードの文字の一部を取得する正規表現。|
|LdapFirstName|例）"givenName"|ファーストネームに使用する属性の名称。|
|LdapFirstNamePattern|例）null|ファーストネームの文字の一部を取得する正規表現。|
|LdapLastName|例）"sn"|ラストネームに使用する属性の名称。|
|LdapLastNamePattern|例）null|ラストネームの文字の一部を取得する正規表現。|
|LdapMailAddress|例）"mail"|ユーザのメールアドレスに使用する属性の名称。|
|LdapMailAddressPattern|例）null|ユーザのメールアドレスの文字の一部を取得する正規表現。|
|LdapSyncPatterns|例）<br>"(&(ObjectCategory=User)<br>(ObjectClass=Person))"|ユーザを検索するための検索パターン。|
|LdapExcludeAccountDisabled|例）true|無効化されたユーザを取り込まないためのフラグ。|
|LdapSyncUser|例）"DomainUserName"|LDAPに接続する際のユーザ。|
|LdapSyncPassword|例）"********"|LDAPに接続する際のパスワード。|

3.Windows環境の場合はIISを再起動してください。Microsoft Azure環境の場合は編集したソースコードをデプロイしてください。