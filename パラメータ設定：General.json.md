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
|GridPageSize|例)7|ページ当たりの表示件数の規定値を指定。|
|GridPageSizeMin|例)0|ページ当たりの表示件数の最小値を指定。|
|GridPageSizeMax|例)30|ページ当たりの表示件数の最大値を指定。|
|SolutionBackupPath|例)"C:\\Projects\\Backups"|CodeDefinerによるソースコードのバックアップ先を指定。|
|SolutionBackupExcludeDirectories|例)"\\Backups"|CodeDefinerによるソースコードのバックアップで除外するディレクトリを指定。|
|SizeToUseTextArea|例)1024|本パラメータ以上の文字列長を持つ項目はTextAreaとして表示。|
|CompletionCode|例)900|状況項目の値が本パラメータ以上の場合には完了レコードとする。|
|WorkValueHeight|例)40|一覧画面上の作業量を示すSVGグラフ画像の高さを指定。|
|WorkValueTextTop|例)13|一覧画面上の作業量を示すSVGグラフ上に表示するテキストの相対X座標を指定。|
|ProgressRateWidth|例)50|一覧画面上の進捗率を示すSVGグラフ画像の幅を指定。|
|ProgressRateHeight|例)40|一覧画面上の進捗率を示すSVGグラフ画像の各要素の高さを指定。|
|ProgressRateTextTop|例)13|一覧画面上の進捗率を示すSVGグラフ上に表示するテキストの相対X座標を指定。|
|CalendarBegin|例)-120|カレンダーで選択可能な月の最小値を現在からの相対的な月数で指定。|
|CalendarEnd|例)120|カレンダーで選択可能な月の最大値を現在からの相対的な月数で指定。|
|CalendarLimit|例)300|カレンダーに表示可能なレコード数の最大値を指定。|
|CrosstabBegin|例)-120|クロス集計で選択可能な月の最小値を現在からの相対的な月数で指定。|
|CrosstabEnd|例)120|クロス集計で選択可能な月の最大値を現在からの相対的な月数で指定。|
|CrosstabXLimit|例)50|クロス集計で表示可能な列数の最大値を指定。|
|CrosstabYLimit|例)1000|クロス集計で表示可能な行数の最大値を指定。|
|GanttLimit|例)1000|ガントチャートに表示可能なレコード数の最大値を指定。|
|GanttPeriodMin|例)7|ガントチャートで表示する期間の最小値を日数で指定。|
|GanttPeriodMax|例)7|ガントチャートで表示する期間の最大値を日数で指定。|


