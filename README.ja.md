以下は英語のREADMEを日本語に翻訳したものです:

# opendata-tokyo-oshima
The English README is available here: [README.md](README.md)

この プロジェクトは、東京の大島の交通スケジュールデータを収集し、公開するものです。

## 機能
- トーカイ汽船の最新のスケジュールデータを自動的に取得します
- データを CSV ファイルとして `data` ディレクトリに保存します。1日ごとにファイルを作成します
- データ取得タスクを毎時間実行するように GitHub Actions ワークフローをスケジュールします

## データ/API
データは[東海汽船のフェリー時刻表ウェブサイト](https://www.tokaikisen.co.jp/schedule/)から取得されます。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
