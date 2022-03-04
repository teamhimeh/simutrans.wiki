OTRPのリリースログです。v30以前の更新内容は https://otrp-info.128-bit.net/ を参照してください。

## v31
更新日： 2022年3月4日  
ダウンロード先： https://osdn.net/projects/otrp/releases/76811

- [Simutrans KU-TA v6](https://github.com/KU-TANS/simutrans/tree/KUTA_v6)をベースに切り替えました。
    - KU-TA版については[こちら](https://kanazawaxpress.blog.fc2.com/blog-entry-222.html)を参照してください。
    - KU-TA版では取り除かれていたログ送信機能は、本バージョンでは動作します。
    - 以下の変更項目についてはKU-TA版を基準とした変更になります。
- mac版で起動できない問題を修正しました。
- 「回復運転」の状態をゲームにセーブするようにしました。
- `waiting_limit_for_first_come_first_serve` を高度な設定に追加しました。
    - `first_come_first_serve` がONのときでも、各貨物毎に停留所の待機数がこの値を超えると、旅客/貨物の到着順が保持されなくなります。
    - これにより駅に著しく旅客が溜まった状態で高負荷になる現象を避けることができます。
    - デフォルト値は50万です。
- https://github.com/teamhimeh/simutrans/issues/46 で報告された問題を修正しました。
- delay toleranceと「出発直前に積載」を組み合わせたときに積載できなくなる問題を修正しました。
- ja.tabを更新しました。
    - KU-TA版の `ja.KU-TA_transfer.tab` の内容を追記しただけです。