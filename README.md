# CycleHR

サイクリング用の Pebble ウォッチフェイスです。直近60分の心拍数を1分ごとに記録し、心拍ゾーンで色分けした棒グラフで表示します。

## 画面構成（上から）

1. **天気**：アイコン、気温（℃）、天候を出します。Open-Meteo を使うので、API キーは要りません。30分ごとに更新します。
2. **時刻**：大きな時刻、AM/PM、曜日と日付を出します。
3. **現在の心拍数**：ハートのアイコンと bpm を出します。センサーは15秒間隔でサンプリングします。
4. **1-MIN HR ZONES**：直近60分の心拍を、1分1本の棒グラフで出します。ゾーンの色は、Z1 がグレー、Z2 が青、Z3 が緑、Z4 が黄、Z5 が赤です。
5. **凡例**：Z1 から Z5 までです。

履歴は、ウォッチフェイスを閉じても保存されます。再び表示したときは、経過した時間の分だけずらして復元します。

## 設定

時計のアプリから設定画面を開き、次の2つを変えられます。

- 年齢：最大心拍数を「220 − 年齢」で決めます。初期値は35歳（最大心拍数185）です。ゾーンの境界は、最大心拍数の60%、70%、80%、90%です。
- 時刻の表示：時計本体の設定に合わせるか、12時間表示か、24時間表示かを選びます。

設定画面のページ（`docs/cyclehr.html`）は、`https://pikaring.github.io/ubiquitous-space-broccoli/cyclehr.html` で公開しています。アドレスは `src/pkjs/index.js` の `CONFIG_URL` にあります。

## 対応機種

| 機種 | 表示 |
|---|---|
| diorite（Pebble 2 HR） | モノクロなので、棒と凡例は白で出します。 |
| emery（Pebble Time 2） | フルカラーです。 |

## ビルド

```
pebble build
pebble install --emulator emery   # エミュレータ
pebble install --phone <IP>       # 実機
```

エミュレータには心拍のデータがないので、グラフを確かめるには、実機（diorite か emery）が要ります。天気は、スマホの位置情報を使います。

## CloudPebble との同期

このリポジトリは、`package.json` がリポジトリの直下にあるので、CloudPebble の「Import from GitHub」でそのまま取り込めます。取り込むときは、リポジトリに `pikaring/cyclehr`、ブランチに `main` を指定します。

## 由来

`pikaring/ubiquitous-space-broccoli` の `cyclehr-cloudpebble` ブランチを、独立したリポジトリにしたものです。Pebble Round 2（丸型）には心拍センサーがないため、この版は対象にしていません。
