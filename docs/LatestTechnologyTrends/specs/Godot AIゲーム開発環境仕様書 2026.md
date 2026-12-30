# Godot AIゲーム開発環境仕様書 2026

- 文書種別：開発環境・リポジトリテンプレート仕様書
- 基準日：2026-12-30
- ステータス：採用方針（実装済みを意味しない）
- 対象：Godotによるデスクトップゲーム開発、VS Code + GitHub CopilotによるAI支援実装
- 参照元：`最新技術トレンド-2026.md`のGodot版開発環境・ワークフロー・フォルダー構成・ファイル分類

## インデックス

1. [目的・適用範囲](#scope)
2. [採用技術と責務](#stack)
3. [最小構成とファイル仕様](#files)
4. [初期セットアップ](#setup)
5. [Godotアーキテクチャ規約](#architecture)
6. [Copilotによる実装フロー](#workflow)
7. [AI生成アセットの管理](#assets)
8. [テスト・CI・品質ゲート](#quality)
9. [セキュリティ・バージョン管理](#security)
10. [受け入れ条件](#acceptance)
11. [拡張時のフォルダー追加方針](#extensions)
12. [公式確認先](#references)

<a id="scope"></a>
## 1. 目的・適用範囲

この仕様書は、AI実装エージェントがGodotプロジェクトを安全かつ段階的に構築するための**最小テンプレート**と運用ルールを定義する。ゲーム固有の戦闘、ステージ、キャラクター、UI仕様は`docs/GameSpecification.md`に記述し、本書から推測して実装しない。

- Godot版は**C++23 + DirectX 12による独自エンジン版とは別バリエーション**として扱う。
- Tauriによる制作ツール開発とも混同しない。
- 実装は仕様策定 → 設計 → タスク分解 → AI実装 → Godot検証 → テスト → レビュー → エクスポートの順とする。
- 初期構成は18ファイル。Godot自体の必須ファイルは`project.godot`のみで、他17ファイルは**本プロジェクトの推奨初期テンプレート上の必須**とする。
- 例示したファイル名を空ファイルとして生成しない。Godotが読み込む`.tscn`、`.gd`等には有効な内容を設定する。

<a id="stack"></a>
## 2. 採用技術と責務

| 分類 | 採用技術 | 責務・採用条件 |
|---|---|---|
| ゲームエンジン | Godot 4.x | シーン、Node、Resource、アニメーション、物理、エクスポート。正確な安定版は導入時に確認 |
| IDE | Visual Studio Code | GDScript編集、Git、タスク、Copilot |
| AI開発支援 | GitHub Copilot / Agent Mode | 仕様参照、変更範囲内の実装、テスト生成、レビュー補助 |
| 基本言語 | GDScript | ゲームロジック。GodotのLanguage Serverと連携 |
| 高負荷処理 | C++ GDExtension（任意） | プロファイル結果とADRで必要性を確認してから追加 |
| バージョン管理 | Git + GitHub | 差分、レビュー、ロールバック |
| CI | GitHub Actions | Godotヘッドレス検証、必要時にテストとエクスポート |
| 仕様書 | Markdown + ADR + AGENTS.md | 仕様の正本、設計判断、AIの共通指示 |
| 2D生成 | ComfyUI + MCP（任意） | 画像生成。MCPサーバーの実装と権限は別途選定 |
| 3D生成 | Blender + Python + MCP（任意） | モデル編集とGLB書き出し |
| SE / Music | AudioGen / MusicGen + Python + MCP（任意） | 音声生成と素材の検証 |

**バージョン原則：** `4.x`等は参考系列であり、2026-12-30時点の最新安定版を検証した値ではない。導入時にGodot本体、エクスポートテンプレート、拡張、生成モデルを個別に固定する。

<a id="files"></a>
## 3. 最小構成とファイル仕様

### 3.1 フォルダー構成

```text
godot-game/
├── project.godot
├── README.md
├── AGENTS.md
├── .gitignore
├── .gitattributes
├── .editorconfig
├── .vscode/
│   ├── settings.json
│   └── extensions.json
├── .github/
│   ├── copilot-instructions.md
│   └── workflows/
│       └── validate.yml
├── docs/
│   ├── .gdignore
│   ├── GameSpecification.md
│   ├── Architecture.md
│   ├── Testing.md
│   └── AssetPipeline.md
├── scenes/
│   └── boot/
│       └── boot.tscn
├── scripts/
│   └── core/
│       └── scene_router.gd
└── tests/
    └── unit/
        └── test_damage_calculator.gd
```

### 3.2 ファイルごとの仕様

| ファイル | 区分 | 必須内容・責務 | 検証方法 |
|---|---|---|---|
| `project.godot` | Godot必須 | エンジン設定、アプリ名、入力、`run/main_scene`の指定 | Godotで開ける・起動できる |
| `README.md` | 採用構成必須 | 前提環境、セットアップ、実行、テスト、ビルド、フォルダー案内 | 記載手順で再現できる |
| `AGENTS.md` | 採用構成必須 | 仕様の優先順位、変更対象、命名、禁止事項、テスト条件 | AI指示との矛盾がない |
| `.gitignore` | 採用構成必須 | `.godot/`、秘密情報、生成キャッシュ等の除外 | `git status`で不要ファイルが出ない |
| `.gitattributes` | 採用構成必須 | 改行、バイナリ、必要時のGit LFS | Gitの属性を確認 |
| `.editorconfig` | 採用構成必須 | 文字コード、インデント、改行、末尾改行 | VS CodeとCIで一致 |
| `.vscode/settings.json` | 採用構成必須 | Godot実行パス・GDScript連携など（環境固有の絶対パスは避ける） | 補完・診断が動く |
| `.vscode/extensions.json` | 採用構成必須 | GDScript、GitHub Copilot等の推奨拡張 | 推奨拡張を導入できる |
| `.github/copilot-instructions.md` | 採用構成必須 | Godot固有のScene/Node/Signal/Resource編集ルール | `AGENTS.md`と整合する |
| `.github/workflows/validate.yml` | 採用構成必須 | Godotバージョン固定、ヘッドレスインポート・検証 | PRで検証成功 |
| `docs/.gdignore` | 採用構成必須 | ドキュメントをGodotのインポート対象から除外 | ドキュメントがゲームアセット化されない |
| `docs/GameSpecification.md` | 採用構成必須 | ゲームループ、操作、画面遷移、受け入れ条件 | 実装対象の仕様が明記される |
| `docs/Architecture.md` | 採用構成必須 | Scene/Node/Signal/Resource、責務、依存、保存方式 | システム境界が明確 |
| `docs/Testing.md` | 採用構成必須 | テスト範囲、実行手順、成功条件、未検証事項 | ローカル・CIで再現 |
| `docs/AssetPipeline.md` | 採用構成必須 | 生成元データ、変換、検査、権利、採用素材の管理 | アセットの出典・品質を追跡できる |
| `scenes/boot/boot.tscn` | 採用構成必須 | 起動用Node構成、初期化・遷移の入口 | メインシーンとして起動可能 |
| `scripts/core/scene_router.gd` | 採用構成必須 | シーン遷移の集中管理。起動時は未実装機能に依存しない | 起動シーンから呼べる |
| `tests/unit/test_damage_calculator.gd` | 採用構成必須の例 | 戦闘を作る場合の最初の単体テスト。別ジャンルでは最初のロジックテストに置換 | 採用テスト基盤で実行できる |

**整合条件：** `boot.tscn`を`project.godot`のメインシーンとして設定し、`scene_router.gd`を使うなら有効なスクリプト参照を持たせる。`test_damage_calculator.gd`はゲームのダメージ計算実装が存在しない段階では実行対象にせず、適切な最初のテストへ置き換える。テスト基盤（GUT / gdUnit4等）は選定・導入が必要。

<a id="setup"></a>
## 4. 初期セットアップ

1. Godot公式から対象OS向けの安定版を選び、プロジェクトのGodot版を固定する。
2. Godotで新規プロジェクトを作成し、`project.godot`を生成する。
3. Gitリポジトリを初期化し、`.gitignore`でGodot生成キャッシュと秘密情報を除外する。
4. VS CodeにGodot対応のGDScript拡張とGitHub Copilotを導入し、Godot Language Serverとの連携を確認する。
5. `docs/`に仕様・設計・テスト・アセット方針を記述する。未決事項は未決と明示する。
6. `boot.tscn`と`scene_router.gd`を有効なGodotファイルとして作成し、起動・遷移の最小経路を検証する。
7. テスト基盤を選定し、最初の機能に対応する単体テストを作成する。
8. `validate.yml`でヘッドレス検証を実行し、Pull Requestで結果を確認する。

<a id="architecture"></a>
## 5. Godotアーキテクチャ規約

- **Scene**：独立して配置・再利用できるゲームオブジェクトや画面を表す。
- **Node**：Scene内の責務を持つ構成要素。深い階層や不要なManagerを増やさない。
- **Signal**：イベント通知。送信元は購読先の具体的な実装に依存しないようにする。
- **Resource**：能力値、武器、ステージ設定などの共有データ。実行中の状態と静的定義を分ける。
- **GDScript**：ロジックを担当。UI、物理、保存処理の責務を混在させない。
- **Autoload**：アプリ全体で必要なサービスだけを登録し、名称と責務を`Architecture.md`に記録する。
- **C++ GDExtension**：プロファイリングで必要性が確認できた場合のみ、`native/`を追加してADRを記録する。
- **命名**：ファイルは原則`snake_case`、クラスは`PascalCase`。GodotのリソースパスとUIDを保護する。

<a id="workflow"></a>
## 6. Copilotによる実装フロー

| フェーズ | AIに渡す情報 | AIの作業 | 人による確認 |
|---|---|---|---|
| 仕様 | `GameSpecification.md` | 不明点・矛盾の抽出、受け入れ条件の整理 | ゲーム要件の確定 |
| 設計 | `Architecture.md`、ADR | Node/Signal/Resourceの候補と影響範囲の整理 | 責務と依存の承認 |
| タスク | GitHub Issues | 実装単位・変更ファイル・テストへの分割 | 優先順位と範囲の確認 |
| 実装 | Issue、`AGENTS.md` | GDScript/Scene/Resourceの小さな差分作成 | 既存機能との整合性 |
| 検証 | `Testing.md` | テスト実行、失敗分析、修正 | Godotで操作・描画確認 |
| レビュー | Pull Request | 変更内容と未検証事項の要約 | 差分・ライセンス・品質を確認 |
| 配布 | Export設定 | ビルドと成果物検証 | 対象OSで起動確認 |

**エージェントの不変条件：** 既存APIを調査してから編集する。仕様を勝手に確定・変更しない。新規ファイルは必要なときだけ追加する。シーン参照切れを起こさない。テスト未実施を成功と表現しない。

<a id="assets"></a>
## 7. AI生成アセットの管理

初期18ファイルにはアセット生成用の実装ファイルを含めない。AI生成を採用した時点で次の任意フォルダーを追加する。

- `tools/comfyui/`：ComfyUIのワークフローJSON。
- `tools/blender/`：Blender PythonによるGLB書き出し・検証。
- `tools/audio/`：AudioGen、MusicGenの生成・正規化スクリプト。
- `tools/mcp/`：MCP接続設定の例。APIキー等は保存しない。
- `external-assets/`：元画像、`.blend`、未加工音声、プロンプト、シード、モデル版、ライセンス。
- `assets/`：検証済みのPNG、GLB、WAV、OGG等の完成素材。

**フロー：** 仕様化 → AI生成 → 元データ保管 → 形式・品質・ライセンス検査 → 完成素材への変換 → Godotインポート → Scene/Resource参照 → 動作確認。

<a id="quality"></a>
## 8. テスト・CI・品質ゲート

| ゲート | 必須確認事項 | 合格条件 |
|---|---|---|
| 構文・ロード | Godotヘッドレス起動、GDScript解析、シーン参照 | エラーなし |
| 機能 | 仕様の入力・遷移・保存・戦闘等 | 受け入れ条件を満たす |
| アセット | 出力形式、サイズ、権利、参照先 | 不正・欠損・権利未確認なし |
| 回帰 | 既存テストの再実行 | 新たな失敗なし |
| 性能 | 対象GPU、FPS、メモリ、ロード時間 | 仕様で決めた予算内 |
| 配布 | Exportテンプレート、起動、必要ファイル | 対象OSで起動可能 |

ヘッドレス検証例（導入したGodot版のCLI仕様に合わせて調整）：

```bash
godot --headless --path . --editor --quit
```

このコマンドだけではゲームロジックの単体テストやGUIの品質を保証しない。テストフレームワークと実機確認を別途行う。

<a id="security"></a>
## 9. セキュリティ・バージョン管理

- Gitには`.godot/`等の生成キャッシュ、APIキー、認証情報を含めない。
- MCPはファイル・シェル実行権限を必要最小限にし、外部サーバーの出所とコードを確認する。
- AI生成素材はモデル名、checkpoint、プロンプト、シード、生成日、ライセンス、利用条件を記録する。
- Godot本体、エクスポートテンプレート、アドオン、`godot-cpp`の対応版を記録する。
- 大容量素材はGit LFSや外部保管庫を検討し、CIで再現できる配置手順を整える。
- 公式リリースを確認するまでは「最新安定版」と断定しない。

<a id="acceptance"></a>
## 10. 受け入れ条件

- [ ] Godotが`project.godot`を開ける。
- [ ] `boot.tscn`が有効なメインシーンとして起動できる。
- [ ] `scene_router.gd`の参照にエラーがない。
- [ ] VS CodeでGDScriptの補完・診断が動作する。
- [ ] `AGENTS.md`とCopilot固有指示が矛盾しない。
- [ ] 仕様・設計・テスト・アセット方針の4文書に実際の内容がある。
- [ ] Gitの追跡対象に秘密情報や不要キャッシュがない。
- [ ] GitHub Actionsのヘッドレス検証が成功する。
- [ ] 選定したテスト基盤で最初の単体テストが成功する。
- [ ] AIが作成した差分を人がレビューし、未検証事項を記録できる。

<a id="extensions"></a>
## 11. 拡張時のフォルダー追加方針

| 必要になった機能 | 追加フォルダー | 代表ファイル例 |
|---|---|---|
| プレイヤー・敵 | `scenes/characters/`、`scripts/characters/` | `player.tscn`、`player_controller.gd` |
| 戦闘・コンボ | `scripts/gameplay/`、`resources/definitions/` | `combo_controller.gd`、`sword_01.tres` |
| UI | `scenes/ui/`、`scripts/ui/`、`resources/themes/` | `hud.tscn`、`hud_controller.gd` |
| AI敵行動 | `scripts/ai/` | `enemy_brain.gd` |
| セーブ | `scripts/systems/`、`tests/integration/` | `save_service.gd`、`test_save_service.gd` |
| AI生成 | `tools/`、`external-assets/`、`assets/` | `export_glb.py`、`asset_manifest.json`、`player.glb` |
| C++拡張 | `native/` | `SConstruct`、`src/register_types.cpp` |
| 詳細CI | `.github/workflows/` | `test.yml`、`export.yml` |

**追加条件：** 仕様上の必要性、責務、参照元、テスト、アセット出典が明確な場合のみ新設する。

<a id="references"></a>
## 12. 公式確認先

- Godot：https://godotengine.org/
- Godotドキュメント：https://docs.godotengine.org/
- Godot Releases：https://github.com/godotengine/godot/releases
- Godot C++ bindings：https://github.com/godotengine/godot-cpp
- Visual Studio Code：https://code.visualstudio.com/
- GitHub Copilot：https://github.com/features/copilot
- GitHub Actions：https://docs.github.com/en/actions
- MCP：https://modelcontextprotocol.io/

**注記：** リンク先の最新リリース番号・到達性は本書作成時にライブ検証していない。導入時に公式情報を照合する。
