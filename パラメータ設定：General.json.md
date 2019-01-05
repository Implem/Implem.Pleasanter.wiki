本パラメータファイルの設定値は下記の通りです。

|パラメータ名|値|説明|
|:--|:--|:--|
|HtmlTitle|例）"プリザンター"|HTMLヘッダに出力されるtitleの規定値を指定。|
|HtmlHeadKeywords|例）"プリザンター,Webデータベース,OSS,フリー,ノンプログラミング,脱エクセル"|HTMLヘッダに出力されるkeywordsを指定。|
|HtmlHeadDescription|例）"「顧客管理」も「営業支援」も「プロジェクト管理」もこれひとつで。ノンプログラミングで業務アプリを作成できるカンタン・便利なWebデータベース。"|HTMLに出力されるdescriptionを指定。|
|HtmlHeadAuther|例）"Implem"|HTMLに出力されるauthorを指定。|
|HtmlHeadViewport|例）""|HTMLに出力されるviewportを指定。|
|HtmlLogoText|例）"Pleasanter"|ロゴに隣接して表示する文字列を指定。|
|HtmlCopyright|"Copyright &copy; Implem Inc. 2014 - {0}"|コピーライト表記を指定。**本パラメータは変更禁止。**|
|HtmlCopyrightUrl|"https://implem.co.jp"|コピーライトをクリックした際の移動先のURLを指定。**本パラメータは変更禁止。**|
|HtmlUsageGuideUrl|例）"https://github.com/"|利用ガイドメニューをクリックした際の移動先のURLを指定。|
|HtmlBlogUrl|例）"https://blog.implem.co.jp/"|ブログメニューをクリックした際の移動先のURLを指定。|
|HtmlSupportUrl|例）"https://implem.co.jp/service/"|サポートメニューをクリックした際の移動先のURLを指定。|
|HtmlContactUrl|例）"https://implem.co.jp/contact/"|お問合せメニューをクリックした際の移動先のURLを指定。|
|DisplayLogoText|例)false|ロゴに隣接して表示する文字列の表示有無をtrue/falseで指定。|
|SiteMenuHotSpan|例)30|サイト内のレコードの最終更新日時が本パラメータで指定した日数よりも古い場合、薄い文字色で表示。|
|LimitWarning1|例)86400|現在時刻 - 期限の秒数が本パラメータの数値よりも小さい場合にlimit-warning1のスタイルで一覧画面上の期限を表示。|
|limit-warning2|例)0|現在時刻 - 期限の秒数が本パラメータの数値よりも小さい場合にlimit-warning2のスタイルで一覧画面上の期限を表示。|
|limit-warning3|例)-259200|現在時刻 - 期限の秒数が本パラメータの数値よりも小さい場合にlimit-warning2のスタイルで一覧画面上の期限を表示。|
|DeleteTempOldThan|例)1440|CodeDefiner実行時に本パラメータで指定した分数よりも古いApp_Data\Temp配下のファイルを削除。|
|DeleteHistoriesOldThan|例)1440|CodeDefiner実行時に本パラメータで指定した分数よりも古いApp_Data\Histories配下のファイルを削除。|
|NearCompletionTimeBeforeDays|例)7|本パラメータで指定した日数よりも直近の期限を持つレコードを「期限が近い」チェックボックスでフィルタされる期限の日数の規定値を指定。|
|NearCompletionTimeBeforeDays|例)7|「期限が近い」の日数（前）の規定値を指定。|
|NearCompletionTimeBeforeDaysMin|例)0|「期限が近い」の日数（前）の最小値を指定。|
|NearCompletionTimeBeforeDaysMax|例)30|「期限が近い」の日数（前）の最大値を指定。|
|NearCompletionTimeAfterDays|例)7|「期限が近い」の日数（後）の規定値を指定。|
|NearCompletionTimeAfterDaysMin|例)0|「期限が近い」の日数（後）の最小値を指定。|
|NearCompletionTimeAfterDaysMax|例)30|「期限が近い」の日数（後）の最大値を指定。|
|ImportMax|例)10000|CSVインポートのレコード数の上限を指定。0の場合には制限無し。|
|SolutionBackupPath|"C:\\Projects\\Backups"|CodeDefinerによるソースコードのバックアップ先を指定。|
|SolutionBackupExcludeDirectories|"\\Backups,\\Histories,\\BinaryStorage,\\App_Data\\Logs,\\Temp,\\packages,\\bin,\\obj,\\PublishProfiles,\\BuildProcessTemplates,\\Parameters\\CustomDefinitions,\\Parameters\\ExtendedColumns"|CodeDefinerによるソースコードのバックアップで除外するディレクトリを指定。|
