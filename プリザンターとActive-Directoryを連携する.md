# 概要
プリザンターとActive Directory等のLDAPサービスと連携するための手順です。本手順を行うことでLDAP上のユーザID、パスワードでログインすることができます。

## 設定ファイルの編集
1.Authentication.jsonを開いてください。  

|環境|格納場所|
|:--|:--|
|Windows|%SystemRoot%\inetpub\wwwroot\pleasanter\App_Data\Parameters|
|Microsoft Azure|.\Implem.Pleasanter\App_Data\Parameters|

2.下記の通りjsonファイルを編集し保存してください。

|パラメータ名|値|説明|
|:--|:--|:--|
|Provider|"LDAP" または "LDAP+Local" |LDAPによる外部認証を使用。"LDAP+Local"を指定した場合、LDAP認証でログインに失敗した場合、プリザンターのローカルユーザーでのログインを試行します。 **（必須）**|
|PasswordExpirationPeriod|0|LDAP認証の場合、本パラメータは無効のため0を指定。|
|RejectUnregisteredUser|例）true|Pleasanterに未同期のユーザについて、認証を除外するためのフラグ。trueを指定した場合、プリザンター側に同期されていないユーザではログインできないよう制御します。|
|LdapParameters|JSON配列|以降のパラメータを配列として格納。複数のドメインを指定する事が可能。
|LdapSearchRoot|例）<br>"LDAP://dc.example.local/<br>dc=example,dc=local"|LDAPの検索開始位置を指定。**LDAPは大文字**で記載。**（必須）**|
|LdapSearchProperty|例）"sAMAccountName"|ログイン名に使用する属性の名称。**（必須）**|
|NetBiosDomainName|例）"EXAMPLE"|ドメインのNetBios名。Windows認証によるシングルサインオンを行う場合には必須。|
|LdapTenantId|1|変更不可。|
|LdapDeptCode|例）"departmentNumber"|組織コードに使用する属性の名称。|
|LdapDeptCodePattern|例）null|組織コードの文字の一部を取得する正規表現。※1|
|LdapDeptName|例）"department"|組織名に使用する属性の名称。|
|LdapDeptNamePattern|例）null|組織名の文字の一部を取得する正規表現。※1|
|LdapUserCode|例）"employeeNumber"|ユーザコードに使用する属性の名称。|
|LdapUserCodePattern|例）null|ユーザコードの文字の一部を取得する正規表現。※1|
|LdapFirstName|例）"givenName"|ファーストネームに使用する属性の名称。|
|LdapFirstNamePattern|例）null|ファーストネームの文字の一部を取得する正規表現。※1|
|LdapLastName|例）"sn"|ラストネームに使用する属性の名称。|
|LdapLastNamePattern|例）null|ラストネームの文字の一部を取得する正規表現。※1|
|LdapMailAddress|例）"mail"|ユーザのメールアドレスに使用する属性の名称。|
|LdapMailAddressPattern|例）null|ユーザのメールアドレスの文字の一部を取得する正規表現。※1|
|LdapExtendedAttributes|JSON配列|以下の３パラメータを１レコードとした配列として格納。複数の項目を指定することが可能。|
|Name|例）"DisplayName"|追加取得する属性の名称。|
|Pattern|例）null|追加取得する文字の一部を取得する正規表現。※1|
|ColumnName|例）"ClassA"|追加取得する値を格納するPleasanterの項目名。|
|LdapSyncPatterns|例）<br>"(&(ObjectCategory=User)<br>(ObjectClass=Person))"|ユーザを検索するための検索パターン。※2|
|LdapExcludeAccountDisabled|例）true|無効化されたユーザを取り込まないためのフラグ。|
|AutoDisable|例）true|LDAPで認証対象外となったアカウントについて、Pleasanterのユーザ情報に無効化を反映するためのフラグ。|
|AutoEnable|例）true|LDAPで認証対象となったアカウントについて、Pleasanterのユーザ情報に有効化を反映するためのフラグ。|
|LdapSyncUser|例）"DomainUserName"|LDAPに接続する際に使用するユーザ名。ドメイン名は不要です。|
|LdapSyncPassword|例）"********"|LDAPに接続する際に使用するユーザのパスワード。|

※1 正規表現に一致する最初の文字列が使用されます。nullの場合は文字列全体が使用されます。  
※2 検索パターンは下記のリファレンスに従って記述してください。  
https://technet.microsoft.com/ja-jp/library/security/system.directoryservices.directorysearcher.filter(v=vs.85)?cs-save-lang=1&cs-lang=vb

3.Windows環境の場合はIISを再起動してください。Microsoft Azure環境の場合は編集したソースコードをデプロイしてください。

## トラブルシューティング
### ログイン時に「構文エラー」や「アプリケーションエラー」が発生する場合
jsonファイルの形式に誤りがある可能性がございます。文字列がダブルクォートで囲まれていない場合、パラメータ間がカンマで区切られていない場合、円記号がエスケープされていない場合、jsonファイルの読み込みに失敗し、ログインが行えない状況となります。jsonチェッカー等で形式の不備が無い事を確認してください。