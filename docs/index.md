# ドキュメント

<style>
a {
    text-decoration: none;
    color: #90CAF9;
}
a:hover {
    text-decoration: underline;
    color: #FFFFFF;
}
</style>

## TODO リスト

ドキュメント作成と整備の進捗状況：

- [x] メインドキュメント構成（docs/index.md）
- [x] TypeScript + Rust + Tauri ハイブリッドアーキテクチャ ガイド
- [x] Rust Core 設計パターン
- [x] Web版実装 ガイド
- [x] 2026年標準 Webゲーム開発ガイド
- [x] 2DSpriteGraph ドキュメント
- [x] SFXGraph ドキュメント
- [x] MusicGraph ドキュメント
- [x] ActionGameEditor ドキュメント
- [x] CutsceneEditor ドキュメント構造
- [x] 2DSpriteEditor ドキュメント構造
- [x] 2DMapEditor ドキュメント構造
- [x] 2DEffectEditor ドキュメント構造
- [x] GameUIEditor ドキュメント構造
- [x] SoundStudio ドキュメント構造
- [x] MessageStudio ドキュメント構造
- [ ] 実装コード例の充実化
- [ ] API リファレンス
- [ ] トラブルシューティングガイド
- [ ] チュートリアルビデオ制作

## 目次

- [ドキュメント構成](#ドキュメント構成)
  - [TypeScript (React) + Rust Core + WebAssembly + Tauri](#typescript-react--rust-core--webassembly--tauri)
  - [ゲーム開発・ツール](#ゲーム開発ツール)
    - [2DSpriteGraph](#2dspritegraph)
    - [SFXGraph](#sfxgraph)
    - [MusicGraph](#musicgraph)
    - [ActionGameEditor](#actiongameeditor)
    - [CutsceneEditor](#cutsceneeditor)
    - [2DSpriteEditor](#2dspriteeditor)
    - [2DMapEditor](#2dmapeditor)
    - [2DEffectEditor](#2deffecteditor)
    - [GameUIEditor](#gameuieditor)
    - [SoundStudio](#soundstudio)
    - [MessageStudio](#messagestudio)

---

## ドキュメント構成

### [TypeScript (React) + Rust Core + WebAssembly + Tauri](typescript-react-rust-wasm-tauri/)

ハイブリッドアプリケーション開発のための総合ガイド

#### 関連ドキュメント

- [Rust Core](typescript-react-rust-wasm-tauri/specs/RustCore.md) - アプリケーション中核ロジックの設計パターン
- [Webブラウザーで動作させる最適解](typescript-react-rust-wasm-tauri/specs/WebBrowser.md) - Web版とDesktop版の共有アーキテクチャ
- [Webブラウザでのゲーム開発](typescript-react-rust-wasm-tauri/specs/WebBrowserGameDevelopment.md) - 2026年標準のゲーム開発ガイド（WebGPU、AI統合、パフォーマンス最適化）

---

## ゲーム開発・ツール

### [2DSpriteGraph](2DSpriteGraph/)

2Dスプライト画像を効率的に管理・編集するノードベースグラフエディタ

**主な機能:**
- スプライト管理と変換処理
- アニメーション定義
- スプライトシート生成
- メタデータ出力

### [SFXGraph](SFXGraph/)

ゲーム用の効果音（SFX）を管理・処理するノードベースオーディオエディタ

**主な機能:**
- 音声ファイル管理
- エフェクト処理（リバーブ、EQ、コンプレッサーなど）
- 波形解析と最適化
- バッチ処理対応

### [MusicGraph](MusicGraph/)

ゲーム用BGMと楽曲を管理・編集するノードベースミュージックエディタ

**主な機能:**
- 楽曲ファイル管理
- テンポ・ピッチ調整
- ループ・シーン管理
- 適応型音楽システム対応

### [ActionGameEditor](ActionGameEditor/)

アクションゲームの制作を支援する統合エディタ

**主な機能:**
- ゲームロジック設計
- キャラクター制御
- 敵AI制御
- 状態管理と衝突判定

---

## その他のエディタ

### [CutsceneEditor](CutsceneEditor/)

シーンやカットシーンの制作・管理をサポートするエディタ

**主な機能:**
- カットシーンの制作と管理
- キャラクターアニメーション制御
- カメラワーク設定
- タイミング・シーケンス制御
- 音声・効果音の同期

### [2DSpriteEditor](2DSpriteEditor/)

2Dスプライト画像の作成・編集・管理をサポートするエディタ

**主な機能:**
- スプライト画像の描画・編集
- アニメーションフレーム管理
- スプライトシート生成
- メタデータ設定
- 複数スプライト間の一貫性管理

### [2DMapEditor](2DMapEditor/)

2Dゲームマップの設計・制作・管理をサポートするエディタ

**主な機能:**
- マップタイルの配置
- レイヤー管理
- コリジョン（衝突判定）設定
- スポーン地点・オブジェクト配置
- 環境設定（BGM、背景など）

### [2DEffectEditor](2DEffectEditor/)

ゲーム内の2D特殊効果（VFX）の制作・管理をサポートするエディタ

**主な機能:**
- パーティクルシステム
- スプライトアニメーション
- エフェクトのプレビュー
- タイミング制御
- 再利用可能なエフェクトテンプレート

### [GameUIEditor](GameUIEditor/)

ゲームのユーザーインターフェース（UI）設計・制作・管理をサポートするエディタ

**主な機能:**
- UIレイアウト設計
- ウィジェット配置・管理
- アニメーション設定
- テーマ・スタイル管理
- レスポンシブデザイン対応
- インタラクション設定

### [SoundStudio](SoundStudio/)

ゲーム用の効果音（SFX）と環境音の制作・管理をサポートするツール

**主な機能:**
- オーディオ編集機能
- 波形表示とエディティング
- エフェクト処理（EQ、リバーブ、コンプレッサーなど）
- バッチ処理・自動化
- サウンドキューシステム
- ゲーム連携

### [MessageStudio](MessageStudio/)

ゲーム内テキスト・メッセージシステムの制作・管理をサポートするツール

**主な機能:**
- メッセージ編集・管理
- ダイアログツリー設計
- 多言語対応（ローカライゼーション）
- キャラクターセット管理
- メッセージフロー制御
- ゲーム連携・プレビュー
