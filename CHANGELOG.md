# Changelog

2026-12-05時点の履歴。正式なGitタグやリリースの発行を意味しません。実機検証状況は [Development Log](docs/DEVELOPMENT_LOG.md) を参照してください。

## v0.3.4b — 内部背景除去ベンチマーク
- AI管理に折りたたみ式評価パネル。単色・森の固定サンプル、FP16/FP32、正解・予測・差分表示、JSON/CSV。
- 二値閾値128のIoU/Dice/前景保持/背景除去/precisionと連続alpha MAE/MSE、初期化時間と前後処理込み時間を記録。
- 既存編集状態を変更しない。合成マスクの関数試験済み。実推論・端末性能未確認。

## v0.3.4a — 背景除去比較用LEAF
- 透過LEAFに単色または固定シードの森背景を合成するサンプルを追加。元PNGは変更なし。
- 構文・ID検証済み。実機・推論比較は未実施。

## v0.3.4 — 非破壊マスク編集
- AI結果または元画像から手動の除去・復元ブラシ、サイズ・硬さ、赤色マスク表示、比較、ズーム・移動、Undo/Redo、PNG保存・適用。
- 編集中の素材差し替えと書き出しを制限。AI入力をPNG Blob経由に変更。
- 構文・ID・ブラシ中央の除去復元と履歴上限の関数試験済み。実機未確認。

## v0.3.3a — タブ固定改善
- 作業領域タブを独立した上部stickyバーへ移動。プレビューの固定位置はバーの実測高さに追従。
- モバイルでタブ切替時に作業領域の先頭へ戻る。短い画面ではプレビュー固定を解除し、タブを優先。
- 既存ID・構文検証済み。実機未確認。

## v0.3.3 — ブランドUI刷新
- 素材・モーション・出力・AI管理の4タブ、レスポンシブプレビュー、折りたたみ詳細設定。
- 森緑・夜紺・葉色・金色のデザイン、キーボード操作とフォーカス表示。
- 既存HTML IDの全保持とJavaScript構文を検証。実機表示・操作は未確認。

## v0.3.2 — ローカルモデル入出力
- モデルごとにONNX・設定JSONをファイル選択で登録。既存キャッシュを上書きせず不足分を保存。
- 保存済み各ファイルを個別にダウンロードするバックアップ操作を追加。
- 名前・概算容量・先頭バイト・JSON形式の簡易検証。公式SHA-256照合は未実装。
- 構文と誤モデル名・サイズ拒否の模擬テスト済み。iPhone実ファイル入出力・推論は未確認。

## v0.3.1 — AIモデル管理
- モデル一覧、実キャッシュに基づく保存判定、ファイル別取得進捗、中止、再試行、個別削除、サイト容量目安、永続保存要求。
- 推論時は保存済みモデルのみ使用。モデル取得と推論を分離。共通設定は他モデルが使用中なら保持。
- 構文・キャッシュ判定の模擬テスト済み。実ダウンロード・iPhone実機未確認。

## v0.3.0 — AI背景除去（試験版）
- BiRefNet Lite 512とTransformers.jsによる端末内推論を追加。WebGPU優先、WASMは明示選択可能。
- 元画像保持、比較、適用、復元、透過PNG保存。初回取得容量を表示。
- 構文・アルファ合成の関数テスト済み。モデル実行・iPhone実機は未確認。

## Documentation / 2026-12-05
- 公開ライセンス1.0、ブランド素材条件、ツール利用条件、外部ライブラリ通知を追加。
- ADR-008に採用理由と管理上の注意点を記録。アプリの動作変更なし。

## v0.2.8 — 品質設定の分離
- プレビュー専用の解像度、目標fps、メッシュ密度を追加。
- 動画・GIFの品質設定から分離。表示解像度の明示、描画タイミング調整。
- 設定選択とアスペクト比のヘルパー関数を検証。iPhone実機は未確認。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/f1b63d2eee713ea86f474caf1c70358c00b6644e)

## v0.2.7 — GPUプレビュー
- プレビュー専用WebGLコンテキスト、ガイド線の別描画、実測描画fps表示。
- 出力エンジンを維持し、互換描画を用意。実機検証待ち。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/ff129a4972609c0f8b27a936b48ba86a179fc089)

## v0.2.6 — GPU書き出し
- MP4・WebM・GIFの変形描画を共有頂点WebGL方式へ変更。
- Canvas 2D互換描画と使用エンジン表示を追加。
- 開発者のiPhone確認で動画のメッシュ状の線が解消。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/c3f65e0102ef792ff2911837cfefd0e9697a7d57)

## v0.2.5 — 境界線対策
- ガイド線・制御点をプレビューに限定する制御を明示。
- 三角形の描画領域を重ねる処理を調整。実機の動画では線が残った。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/bf0bd85a03e053858c823db7a6cc3b3547a0ded4)

## v0.2.4 — LEAFサンプル
- Noto-ForestのデフォルメLEAFを標準画像に採用。体型に合わせた制御点を設定。
- 画像未配置時は旧サンプルへフォールバック。
- PNGは人間がアップロードし、GitHub上で名前を修正。
- [実装](https://github.com/noto-forest/character-motion-studio/commit/9de87d21b8e70ec2137902c3a0f096d91ca61c56) / [画像登録](https://github.com/noto-forest/character-motion-studio/commit/6ebe5f1e079a47dcbb2c8b6b05cc6d656a3653e5) / [名前修正](https://github.com/noto-forest/character-motion-studio/commit/fec7488930597bde1403efff8f2288780e2ae313)

## v0.2.3 — フレーム取得・診断
- RGBAピクセルからVideoFrameを構築し、品質優先エンコードに変更。
- フレーム数、ハッシュの種類数、タイムスタンプの種類数を診断。
- 初期値を30fps・軽量メッシュ・フレーム単位方式へ変更。
- 開発者が初期設定で正常な動画生成を確認。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/ec56fd82d988f5cc4d8cedbf3722736575f364a7)

## v0.2.2 — 高品質動画出力
- 60fps、3段階のメッシュ密度、解像度とfpsに応じたビットレート。
- WebCodecsとmp4-muxerによるフレーム単位MP4、互換録画への切り替え。
- 実機で動画がほぼ静止する症状や60fps時のカクつきを報告。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/fda769f29c07fefa482b84bb5a9c472e80d0d81f)

## v0.2.1 — MP4対応
- MP4優先、形式選択、背景色、動画プレビュー、ダウンロード、対応端末の共有機能。
- 開発者がiPhoneでMP4保存を確認。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/89c594547c24a5c95001ca52eaf1b201256ace9d)

## v0.2 — モバイル編集
- 全身・腰上・バストアップの構図、制御点のタップ・ドラッグ・XYスライダー、モーションプリセット。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/007d6919e23fd8e1506a1175cbb8532563259458)

## v0.1 — 初期実装
- Canvas 2D三角形メッシュ、6制御点、周期的な揺れと呼吸、頭部補正、髪の遅延動作。
- モーション設定JSON、GIF、MediaRecorderによる動画出力。
- [Commit](https://github.com/noto-forest/character-motion-studio/commit/70c136b5b0954c38bbaa9f4b79eed532b2684e0d)
