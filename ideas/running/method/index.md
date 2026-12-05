# 📖 ランニング記録手法

走った記録（GPS の経路・心拍）をどう取り、どうこのページまで持ってきているか。iPhone 標準の機能や他のアプリで代わりになるかを調べた結果もまとめる。

> 2026-12-05 時点の調査。アプリの機能・値段は変わることがある。出典は末尾。

## 今の記録の流れ

| 段階 | やること | 道具 |
|---|---|---|
| 1. 走る | iPhone の Runkeeper で記録する。心拍は Apple Watch から Runkeeper に渡す | Runkeeper（iPhone）・Apple Watch |
| 2. 書き出す | Runkeeper の Web 版「アカウント設定 → Export Data」で期間を選ぶ。1走行ごとの GPX と一覧の CSV（cardioActivities.csv）が zip で出る | runkeeper.com（パソコンのブラウザ） |
| 3. 取り込む | zip の中身を scrap/ に置いて `git scrap` | 自作スクリプト（import_running.py ほか） |
| 4. 分析・公開 | 1km ごとのペース・心拍・天気、レース計画、レース一覧を作り、このタブに出す | 自作スクリプト（analyze_runs.py ほか） |

- **Apple Watch 単体で記録した走行は GPX を書き出せない**（Runkeeper の公式ヘルプ）。iPhone で記録して Apple Watch から心拍を受け取る今の形を続ける
- CSV にはメモ欄がある。走行一覧のメモはここから来ている

## Runkeeper の GPX の中身

手元のレースの GPX ファイルを開いて確かめたこと。

| 項目 | 中身 |
|---|---|
| 形式 | GPX 1.1。1回の走行が1本の線（一時停止しても分かれない） |
| 点の間隔 | **4〜8秒ごと**（4時間のレースで約3,700点）。毎秒ではない |
| 標高 | 値が滑らかな小数で、GPS の測定値らしい揺れがない。**地図の標高で補正した値**と見られる |
| 心拍 | 点ごとに入っている（Garmin の拡張形式 `gpxtpx:hr`）。心拍計をつないだときだけ |
| 時刻 | 世界標準時（UTC）。走行の名前は "Running 12/14/25 9:04 am" の形 |

## Runkeeper と iPhone の関係

**位置の測定は iPhone の機能そのもの。** Runkeeper も iPhone のワークアウトアプリも、iOS の位置情報の仕組みを通して同じ GPS を使っている。位置の精度に Runkeeper 独自の秘密はない。心拍も Apple Watch や胸のベルトから受け取っているだけ。

**違いは測ったあとの加工**（手元の GPX からの推測。公式の資料では確認していない）:

| 加工 | 何をしているか | どこで |
|---|---|---|
| 点を間引く | iOS は約1秒ごとに位置を渡すが、GPX は4〜8秒ごと | アプリ側か保存時 |
| 標高を置き換える | GPS の高さは誤差が大きいので、地図の標高に置き換えて上りの合計を安定させる | **サーバ側の可能性が高い**。一番の「秘密」 |
| GPX にまとめる | 心拍を各点に入れた GPX を作る | 書き出し時にサーバが作る |

地図の標高もそのままでは揺れる（大阪マラソンのコースで、地図の標高だと上りを2倍に数えたことがある）。Runkeeper は揺れを均すところまで含めて加工していると思われる。

## iPhone 標準の機能で取る場合

ワークアウトアプリで記録すると、経路・標高・心拍がヘルスケアに保存される。ヘルスケアアプリの「すべてのヘルスケアデータを書き出す」で `export.zip` が出て、その中の `workout-routes/` に1走行ごとの GPX がある（約1秒ごとの点）。

| | Runkeeper | iPhone 標準 |
|---|---|---|
| 書き出し | 期間を選んで GPX と CSV | **全期間の丸ごと**（数百MB〜数GB・数分かかる）。1走行だけは出せない |
| 心拍 | GPX の各点に入っている | **GPX には入らない**。別ファイル（export.xml）から時刻で合わせる |
| 標高 | 補正済みで滑らか | 気圧計と GPS の測定値。揺れるので上りが大きめに出る |
| メモ | CSV のメモ欄 | **無い** |
| 一覧（距離・時間） | cardioActivities.csv | export.xml から作る |
| ショートカットで自動化 | — | ワークアウトの経路は取り出せない |

標準の機能でも取れるが、毎回の書き出しが重く、心拍を合わせる処理と標高を均す処理を自分で作る必要がある。

## GPX を取れる他のアプリ（2026年12月時点）

| アプリ | 最新の状況 | 置き換えるメリット | デメリット |
|---|---|---|---|
| **Strava** | 自分の走行の GPX 書き出しは無料のまま（解説記事による）。2026年6月にルート保存などの新機能が有料会員向けに。2026年7月、外部ツールが使う API が有料会員だけに制限されたとの報告 | 利用者が最も多い。無料で記録・書き出し。区間・心拍の分析が充実 | 自動で取り込むには有料会員が要るようになった。CSV の形が違い、取り込みスクリプトの改修が要る |
| **HealthFit**（iPhone・買い切り $5〜7 前後） | iOS 26 以降。ヘルスケアの記録を FIT・GPX・CSV で書き出す | **iPhone 標準のワークアウトの記録を1走行ずつ GPX にできる**。Apple Watch 単体の記録も扱える | メモ欄が無い。標高は補正されない。心拍の入り方は実物で確認が要る |
| **WorkOutDoors**（Apple Watch・有料） | FIT・TCX・GPX で書き出し。GPX に入れる項目を選べる。2026年の更新は未確認 | iPhone を持たずに Apple Watch だけで走れる。地図表示が強い | 操作が腕時計中心になる。一覧 CSV やメモは Runkeeper ほど揃っていない |
| **Garmin Connect** | Web 版から GPX を無料で書き出せる（公式）。アプリから出せるかは記事によって違う | FIT ならピッチ・ラップまで全部残る。データの質は一番 | **Garmin の腕時計が前提**（買い替えが要る） |
| **RunGap**（iPhone） | ヘルスケアや各サービスの記録を GPX・TCX で書き出す。書き出しに有料の追加購入（3か月の購読）が要るとの記事あり | 記録を別のサービスへ移す道具として優秀 | 自分で記録するアプリではないので置き換え先にならない |
| **Polar Flow・COROS・Suunto** | 各社の腕時計のアプリ。GPX・FIT を書き出せる（詳しくは未調査） | 腕時計のデータがそのまま残る | 腕時計を買う前提 |

## 結論

- **Runkeeper のまま続ける。** 今の取り込み（CSV と GPX をそのまま読む）に一番合っていて、メモ欄と補正済みの標高がそろっている
- どれに置き換えても、**メモ欄と補正済みの標高は失う**
- Runkeeper が有料化したり書き出しをやめたりしたら、**Apple のワークアウトで記録 → HealthFit で GPX** に切り替える。そのときは、心拍の取り出しと標高を均す処理を取り込みスクリプトに足す（起伏の係数が狂わないように）

## 出典

- Runkeeper: [データの書き出し方（公式ヘルプ）](https://help.runkeeper.com/en/hc/how-to-export-your-runkeeper-data)・[2026年1月の利用記事](https://blog.djnavarro.net/posts/2026-01-05_runkeeping/)
- Strava: [無料と有料の違い](https://epicefforts.com/blogs/strava/strava-export-free-vs-premium)・[GPX の書き出し手順](https://windline.tech/blog/export-gpx-from-strava/)・[API 制限の報告（GitHub）](https://github.com/liskin/strava-offline/issues/34)
- HealthFit: [紹介記事](https://toolsandtoys.net/healthfit-export-fit-files-from-apple-watch/)・[2026年の比較記事](https://runifyapp.com/blog/ismoothrun-vs-healthfit-2026)
- WorkOutDoors: [公式サイト](http://www.workoutdoors.net/)・[App Store](https://apps.apple.com/us/app/workoutdoors/id1241909999)
- Garmin: [データの書き出し（公式）](https://support.garmin.com/en-GB/?faq=W1TvTPW8JZ6LfJSfK512Q8)・[2026年の手順記事](https://wearlaurels.com/guides/how-to-export-gpx-from-garmin-connect)
- RunGap: [Runkeeper との連携（公式ヘルプ）](https://rungap.zendesk.com/hc/en-us/articles/222528207-Using-RunKeeper-with-RunGap)・[2026年の紹介](https://www.motera.app/rungap)
- Apple Watch から GPX を出す方法: [Stamptivity](https://stamptivity.app/blog/how-to-export-gpx-from-apple-watch)・[CraftOak](https://www.craftoak.com/guides/export-gpx-strava-garmin)
