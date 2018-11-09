## 概要
本手順では、 **[国産オープンソースのWebデータベース「プリザンター」](https://github.com/Implem/Implem.Pleasanter)** の動作に必要となるIISおよびASP.NETの有効化を行います。

## Windowsの機能の有効化
1. スタートボタン上で右クリックを行い、「コントロールパネル(P)」をクリックしてください。  
  
1. 「プログラム」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/17098267/14933774/c1b1027e-0ed4-11e6-853e-4627274542ad.png)
  
1. 「Windowsの機能の有効化または無効化」をクリックしてください。  
![image](https://cloud.githubusercontent.com/assets/17098267/14933771/ac41fc9a-0ed4-11e6-872a-e023bf7e1c66.png)
  
1. 「インターネットインフォメーションサービス」「IIS管理コンソール」「静的なコンテンツ」「ASP.NET 4.6」にチェックを付け、下図のようになっている事を確認し「OK」ボタンをクリックしてください。
![image](https://user-images.githubusercontent.com/1255359/48238089-08e91180-e40d-11e8-837a-9aac046c635e.png)
  
1. 「Windows Update からファイルをダウンロードする」をクリックしてください。  
(選択した機能が既にインストールされている場合、この画面は表示されません。次の手順へ進んで下さい。）
![image](https://cloud.githubusercontent.com/assets/17098267/14933788/f5e7a020-0ed4-11e6-99cd-39ebf3272e04.png)
  
1. 「閉じる」ボタンをクリックしてください。
![image](https://cloud.githubusercontent.com/assets/17098267/14933793/17ca5296-0ed5-11e6-9843-f11e18f72242.png)