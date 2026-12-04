# Character Motion Studio

Noto-Forest が開発する、1枚のイラストから待機モーションを生成するブラウザツールです。画像を読み込み、揺れ・呼吸・髪の慣性を調整して動画やGIFに書き出せます。

**[アプリを開く](https://noto-forest.github.io/character-motion-studio/)** ｜ [Noto-Forest](https://noto-forest.com/)

現在の実装: **v0.2.8**（2026-12-05時点、最新機能のiPhone実機検証待ち）

<img src="leaf-sample.png" alt="標準サンプルキャラクター LEAF" width="200">

## 特徴

- 1枚の画像を共有頂点メッシュで変形する周期的な待機モーション
- 全身・腰上・バストアップに対応した制御点の初期配置と手動調整
- WebGLによるプレビューと動画描画（Canvas 2D互換方式あり）
- プレビューと書き出しの解像度・fps・メッシュ密度を独立設定
- MP4、WebM、GIF書き出し（ブラウザ対応状況に依存）
- モーション設定・制御点のJSON保存／読み込み
- 標準サンプルキャラクター LEAF

## 使い方

1. アプリを開き、標準サンプルまたは任意の画像を読み込む。透過PNGを推奨。
2. 構図を選択し、必要に応じて制御点を編集する。
3. プリセットまたは各モーションパラメータで揺れ方を調整する。
4. 書き出し品質と形式を選択して動画を生成する。
5. 生成後のプレビューで確認し、ダウンロードまたは対応端末の共有機能で保存する。

推奨の初回試験: プレビュー長辺720px／30fps／軽量、出力長辺480px／30fps／軽量、MP4フレーム単位方式。高解像度・60fpsの安定性は端末依存であり、保証しません。

画像処理はブラウザ内で行います。MP4フレーム単位方式では外部CDNからmp4-muxerを読み込みます。オフライン動作は保証していません。背景付き画像は背景も変形します。AI背景除去・部位分割は未実装です。

## 開発資料

| 資料 | 内容 |
|---|---|
| [CHANGELOG](CHANGELOG.md) | バージョン別の変更履歴 |
| [ROADMAP](ROADMAP.md) | 今後の開発計画と検証条件 |
| [Development Log](docs/DEVELOPMENT_LOG.md) | 開発経緯、問題と対策、検証結果 |
| [Design Decisions](docs/DESIGN_DECISIONS.md) | 技術的意思決定（ADR） |
| [Architecture](docs/ARCHITECTURE.md) | 現在の処理構成・制約 |
| [AI Development](docs/AI_DEVELOPMENT.md) | 通常チャットによる対話型開発の事例 |

## 開発・検証

単一のHTMLとサンプル画像で構成し、GitHub Pagesで公開しています。ローカルではHTTPサーバー経由で開くことを推奨します（例: `python -m http.server 8000`）。WebCodecs等はブラウザ・セキュアコンテキスト・コーデック対応に依存します。

本プロジェクトは人間とChatGPTの対話で開発し、人間が実機確認と採用判断を担当しています。実装済みと検証済みは区別して記録します。

## 利用許諾

**Source Available（ソース公開型）** — OSI認定のオープンソースライセンスではありません。

| 利用方法 | 条件 |
|---|---|
| 公式ツール・許可されたローカル環境での動画制作（個人／法人、商用／非商用） | 許可・現時点で追加許諾料不要 |
| 自己の素材から作成した動画の収益化・有償納品 | 許可（必要な素材の権利が前提） |
| コードの学習・私的改変・GitHub上のFork・改善提案 | 許可 |
| ソフトウェアの第三者向け再配布・製品組み込み・別サービスとしての提供（有料／無料） | 個別許諾 |
| LEAF・ブランド素材 | 別条件 |

- [LICENSE](LICENSE): ソフトウェア・開発資料の利用許諾（英語正文）
- [ASSET_LICENSE.md](ASSET_LICENSE.md): LEAF・ブランド素材
- [TERMS_OF_USE.md](TERMS_OF_USE.md): ツール利用・生成物
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md): 外部ライブラリ

GitHubの規約および法令上の権利を制限するものではありません。詳細は各文書を参照してください。個別許諾の問い合わせは [Noto-Forest](https://noto-forest.com/) へ。
