# 画像認識とAIモデル効果音・音声生成 仕様書

- 対象プロジェクト: K-SFX-Graph
- 文書種別: 機能仕様・実装指針
- ステータス: 初版ドラフト

## 1. 目的とスコープ
画像から音に関係する情報を抽出し、ユーザーが確認・編集した音響記述をもとに効果音を生成する。またテキストからの効果音生成と音声合成（TTS）を提供する。生成済み音声は通常の音声処理グラフで編集・再生・書き出しできること。

### 対象
- 静止画像の読み込み、画像全体または指定領域の解析
- 画像解析結果から音響記述と生成プロンプトを作成
- テキストからの効果音生成、テキストからの音声合成
- AIモデル選択、生成ジョブ、プレビュー、履歴、キャッシュ
- 既存のGenerator / Modifier / Filter / Effect / Mixer・Bus / Outputとの接続

### 初期対象外
- 動画の時間方向解析、リアルタイムAI音声生成、音声クローン、モデル学習
- 画像に存在しない動作・音の事実認定（候補としての推測は許可）

## 2. 設計原則
1. **解析・音響記述・生成を分離**する。画像認識モデルと音声生成モデルは交換可能にする。
2. **明示的なGenerate操作**を基本とする。ノード値の変更だけでは高負荷な生成を開始しない。
3. **AI推論はオーディオ再生スレッドで実行しない**。完了後の音声のみ通常の音声グラフへ渡す。
4. 画像の内容と、そこから推測した音を区別する。ユーザーは生成前に音響記述を編集できる。
5. モデルごとに対応機能・設定・制約が異なるため、機能検出に基づくUIを表示する。
6. 外部モデルやサービスを使用する場合はライセンス、送信データ、利用料金を明示する。

## 3. 基本ワークフロー
```text
Image Input → Image Analyzer → Sound Description → AI Audio Generator
                                                       ↓ Audio Asset
                                  Modifier / Filter / Effect → Mixer → Output

Text Input ───────────────────────→ AI Audio Generator
Text Input ───────────────────────→ AI Speech Generator → Audio Asset
```

1. 画像を読み込み、必要なら矩形領域を選択する。
2. Image Analyzerが視覚的な事実と不確かな候補を構造化して返す。
3. Sound Descriptionが音源、動作、質感、距離、長さなどの編集可能な候補を生成する。
4. ユーザーが候補を確認・修正し、Generateを押す。
5. 非同期ジョブがAI Runtimeで生成を実行し、結果を一時ファイルへ書き込む。
6. 検証・確定後にAudio Assetとして登録し、プレビューと下流処理を可能にする。

## 4. ノード仕様

### 4.1 Image Input
- 分類: Input
- 入力: なし
- 出力: `Image: ImageRef`
- 設定: ファイル参照、読み込み状態、画像情報、任意の選択領域
- 画像参照はプロジェクト相対パスまたは管理アセットIDで保持する。
- 対応形式の初期案: PNG / JPEG / WebP。読み込み時にサイズ・形式を検証する。

### 4.2 Image Analyzer
- 分類: AI / Analysis
- 入力: `Image: ImageRef`、`Context: String?`、`Region: Rect?`
- 出力: `Analysis: ImageAnalysis`、`Description: String`
- 設定: モデルID、解析詳細度、言語、Focus、解析実行ボタン
- ImageAnalysisには観測物体、シーン、視覚的動作の手がかり、確信度、推測を含める。
- 静止画像から実際の音、速度、時間変化は断定しない。

### 4.3 Sound Description
- 分類: AI / Description
- 入力: `Analysis: ImageAnalysis`、`UserIntent: String?`
- 出力: `SoundSpec: SoundSpec`、`Prompt: String`
- 設定: 対象音源、カテゴリ、音の強さ、明るさ、粗さ、距離、推奨時間、プロンプト編集
- 解析結果から複数候補を作成可能とする。ユーザーが採用候補を選択する。
- 数値パラメーターは共通の意味表現であり、生成モデルが直接受け取るとは限らない。アダプターでプロンプト等へ変換する。

### 4.4 AI Audio Generator
- 分類: AI / Generator
- 入力: `Prompt: String`、`SoundSpec: SoundSpec?`、`Seed: Integer?`、`DurationSeconds: Float?`
- 出力: `Audio: AudioAssetRef`、`Status: GenerationStatus`
- 設定: モデルID、生成時間、シード、モデル固有オプション、Generate / Cancel、履歴、プレビュー
- Generate時に入力とモデル設定のスナップショットを固定し、ジョブとして送信する。
- 出力は完了・検証済みのAudio Assetのみを公開する。処理中は前回の正常な結果を保持し、古い結果であることを明示する。

### 4.5 AI Speech Generator
- 分類: AI / Generator
- 入力: `Text: String`、`VoiceId: String?`、`Language: String?`
- 出力: `Audio: AudioAssetRef`、`Status: GenerationStatus`
- 設定: TTSモデル、声種、言語、話速などモデル対応設定、Generate / Cancel
- 音声クローンは初期対象外。声種の利用権限とモデル利用条件を確認する。

### 4.6 型と接続
- `ImageRef`、`ImageAnalysis`、`SoundSpec`、`String`、`Rect`、`AudioAssetRef`、`GenerationStatus`を型として定義する。
- 型不一致の接続は禁止し、UIに理由を表示する。
- AI Audio Generatorの出力は、音声アセットを読み込む既存ノードへ接続する。既存DSPがAudio Bufferを要求する場合は明示的なAudio Asset Loader / Decode境界を設ける。
- AIジョブの実行制御とDSPの音声信号接続は別系統で管理する。

## 5. データモデル（例）
```json
{
  "schemaVersion": 1,
  "imageAnalysis": {
    "observations": ["dark clouds", "visible lightning"],
    "inferences": ["possible thunder"],
    "region": null,
    "modelId": "vision-model-id"
  },
  "soundSpec": {
    "category": "Environment",
    "source": "Thunder",
    "action": "Rumbling",
    "intensity": 0.9,
    "brightness": 0.2,
    "roughness": 0.7,
    "distance": "Far",
    "durationSeconds": 4.0,
    "prompt": "Deep rolling thunder with a low-frequency rumble"
  },
  "generation": {
    "modelId": "audio-model-id",
    "modelRevision": "revision-id",
    "seed": 12345,
    "requestedDurationSeconds": 4.0,
    "options": {},
    "resultAssetId": null
  }
}
```
- 上記は説明用サンプルであり、モデルIDや生成結果を実データとして扱わない。
- プロジェクトJSONにはノード構成、アセット参照、設定、履歴メタデータを保存する。大きなPCMデータやモデル重みは埋め込まない。
- 音声アセットにはサンプルレート、チャンネル数、フレーム数、形式、ハッシュを保持する。

## 6. モデルアダプター
共通インターフェース（概念）:
```ts
interface ModelAdapter {
  getCapabilities(): ModelCapabilities;
  validate(request: GenerationRequest): ValidationResult;
  generate(request: GenerationRequest, context: JobContext): Promise<GeneratedAsset>;
  cancel?(jobId: string): Promise<void>;
}
```
- 能力情報: `taskTypes`、対応言語、最小・最大時間、シード対応、サンプルレート、入力形式、GPU要件、オフライン可否。
- Vision / Sound Description / SFX / TTSをタスク種別として区別する。
- モデル名の候補は採用確定ではない。各モデルの現行仕様、重みの配布条件、商用利用可否、推論環境を個別に検証してから登録する。
- 外部APIを追加する場合は送信前の同意とデータ送信先表示を必須にする。

## 7. 実行アーキテクチャ
### React / TypeScript
ノードUI、Inspector、生成ボタン、入力検証、ジョブ進捗、履歴一覧、波形プレビュー、領域選択を担当。

### Rust / Tauri
ジョブキュー、プロセス起動・停止、アセット保存、キャッシュ、イベント配信、パス検証、音声メタデータ検証を担当。

### AI Runtime
独立プロセスで画像解析・音響記述・SFX・TTS推論を実行する。初期実装はローカルプロセスを推奨。プロセス間通信はバージョン付きJSONメッセージ、生成音声はファイル参照で受け渡す。

### ジョブ状態
`Idle → Queued → Running → Validating → Completed`、例外経路として`Failed` / `Cancelled`。
- 進捗率が不明なモデルでは不正確な割合を表示せず段階表示にする。
- キャンセルは要求として扱い、終了確認後に状態を確定する。
- 同一ノードで複数ジョブが競合した場合、結果をジョブIDと入力スナップショットに紐づける。
- アプリ終了・異常終了時は未完了ジョブを復旧可能な状態に整理し、不完全ファイルを完成品として登録しない。

## 8. キャッシュと履歴
- キャッシュキー: 正規化した入力、画像内容ハッシュ・領域、プロンプト、モデルID・リビジョン、設定、シード、実装バージョン等のハッシュ。
- キャッシュは同一条件の再利用候補であり、非決定的モデルの結果一致を保証しない。
- 履歴に生成日時、入力スナップショット、モデル情報、シード、結果アセットID、状態、エラー要約を保持。
- 履歴の再選択と、同条件での再生成を区別する。
- キャッシュ削除時はプロジェクトで参照中のアセットを消去しない。参照管理と容量上限を設ける。

## 9. UI / UX
### ノード本体
- Image Input: サムネイルと領域選択状態
- Image Analyzer: モデル、Focus、Analyze、解析状態
- Sound Description: 候補一覧、採用候補、プロンプト概要
- AI Audio / Speech Generator: モデル、主要入力、Generate / Cancel、状態、再生、波形サムネイル

### Inspector
モデル固有パラメーター、詳細プロンプト、シード、時間、言語、結果履歴、比較、キャッシュ情報、エラー詳細。

### 画像領域選択
画像座標系の矩形（正規化0〜1）を保存。全体選択に戻せること。画像更新時は領域の整合性を検証する。

### 状態表示
入力変更で生成結果が古くなった場合は`Outdated`バッジを表示する。生成中でも既存音声の再生を妨げない。

## 10. エラー・セキュリティ・品質
- 入力: 非対応画像、破損ファイル、過大画像、空プロンプト、不正な時間、モデル未導入を検出。
- 実行: GPUメモリ不足、タイムアウト、モデル起動失敗、キャンセル失敗、出力不正を区別。
- 出力: ファイル存在、デコード可能性、サンプル数、チャンネル、サンプルレート、長さを検証する。
- ファイルパスは許可されたプロジェクト/キャッシュ領域に制限し、外部プロセスへ渡す引数は安全に扱う。
- プロンプトや画像には機密情報が含まれ得るため、ログへの全文出力を既定で避ける。
- 生成音声は権利・品質確認をユーザーが行えるようにし、出所情報を履歴に残す。

## 11. 実装フェーズ
1. **Phase 1: テキスト→効果音**：モデルアダプター、ジョブキュー、生成、アセット化、プレビュー。
2. **Phase 2: 画像解析**：Image Input / Analyzer、領域なしの構造化解析。
3. **Phase 3: 音響記述と接続**：Sound Description、編集、画像→音声の一連フロー。
4. **Phase 4: 運用品質**：履歴、キャッシュ、再生成、エラー、キャンセル、復旧。
5. **Phase 5: 領域選択・複数候補**：画像領域指定、音源候補の選択。
6. **Phase 6: TTS拡張**：AI Speech Generator、言語・声種の対応検出。

## 12. 受け入れ条件
- テキストプロンプトから生成ジョブを実行し、検証済み音声をプレビュー・保存できる。
- 画像から解析結果と音響候補を取得し、ユーザーが編集してから生成できる。
- 生成した音声を既存の音声処理ノードへ接続し、加工・書き出しできる。
- Generate操作なしに入力変更だけで重い生成処理が走らない。
- キャンセル、失敗、モデル未導入、出力不正の状態が明確に表示される。
- プロジェクトを保存・再読み込みしてもノード、設定、アセット参照が復元される。
- モデル非対応の設定がUIで無効化され、実行前に検証される。
- 同一条件の履歴を確認し、以前の生成結果を再利用できる。

## 13. 未決定事項
- 初期採用する画像認識・SFX・TTSモデルと配布ライセンス
- ローカルAI Runtimeの配布方法と対応OS/GPU
- 既存オーディオエンジンのAudio Buffer / Asset参照型との正式な接続契約
- プロジェクトのアセット配置規則とキャッシュ容量上限
- 複数候補生成時のUIとジョブ並列数

## 14. 実装エージェントへの指示
- 既存のノード型、ピン接続、アセット管理、Undo/Redo、保存スキーマを先に調査し、重複実装を避ける。
- Phaseごとにデータ型、UI、バックエンド、テストを分けて実装する。
- モデル固有仕様をUIやノード本体に直接埋め込まず、アダプター層へ集約する。
- モデル未導入でもUIとジョブ状態遷移をテストできるモックアダプターを用意する。
- 受け入れ条件を自動テストと手動確認項目に分解する。


## 15. 画像認識AIモデル候補とおすすめ度

> 評価基準日: 2026年12月13日。以下はK-SFX-Graphの**静止画像から音源・情景・効果音候補を抽出する用途**を想定した設計上の暫定評価であり、統一ベンチマークの実測順位ではない。最新リリース、ライセンス、モデル重みの配布条件、VRAM、商用利用条件は未検証のため、採用前に公式ドキュメントで確認すること。

### 15.1 評価基準
- **★★★★★（最優先）**: 画像の意味理解と音源候補の説明に適し、初期実装の第一候補。
- **★★★★☆（推奨）**: 有力な代替候補、または特定の機能で優位。
- **★★★☆☆（条件付き）**: 軽量性や検出精度など、限定された目的で有用。
- **★★☆☆☆（補助用途）**: 単独で音響記述を作る用途には不向き。
- 評価軸: シーン理解、物体・動作の説明、領域指定、ローカル実行性、統合のしやすさ。数値スコアは測定値ではない。

### 15.2 候補一覧

| モデル / 系列 | 種別 | おすすめ度 | 適した役割 | 主な注意点 |
|---|---|---|---|---|
| **Qwen2.5-VL（3B / 7B等）** | VLM | ★★★★★ | 画像全体の説明、物体と情景の理解、構造化JSONの下書き | モデルサイズごとに推論負荷が異なる。JSONスキーマ検証が必要 |
| **Florence-2** | Vision foundation model | ★★★★★ | キャプション、物体検出、領域指定の補助 | 長い音響的な推論文の生成には別の記述処理を組み合わせる |
| **InternVL 2.5系列** | VLM | ★★★★☆ | 詳細な画像説明、複雑なシーンの解析 | モデルサイズと実行環境の確認が必要 |
| **LLaVA-NeXT系列** | VLM | ★★★★☆ | 汎用画像説明、VLMアダプターの比較対象 | 出力の安定性と構造化品質を評価する |
| **PaliGemma 2** | Vision-language model | ★★★★☆ | 画像説明・検出などタスク特化の構成 | チェックポイントとタスクに応じた運用が必要 |
| **Grounding DINO** | Open-vocabulary detection | ★★★★☆ | 「車」「雷」などテキスト指定対象の領域検出 | シーン全体から音の意味を文章化するモデルではない |
| **YOLO11（検出モデル）** | Object detection | ★★★☆☆ | 既知カテゴリの高速物体検出、領域候補の提示 | カテゴリ外の音源や情景理解は不得意。モデルごとのライセンス確認が重要 |
| **CLIP / OpenCLIP** | Image-text embedding | ★★★☆☆ | 候補ラベルの類似度比較、画像と音響カテゴリの検索 | 自由文の詳細なシーン説明は生成しない |
| **SAM 2** | Segmentation | ★★★☆☆ | ユーザー指定領域の切り出し・マスク生成 | 音源の意味認識は別モデルが必要 |

**おすすめ度は「画像認識モデルとしての一般的な優劣」ではなく、K-SFX-Graphでの担当機能への適合度**。検出・領域分割モデルをVLMと同じ尺度で性能比較しないこと。

### 15.3 推奨構成

**A. 初期実装（最推奨）**
```text
Image Input → Qwen2.5-VL（画像の意味理解）
            → ImageAnalysis（観測・推測を分離）
            → Sound Description（編集可能な音響候補）
            → AI Audio Generator
```
- Qwen2.5-VLの比較的小さい構成から検証し、必要な品質に応じてモデルを切り替える。
- JSON形式の出力を要求しても、必ずスキーマ検証・再試行・手動編集を用意する。

**B. 領域指定を重視する構成**
```text
Image Input → Florence-2 / Grounding DINO（候補領域）
            → ユーザーが領域を選択・修正
            → VLM（選択領域を説明）
            → Sound Description → AI Audio Generator
```
- 領域の意味と音の推測は分離する。検出ボックスだけで音声生成プロンプトを確定しない。

**C. 軽量・補助構成**
```text
Image Input → CLIP / OpenCLIP（候補カテゴリのスコアリング）
            → テンプレート＋ユーザー編集
            → AI Audio Generator
```
- 自由な場面説明が不要な、限定カテゴリの効果音選択に適する。

### 15.4 モデル選択UI
Image AnalyzerのInspectorに次を表示する。
- `Provider / Runtime`、`Model ID`、`Revision`、`Task`（Caption / VQA / Detection / Grounding / Segmentation）
- `Device`（CPU / GPU / Auto）、メモリ目安、導入状態、ライセンス情報への参照
- `Output Mode`（文章 / 構造化データ）、`Language`、`Focus`、`Region`
- 推論テスト、結果プレビュー、モデルの切り替え

モデルアダプターの能力情報には`supportsCaption`、`supportsGrounding`、`supportsDetection`、`supportsSegmentation`、`supportsStructuredOutput`を追加する。非対応機能はUIで無効化する。

### 15.5 採用前の比較テスト
同一の評価画像セットを用意し、少なくとも次を比較する。
1. 単一音源（車、鐘、犬など）を正しく記述できるか。
2. 複数音源（森、街、工場など）から音響候補を分離できるか。
3. 画像にない音や動作を断定しないか。
4. ユーザー指定領域の対象を正しく認識できるか。
5. 構造化データのスキーマ準拠率、推論時間、ピークメモリ、エラー率。
6. 商用配布を含む想定利用形態でライセンス上の問題がないか。

**暫定採用方針**: 画像全体の理解にはQwen2.5-VLを第一候補、領域検出・キャプションにはFlorence-2を第一候補とし、実機テストで最終決定する。音響記述の品質は画像認識単体ではなく、Sound Descriptionを含むエンドツーエンドで評価する。

### 15.6 公式情報の確認先（採用時に要再確認）
- Qwen2.5-VL: https://huggingface.co/collections/Qwen/qwen25-vl
- Florence-2: https://huggingface.co/microsoft/Florence-2-base
- InternVL: https://github.com/OpenGVLab/InternVL
- LLaVA-NeXT: https://github.com/LLaVA-VL/LLaVA-NeXT
- PaliGemma 2: https://ai.google.dev/gemma/docs/paligemma
- Grounding DINO: https://github.com/IDEA-Research/GroundingDINO
- YOLO11: https://docs.ultralytics.com/models/yolo11/
- OpenCLIP: https://github.com/mlfoundations/open_clip
- SAM 2: https://github.com/facebookresearch/sam2

※上記URLは確認先の候補であり、この文書作成時点で最新の掲載内容・利用条件をオンライン照合したものではない。

## 16. 画像認識モデルのライセンス・商用利用条件

> **重要（確認状況）**: 以下は公開されている代表的な配布形態についての**暫定的な調査メモ**であり、2026年12月時点の公式ページをリアルタイム照合した確定情報ではない。モデルの**コード、重み、学習済みチェックポイント、依存ライブラリ、学習データ、APIサービス**には異なる条件が適用され得る。商用アプリへの組み込み・再配布を確定する前に、**実際に使用するリポジトリ・モデルID・リビジョンのLICENSE、モデルカード、利用規約**を必ず確認する。以下は法的助言ではない。

### 16.1 モデル別ライセンス比較（暫定・公式原文未照合）

| モデル | 代表的なライセンス・配布条件 | 商用利用の暫定判断 | 配布時の注意事項・要確認事項 |
|---|---|---|---|
| **Qwen2.5-VL** | 代表的な公開チェックポイントは **Apache License 2.0** とされる。サイズ・派生版ごとにモデルカード確認 | **原則可能（条件付き）** | ライセンス・著作権表示、NOTICEがあれば保持。選んだ重みの条件を再確認 |
| **Florence-2** | Microsoft公開の代表的なbase/largeモデルは **MIT License** として案内される | **原則可能（条件付き）** | 著作権・ライセンス表示を同梱。利用するチェックポイントのモデルカードを確認 |
| **InternVL 2.5** | コードと重みで条件が異なり得る。公開チェックポイントには**独自のモデルライセンス・利用条件**が付く場合がある | **要個別確認** | 「コードがオープンソース＝重みの商用再配布可」と判断しない。対象モデルのLICENSEと使用制限を確認 |
| **LLaVA-NeXT** | リポジトリのコードとモデル重みは別条件。**Llama系ベースモデルのコミュニティライセンス等**が適用される構成がある | **要個別確認** | ベースLLM、画像エンコーダー、追加学習重みの各条件を確認。Llama系では名称表示・利用規約等の義務に注意 |
| **PaliGemma 2** | **Gemma Terms of Use** 等のモデル利用条件が適用される | **条件付きで可能な場合がある** | Apache/MIT型ではない。再配布時の利用条件、禁止用途、通知・利用規約への対応を確認 |
| **Grounding DINO** | 公式コードは **Apache License 2.0** として公開される構成が知られる | **原則可能（条件付き）** | 重みの配布条件、第三者コンポーネント・依存ライブラリを別途確認 |
| **YOLO11（Ultralytics）** | **AGPL-3.0 または商用エンタープライズライセンス**が案内される | **商用組み込みは要注意** | クローズドソース製品への統合・提供形態によってAGPL義務が問題となり得る。必要に応じ商用ライセンスを検討 |
| **CLIP / OpenCLIP** | **OpenAI CLIPはMIT**、**OpenCLIPのコードもMIT**として公開される代表例がある | **原則可能（条件付き）** | 重み・データセット・個別チェックポイントの条件はコードと別に確認 |
| **SAM 2** | Metaの公式コード・代表的なチェックポイントは **Apache License 2.0** として公開される | **原則可能（条件付き）** | 利用する重み・追加コンポーネントのライセンス、表示義務を確認 |

※「原則可能」は**一般的なライセンスの許諾範囲に基づく暫定判断**であり、選択したモデル一式についての商用利用許可を保証しない。商用利用には社内使用、SaaS提供、モデル重みの同梱、オンデマンドダウンロードなど複数の形態があり、条件が変わる。

### 16.2 ライセンス種別ごとの実装上の扱い

- **Apache-2.0**: 一般に商用利用・改変・再配布が可能。ライセンス文、必要な著作権表示、NOTICE、変更箇所の表示など適用条件を守る。商標の使用許可とは別。
- **MIT**: 一般に商用利用・改変・再配布が可能。著作権表示とライセンス文を保持する。
- **AGPL-3.0**: ネットワーク経由の提供も含むソースコード提供義務が問題となり得る。K-SFX-Graphが独自ライセンスのデスクトップ製品である場合、採用前に法務確認または適切な商用ライセンスの取得を推奨。
- **Gemma / Llama等の独自モデル利用条件**: 商用利用が可能な場合でも、禁止用途、再配布条件、表示義務、利用規模に関する条項などを個別確認する。
- **派生モデル**: ベースモデルの条件が引き継がれる場合がある。モデルカードのライセンス欄だけでなく依存関係を確認する。

### 16.3 K-SFX-Graphでの推奨採用方針

1. **初期の画像説明モデル**: Qwen2.5-VLの採用対象チェックポイントを特定し、Apache-2.0等の表示と再配布条件を確認する。
2. **領域検出・キャプション**: Florence-2を優先検証し、MIT条件と配布物を記録する。
3. **領域検出の追加候補**: Grounding DINO / SAM 2を評価し、コードと重みの条件をそれぞれ確認する。
4. **YOLO11**: クローズドソース商用製品へ統合する場合は、AGPL適合性またはエンタープライズ契約を先に判断する。
5. **InternVL / LLaVA-NeXT / PaliGemma 2**: ベースモデル・派生重みの利用条件が確認できるまで「商用配布可」と表示しない。
6. **CLIP / OpenCLIP**: 軽量なカテゴリ検索用途として候補に残し、選んだチェックポイントの利用条件を確認する。

### 16.4 モデル登録時に保存するライセンスメタデータ

```json
{
  "modelId": "example-model-id",
  "revision": "pinned-revision",
  "repositoryUrl": "https://example.invalid/model",
  "codeLicense": "UNVERIFIED",
  "weightsLicense": "UNVERIFIED",
  "commercialUseStatus": "NeedsReview",
  "redistributionStatus": "NeedsReview",
  "licenseTextPath": null,
  "noticePath": null,
  "verifiedAt": null,
  "verifiedBy": null,
  "evidenceUrls": []
}
```

- `commercialUseStatus`: `Allowed` / `Conditional` / `Prohibited` / `NeedsReview`。
- `redistributionStatus`: 同じ区分を使用する。**利用可能と再配布可能を分けて管理**する。
- `NeedsReview`のモデルは商用配布パッケージへの同梱を既定で禁止し、検証記録が揃った場合のみ許可する。
- モデル変更・リビジョン更新・依存ライブラリ更新時はライセンス再確認を要求する。
- Inspectorにライセンス名、商用利用判定、再配布判定、公式情報へのリンク、最終確認日を表示する。

### 16.5 リリース前チェックリスト

- [ ] モデルID・チェックポイント・コミット/リビジョンを固定した
- [ ] **コードと重みの両方**のライセンス原文を確認した
- [ ] ベースモデル、トークナイザー、画像エンコーダー、依存ライブラリの条件を確認した
- [ ] 商用**利用**とアプリへの**再配布**を別々に判定した
- [ ] 必要な著作権表示、ライセンス文、NOTICE、変更表示を同梱した
- [ ] APIを使う場合、利用規約・画像送信条件・料金を確認した
- [ ] 出力画像解析結果と生成音声の権利・禁止用途・ユーザー向け注意書きを確認した
- [ ] ライセンス確認の担当者・日付・根拠URLを記録した

### 16.6 公式の確認先

モデルの個別ページは**15.6節**を参照。ライセンス原文と一般条件の参照先:
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- MIT License（SPDX）: https://spdx.org/licenses/MIT.html
- GNU AGPL v3: https://www.gnu.org/licenses/agpl-3.0.html
- Gemma利用条件: https://ai.google.dev/gemma/terms
- Llamaライセンス関連: https://www.llama.com/llama3/license/
- Ultralyticsライセンス: https://www.ultralytics.com/license

**採用判断の必須手順**: 上記の一般的な説明ではなく、実際に組み込むモデルの配布元に記載された**その版の利用条件**を確認すること。

## 17. 公式ライセンス確認の運用仕様・詳細チェックリスト

### 17.1 確認状況と情報の信頼度

**本改訂時点の確認状況**: 公式サイトの最新のライセンス本文・モデルカードをネットワーク経由で直接取得できていない。したがって第16章のライセンス種別は**過去の公開情報に基づく暫定情報**であり、各モデルの現在の正式な許諾条件を確認済みとは扱わない。**全候補の`verificationStatus`は`Unverified`**。この章のリンクは、正式確認時にアクセスする一次資料の候補を示すものであり、アクセス・検証済みの証跡ではない。

| モデル | 公式の一次確認先 | 現時点の検証状態 | 特に確認する対象 |
|---|---|---|---|
| Qwen2.5-VL | https://huggingface.co/collections/Qwen/qwen25-vl | **未検証** | 採用する3B/7B等の個別モデルカード、LICENSE、NOTICE、重みの配布条件 |
| Florence-2 | https://huggingface.co/microsoft/Florence-2-base | **未検証** | base/large等の個別チェックポイントのlicenseメタデータとLICENSE |
| InternVL 2.5 | https://github.com/OpenGVLab/InternVL | **未検証** | コード・モデル重み・ベースLLMのライセンスの相違 |
| LLaVA-NeXT | https://github.com/LLaVA-VL/LLaVA-NeXT | **未検証** | LLaVAコード、ベースLLM、vision tower、派生重みの条件 |
| PaliGemma 2 | https://ai.google.dev/gemma/docs/paligemma | **未検証** | Gemma Terms of Use、禁止用途、配布時の条件、モデルカード |
| Grounding DINO | https://github.com/IDEA-Research/GroundingDINO | **未検証** | コードのLICENSE、配布重み、依存モデル |
| YOLO11 | https://www.ultralytics.com/license | **未検証** | AGPL-3.0とEnterpriseの適用範囲、製品統合形態 |
| CLIP / OpenCLIP | https://github.com/openai/CLIP / https://github.com/mlfoundations/open_clip | **未検証** | コードと採用する重み・データセットの別ライセンス |
| SAM 2 | https://github.com/facebookresearch/sam2 | **未検証** | コード・モデル重み・依存コンポーネントの条件 |

**確認時の証拠要件**: 各URLにアクセスしただけでは確認完了としない。採用する正確なモデルID・リビジョンを特定し、該当するライセンス本文、モデルカード、NOTICE、関連規約の版と取得日を記録する。規約の解釈が必要な場合は法務判断を記録する。

### 17.2 詳細ライセンス確認チェックリスト

#### A. モデルの同定と証跡
- [ ] モデルの正式名称、配布者、公式リポジトリURLを記録した。
- [ ] 採用するモデルID、サイズ、バリアント、チェックポイント、コミットSHAまたは固定リビジョンを記録した。
- [ ] 公式のLICENSE、モデルカード、NOTICE、追加利用規約を取得し、参照URL・確認日・文書の版を記録した。
- [ ] 第三者の再配布版ではなく、公式の配布元と一致することを確認した。
- [ ] 複数のライセンス表記に矛盾がないか確認し、矛盾時は`NeedsLegalReview`にした。
- [ ] 利用条件の原文または確認可能なスナップショットを社内証跡として保管した。

#### B. コンポーネント別ライセンス
- [ ] 推論コード、モデル重み、設定ファイルのライセンスをそれぞれ確認した。
- [ ] ベースLLM、vision encoder、tokenizer、adapter/LoRA、前処理・後処理ライブラリを列挙した。
- [ ] 依存パッケージ、ネイティブライブラリ、ランタイム、GPUライブラリのライセンスを確認した。
- [ ] 派生モデルの場合、元モデルの条件が引き継がれるか確認した。
- [ ] データセットに由来する利用制約・追加通知の有無を確認した（モデルライセンスとは区別）。

#### C. 商用利用と配布形態
- [ ] 商用アプリ内での推論実行が許可されるか確認した。
- [ ] モデル重みのアプリへの**同梱**が許可されるか確認した。
- [ ] アプリ初回起動時にモデルを**ダウンロード**する方式の条件を確認した。
- [ ] ユーザーが別途モデルを導入する方式の責任分界を確認した。
- [ ] クラウド/SaaS/外部APIとして提供する場合の条件を確認した。
- [ ] 有償販売、法人利用、顧客への再配布、アップデート配信が条件内か確認した。
- [ ] 利用者数・売上・月間アクティブユーザー等の閾値条件があるか確認した。
- [ ] 改変・量子化・形式変換した重みを配布できるか確認した。
- [ ] 生成した説明文・検出結果の商用利用に追加制限があるか確認した。

#### D. 表示・ソース公開などの義務
- [ ] 著作権表示とライセンス全文の同梱要否を確認した。
- [ ] NOTICE、変更箇所の明示、帰属表示の要否を確認した。
- [ ] UI、About、Third-party Licenses、配布パッケージのどこに表示するか決定した。
- [ ] コピーレフト義務の有無と、結合・配布・ネットワーク提供への影響を確認した。
- [ ] ソースコード提供、対応ソースの入手方法、利用者への案内が必要か確認した。
- [ ] 商標・モデル名の表示に関する別条件を確認した。
- [ ] 利用規約や禁止用途ポリシーのユーザーへの伝達が必要か確認した。

#### E. 安全性・プライバシー・外部サービス
- [ ] 画像、プロンプト、解析結果を外部送信するか、送信先と保存期間を確認した。
- [ ] 外部API利用時の規約、データの学習利用、料金、地域制限を確認した。
- [ ] 画像に人物や機密情報が含まれる場合のユーザーへの通知を定義した。
- [ ] 禁止用途・安全利用ポリシーとK-SFX-Graphの想定用途の適合性を確認した。
- [ ] 生成結果の権利保証がない場合、その点をUI/ドキュメントに明示した。

#### F. リリースゲート・継続監査
- [ ] 担当者、確認日、根拠URL、採用可否、未解決事項を記録した。
- [ ] `commercialUseStatus`と`redistributionStatus`を独立に判定した。
- [ ] `Unverified`または`NeedsLegalReview`のモデルを製品同梱対象から除外した。
- [ ] 必要な商用ライセンス契約書・購入証跡・適用範囲を確認した。
- [ ] ライセンス表示物を配布物に含めたことをビルド成果物で検査した。
- [ ] モデルや依存関係の更新時に差分と条件変更を再確認する仕組みを用意した。
- [ ] リリース前にライセンス台帳と実際の配布ファイルを照合した。

### 17.3 判定ルール（実装要件）

- `verificationStatus`: `Unverified` / `InReview` / `Verified` / `NeedsLegalReview`。
- `commercialUseStatus`: `Allowed` / `Conditional` / `Prohibited` / `NeedsReview`。
- `redistributionStatus`: `Allowed` / `Conditional` / `Prohibited` / `NeedsReview`。
- **製品同梱許可条件**: `verificationStatus == Verified` かつ `redistributionStatus in {Allowed, Conditional}`。`Conditional`の場合はすべての必須条件が満たされたことを記録する。
- **商用実行許可条件**: `verificationStatus == Verified` かつ `commercialUseStatus in {Allowed, Conditional}`。`Conditional`の場合は該当条件を確認する。
- `NeedsLegalReview`は自動承認不可。法務・権利担当によるレビュー記録が必要。
- 公式条件が変更された場合、以前の判定をそのまま流用しない。

### 17.4 推奨ライセンス台帳JSON

```json
{
  "modelId": "example-model-id",
  "revision": "fixed-commit-or-revision",
  "publisher": "example-publisher",
  "sourceRepository": "https://example.invalid/model",
  "verificationStatus": "Unverified",
  "commercialUseStatus": "NeedsReview",
  "redistributionStatus": "NeedsReview",
  "deploymentModesReviewed": [],
  "components": [
    {
      "name": "model-weights",
      "version": "fixed-revision",
      "licenseId": "UNVERIFIED",
      "licenseUrl": null
    }
  ],
  "obligations": {
    "includeLicenseText": null,
    "includeNotice": null,
    "attributionRequired": null,
    "sourceDisclosureRequired": null,
    "additionalTerms": []
  },
  "evidence": [],
  "verifiedAt": null,
  "verifiedBy": null,
  "legalReviewId": null,
  "unresolvedIssues": ["Verify official license and weights redistribution terms"]
}
```

- `null`は未確認を意味する。`false`と混同しない。
- ライセンス台帳はアプリのモデルカタログと紐づけるが、ユーザーの個人設定と独立に管理する。
- 配布ビルドでは、同梱する全モデルと依存コンポーネントのライセンス台帳を検証し、必須項目が未確認ならビルドを失敗させる。

### 17.5 正式確認後に第16章を更新する手順

1. 公式の個別モデルカードから**正確なモデルID・リビジョン**を選定する。
2. LICENSE、NOTICE、追加利用規約を取得して、コードと重みを別々に確認する。
3. 商用実行、再配布、改変、SaaS、初回ダウンロードの可否をそれぞれ判定する。
4. 第16.1節の暫定表を「確認済みライセンスID」「確認日」「証跡URL」「商用利用」「再配布」「義務」の列を持つ確定台帳に更新する。
5. 不明点は`NeedsLegalReview`として保留し、許可を推定しない。
6. 受け入れテストに、ライセンス未確認モデルの同梱拒否と必要なNOTICE同梱の確認を追加する。

## 18. モデル別公式ライセンス確認台帳・記入テンプレート

### 18.1 目的・記入ルール

本章は第16章の暫定比較表と第17章のチェックリストを、**モデル単位で検証可能な記録**へ変換するための運用台帳である。

- **確認状況（2026-12-13）**: 公式サイトの最新ライセンス本文を直接取得・照合していない。以下のURLは**確認対象の公式配布元・公式プロジェクトの候補**であり、記載しただけでは確認済みにならない。
- **確認日**は実際にライセンス原文を読んだ日とし、文書更新日と区別する。未確認は `未記入` とする。
- **根拠**は個別モデルカードのライセンス欄、LICENSE、NOTICE、利用規約の具体的なURL・リビジョン・該当条項を記録する。プロジェクトのトップページだけでは不十分。
- モデル系列名だけで許諾判定を確定せず、**モデルID・チェックポイント・リビジョン**ごとに1件の記録を作る。
- `未確認` と `禁止` は異なる。いずれも製品への自動同梱は認めない。

### 18.2 対象モデル一覧（公式確認先）

| 管理ID | モデル系列 | 公式確認先URL | 確認する主な文書 | 確認日 | 証拠の記録状態 |
|---|---|---|---|---|---|
| VISION-01 | Qwen2.5-VL | https://huggingface.co/collections/Qwen/qwen25-vl | 個別3B/7B等のモデルカード・LICENSE・NOTICE | 未記入 | 未確認 |
| VISION-02 | Florence-2 | https://huggingface.co/microsoft/Florence-2-base | 採用するbase/largeモデルカード・LICENSE | 未記入 | 未確認 |
| VISION-03 | InternVL 2.5 | https://github.com/OpenGVLab/InternVL | 対象重みのモデルカード・LICENSE・ベースモデル条件 | 未記入 | 未確認 |
| VISION-04 | LLaVA-NeXT | https://github.com/LLaVA-VL/LLaVA-NeXT | コードLICENSE・採用重み・ベースLLM・vision towerの規約 | 未記入 | 未確認 |
| VISION-05 | PaliGemma 2 | https://ai.google.dev/gemma/docs/paligemma | モデルカード・Gemma Terms of Use・禁止用途ポリシー | 未記入 | 未確認 |
| VISION-06 | Grounding DINO | https://github.com/IDEA-Research/GroundingDINO | LICENSE・公式チェックポイントの配布条件 | 未記入 | 未確認 |
| VISION-07 | YOLO11 | https://www.ultralytics.com/license | AGPL/Enterprise条件・対象モデルの配布条件 | 未記入 | 未確認 |
| VISION-08 | CLIP / OpenCLIP | https://github.com/openai/CLIP / https://github.com/mlfoundations/open_clip | 両プロジェクトのLICENSE・選択する重みのモデルカード | 未記入 | 未確認 |
| VISION-09 | SAM 2 | https://github.com/facebookresearch/sam2 | LICENSE・チェックポイント・依存ライブラリ | 未記入 | 未確認 |

> **注意**: CLIPとOpenCLIPは別プロジェクトなので、採用する場合は `VISION-08-CLIP` と `VISION-08-OPENCLIP` に分割する。同じ系列でも複数サイズ・派生版を使う場合はそれぞれ台帳を分ける。

### 18.3 共通のモデル別記入テンプレート

下記を**モデルID・リビジョンごとに複製**して記入する。判定を裏付ける根拠がない欄を「可」にしない。

```markdown
#### [管理ID] [モデル名・バージョン]

##### 基本情報・証跡
- モデル正式名称:
- モデルID / サイズ / バリアント:
- 提供者 / 権利者:
- 公式リポジトリURL:
- 個別モデルカードURL:
- 採用チェックポイントURL:
- 固定リビジョン / commit SHA:
- ライセンス確認日（YYYY-MM-DD）: 未記入
- 確認者: 未記入
- 確認状態: Unverified

##### ライセンス原文
- 推論コードのライセンス名 / SPDX ID: 未確認
- コードLICENSEの公式URL: 未記入
- 重みのライセンス名 / 条件: 未確認
- 重みLICENSEまたはモデルカードの公式URL: 未記入
- NOTICEの公式URL / 要否: 未確認
- 追加利用規約の公式URL: 未記入
- 原文の版・取得日・ハッシュ / 保存先: 未記入
- 根拠となる条項・節番号 / 短い要約: 未記入

##### 利用・配布の判定（各項目に根拠URLと条項を記録）
- 商用アプリ内での推論: NeedsReview / 根拠:
- モデル重みのアプリ同梱: NeedsReview / 根拠:
- 初回起動時の重みダウンロード: NeedsReview / 根拠:
- ユーザーによる別途導入: NeedsReview / 根拠:
- SaaS / API提供: NeedsReview / 根拠:
- 改変・量子化・形式変換とその配布: NeedsReview / 根拠:
- 生成結果の商用利用: NeedsReview / 根拠:
- 利用規模 / 地域 / 禁止用途の制限: 未確認 / 根拠:

##### 義務・依存関係
- 著作権表示 / LICENSE同梱: 未確認
- NOTICE / 帰属表示 / 変更表示: 未確認
- ソースコード公開 / ソース提供義務: 未確認
- 商標 / モデル名表示条件: 未確認
- ベースLLM / 画像エンコーダー / トークナイザー: 未確認
- ランタイム / ネイティブ依存関係: 未確認
- 学習データ由来の追加条件: 未確認
- 必須対応と実装箇所（About / Third-party Licenses等）: 未記入

##### 審査・リリース判定
- commercialUseStatus: NeedsReview
- redistributionStatus: NeedsReview
- verificationStatus: Unverified
- 未解決事項: 未記入
- 法務レビュー要否 / 担当 / 記録ID: 未記入
- 審査完了日: 未記入
- 最終判定（採用 / 条件付き採用 / 不採用 / 保留）: 保留
- 再確認トリガー（モデル更新 / 規約変更 / 配布形態変更）: 未記入
```

### 18.4 モデルごとの記入シート（初期状態）

以下の各シートは上記テンプレートを使用し、**確認すべき固有事項**を指定する。記載済みURLは調査入口であり、確認日・根拠条項・許諾判定はすべて未記入・未確認とする。

#### VISION-01 Qwen2.5-VL
- **公式URL**: https://huggingface.co/collections/Qwen/qwen25-vl
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: 3B・7B等のモデルカードごとのライセンス、重みの再配布、NOTICE、派生版との差異。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-02 Florence-2
- **公式URL**: https://huggingface.co/microsoft/Florence-2-base
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: base・largeと派生版の差、モデルカードのlicense欄、LICENSE同梱義務、重みの条件。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-03 InternVL 2.5
- **公式URL**: https://github.com/OpenGVLab/InternVL
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: コードと重みの別条件、ベースLLMの利用規約、モデルサイズ別の再配布条件。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-04 LLaVA-NeXT
- **公式URL**: https://github.com/LLaVA-VL/LLaVA-NeXT
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: ベースLLM（Llama系等）、vision tower、追加学習重み、配布形態による義務。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-05 PaliGemma 2
- **公式URL**: https://ai.google.dev/gemma/docs/paligemma
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: Gemma利用規約の該当版、禁止用途、配布先ユーザーへの条件伝達、生成結果の条件。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-06 Grounding DINO
- **公式URL**: https://github.com/IDEA-Research/GroundingDINO
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: コードLICENSE、公式重みの配布元、依存モデル、必要なNOTICE。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-07 YOLO11
- **公式URL**: https://www.ultralytics.com/license
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: AGPL-3.0の義務、Enterprise契約の対象範囲、閉源デスクトップ配布とネットワーク提供の差。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-08 CLIP / OpenCLIP
- **公式URL**: https://github.com/openai/CLIP ; https://github.com/mlfoundations/open_clip
- **対象モデルID / リビジョン**: 未選定（採用時に2件へ分割）
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: コードLICENSEと個別重みの別条件、配布元、データセット由来の制約。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

#### VISION-09 SAM 2
- **公式URL**: https://github.com/facebookresearch/sam2
- **対象モデルID / リビジョン**: 未選定
- **確認日 / 確認者**: 未記入 / 未記入
- **根拠URL / 条項**: 未記入 / 未記入
- **重点確認**: 公式コード・重みのLICENSE、チェックポイントごとの差、追加依存物とNOTICE。
- **商用利用 / 再配布 / 最終判定**: NeedsReview / NeedsReview / 保留

### 18.5 確認記録の品質基準と受け入れ条件

- [ ] 対象モデルごとに**モデルID・固定リビジョン**を選定した。
- [ ] **確認日、確認者、公式URL、原文の版、根拠条項**がすべて記録されている。
- [ ] コード・重み・ベースモデル・依存関係について、別々にライセンスを確認した。
- [ ] 商用利用、同梱、ダウンロード、SaaS、改変再配布を別々に判定した。
- [ ] `Allowed` / `Conditional` の各判定には、対応する**根拠URLと条項**がある。
- [ ] `Conditional`には必要な表示・契約・ソース提供等の対応方法と完了証跡がある。
- [ ] 根拠が不足するモデルは`Unverified`または`NeedsLegalReview`のまま保留する。
- [ ] 配布ビルドに含まれるモデルの一覧と、承認済み台帳が一致する。
- [ ] 更新・モデル差し替え時に以前の承認を無条件で引き継がない。

**実装エージェントへの補足**: 本章のシートは初期データであり、ライセンスの承認結果ではない。`確認日 = 未記入`のまま`Verified`へ遷移させてはならない。公式資料の取得機能を実装する場合でも、ライセンスの法的解釈を自動確定しないこと。

## 19. 画像認識からAI効果音（SE）生成までの実行フロー詳細仕様

### 19.1 目的と基本方針

静止画像を読み込み、視覚的な事実を解析して**音が出そうな対象と音響イベントの候補**を提案し、ユーザーの確認後にAIでSEを生成する。画像から実際の音が復元されるわけではなく、**画像を根拠にした創作的な音の提案**であることをUIで明示する。

- **画像認識**: シーン理解（VLM）、物体検出、任意の領域指定・セグメンテーションを組み合わせる。
- **音響設計**: 観測事実と推測を分離し、編集可能な`SoundSpec`と生成プロンプトに変換する。
- **SE生成**: 選択された音声生成モデルの能力に合わせて入力を検証・変換し、明示的なGenerate操作で非同期生成する。
- **既存グラフ連携**: 生成済み音声を`AudioAssetRef`として確定し、既存の音声処理ノードへ渡す。
- **モデルライセンス**: 第16〜18章のライセンス台帳に基づき、実行・配布形態に応じた使用可否を確認する。未確認モデルを製品に自動同梱しない。

### 19.2 エンドツーエンドのフロー

```text
[1 画像入力]
  Image Input (ファイル / プロジェクトアセット)
      ↓ 画像検証・正規化・ハッシュ計算
[2 認識対象の指定]
  画像全体 / 矩形領域 / 物体候補から選択
      ↓
[3 画像認識]
  Image Analyzer (VLM)
      ├─ 任意: Florence-2 / Grounding DINO → 検出ボックス
      └─ 任意: SAM 2 → 領域マスク
      ↓
  ImageAnalysis {observations, inferences, objects, scene, regions}
      ↓ スキーマ検証・結果プレビュー
[4 SE候補抽出]
  Sound Description
      ↓ 複数のSoundCandidate (音源・動作・質感・距離・長さ)
[5 ユーザー確認]
  候補を選択 / 修正 / プロンプト編集 / Duration・Seed設定
      ↓ Generate (明示操作)
[6 AI SE生成]
  AI Audio Generator → Rust Job Queue → AI Runtime (モデルアダプター)
      ↓ 非同期推論・キャンセル・エラー処理
[7 出力検証とアセット化]
  一時音声 → デコード検証 → Audio Asset登録 → キャッシュ・履歴
      ↓ AudioAssetRef
[8 音声編集・出力]
  Audio Asset Loader → Modifier / Filter / Effect → Mixer / Bus → Output
      ↓ プレビュー / WAV等へ書き出し
```

### 19.3 画像認識方式の選択

| 方式 | 入力 | 出力 | 採用する場面 | 留意点 |
|---|---|---|---|---|
| **VLMによるシーン理解** | 画像全体・任意のCrop・Focus | 文章、観測事実、推測、音源候補 | 初期実装の基本方式 | 見えていない音や動作を断定させない |
| **物体検出** | 画像、任意の対象語 | ラベル、矩形、スコア | 複数物体から対象を選ぶ | 検出スコアは音の確からしさではない |
| **領域分割** | 画像、クリック/矩形等 | マスク | 複雑な形の音源を指定 | マスク単独では意味や音を推定できない |
| **画像テキスト類似度** | 画像、音源カテゴリ候補 | カテゴリ別スコア | 定義済みSEカテゴリへの分類 | 自由な説明文を生成しない |

**推奨初期構成**: `Image Input → Image Analyzer（VLM）→ Sound Description → AI Audio Generator`。物体検出と領域分割は追加アダプターとして段階的に導入する。具体的なモデル候補は第15章、ライセンス確認は第16〜18章を参照する。

### 19.4 各ステップの入出力・処理要件

#### Step 1: 画像読み込み・前処理
1. 画像アセットIDまたは許可されたファイルパスから読み込む。
2. MIME/実データ形式、破損、最大画素数、読み込み可能性を検証する。
3. EXIF回転を反映し、認識用の画像サイズへ縮小する。元画像と変換画像の座標対応を保持する。
4. 元画像の内容ハッシュ、幅・高さ、変換条件を記録する。
5. 画像の読み込みに失敗した場合は以降の処理を開始しない。

#### Step 2: 対象領域・Focus指定
1. 画像全体、矩形Crop、検出物体、任意のマスクから解析対象を選択する。
2. 矩形は`x,y,width,height`を正規化座標`0..1`で保存し、幅・高さが正で画像内に収まることを検証する。
3. ユーザーが`Focus`（例: 「画面中央の車のエンジン音」）を入力できる。
4. 領域指定がなければ画像全体を使用する。領域指定が無効ならエラーを表示する。

#### Step 3: Image Analyzerによる解析
1. `ImageRef`、選択領域、`Focus`、言語、モデルIDをスナップショット化する。
2. モデルアダプターへ画像と指示を渡し、観測可能な物体・場面・動作の手掛かりを抽出する。
3. 出力を`ImageAnalysis`へ正規化し、**observations（画像から確認できる内容）**と**inferences（音・動作の推測）**を区別する。
4. JSONスキーマを検証し、不正なら限定回数で再試行する。失敗時は編集可能なエラー状態とする。
5. モデル固有のconfidenceは校正されていない場合があるため、異なるモデル間で直接比較しない。

#### Step 4: Sound DescriptionによるSE候補生成
1. `ImageAnalysis`とユーザー意図から`SoundCandidate[]`を作成する。
2. 各候補は`source`、`action`、`category`、`characteristics`、`durationSeconds`、`prompt`、`evidence`を保持する。
3. 複数音源がある場合は**音源ごとに候補を分離**する。例: 森の画像 → 風、葉擦れ、鳥。
4. `evidence`には観測事実またはユーザー指示を参照させ、画像にない音は「推測」として示す。
5. `SoundSpec`の数値パラメーターは共通の意味表現であり、生成モデルが非対応ならプロンプトへ変換する。

#### Step 5: ユーザー確認・生成設定
1. 候補一覧から1件を選択する。複数候補の同時生成は別ジョブとして扱う。
2. プロンプト、音源、音の質感、距離、生成時間、Seedを編集できる。
3. Generate前にモデルの対応時間・入力形式・ライセンス状態・実行環境を検証する。
4. 入力変更だけでは生成しない。変更後は既存結果に`Outdated`を表示する。

#### Step 6: AI Audio Generatorの非同期生成
1. ReactからTauriコマンドへ`GenerationRequest`を送信する。
2. Rustが`jobId`を採番し、入力スナップショットとモデルバージョンを固定する。
3. ジョブキューに登録し、モデルアダプターを介して独立したAI Runtimeへ送る。
4. `Queued → Running → Validating → Completed`、失敗時は`Failed`、キャンセル完了時は`Cancelled`とする。
5. ジョブ状態をイベント配信する。進捗率が取得できない場合は段階のみ表示する。
6. キャンセル・タイムアウト・GPUメモリ不足・モデル未導入を別々のエラーとして扱う。
7. 同一ノードで古いジョブが後から完了しても、現在の入力に対する結果として上書きしない。

#### Step 7: 音声検証・保存
1. AI Runtimeは一時ファイルを返す。未完成ファイルを直接公開しない。
2. Rustがデコード可能性、サンプルレート、チャンネル数、フレーム数、長さ、サイズを検証する。
3. 必要に応じて既存エンジン対応形式へ変換し、アセットIDを発行する。
4. 生成条件、画像ハッシュ、プロンプト、Seed、モデルID・リビジョン、日時を履歴に保存する。
5. キャッシュは入力・モデル・設定のハッシュで参照する。非決定的生成の完全再現は保証しない。

#### Step 8: 通常の音声グラフへの接続
1. `AudioAssetRef`を既存のAudio Asset Loader / Decode境界で音声バッファへ変換する。
2. Modifier、Filter、Effect、Mixer/Bus等で加工する。
3. プレビュー、WAV等への書き出しを可能にする。
4. AI推論処理をリアルタイムオーディオスレッドで実行しない。

### 19.5 データ契約（提案）

```ts
type ImageAnalysis = {
  imageAssetId: string;
  region?: { x: number; y: number; width: number; height: number };
  observations: string[];
  inferences: string[];
  objects: Array<{ id: string; label: string; box?: [number, number, number, number] }>;
  scene?: string;
  modelId: string;
  modelRevision: string;
};

type SoundCandidate = {
  id: string;
  source: string;
  action?: string;
  category: string;
  characteristics: { intensity?: number; brightness?: number; roughness?: number; distance?: string };
  durationSeconds?: number;
  prompt: string;
  evidence: Array<{ kind: 'observation' | 'inference' | 'user'; text: string }>;
};

type GenerationRequest = {
  nodeId: string;
  modelId: string;
  modelRevision: string;
  prompt: string;
  durationSeconds: number;
  seed?: number;
  options: Record<string, unknown>;
  sourceImageHash?: string;
  sourceCandidateId?: string;
};
```

- `ImageAnalysis`、`SoundCandidate`、`GenerationRequest`は**提案型**。既存のK-SFX-Graphの型・JSONスキーマに合わせて正式化する。
- `ImageAnalysis`の`objects.box`は`[x,y,width,height]`の正規化座標とする。
- `SoundCandidate`の`evidence`は画像の観測とAI推測の混同を避けるために保持する。
- AI Audio Generatorへ渡すプロンプトは、ユーザーが確定した最終版を使用する。

### 19.6 UI操作フロー

1. **画像をドロップ**: Image Inputにサムネイルを表示。
2. **領域を選択**（任意）: 画像上で矩形選択、または検出候補から選択。
3. **Analyzeを押す**: 解析状態を表示し、認識した物体・情景を一覧化。
4. **SE候補を確認**: 「車のエンジン」「タイヤの走行音」など複数候補を表示。
5. **候補を編集**: Inspectorでプロンプト・Duration・質感・距離を調整。
6. **Generateを押す**: ジョブ進捗を表示し、キャンセル可能にする。
7. **プレビュー**: 波形、再生、生成履歴を表示。必要なら再生成。
8. **グラフで加工**: 下流の音声処理ノードへ接続し、出力。

### 19.7 具体例

**入力画像**: 雷と暗い雲が写った静止画像。

```json
{
  "observations": ["dark clouds", "visible lightning"],
  "inferences": ["thunder may be associated with the scene"],
  "soundCandidates": [
    {
      "id": "thunder-01",
      "source": "Thunder",
      "category": "Environment",
      "prompt": "Deep rolling thunder with a low-frequency rumble",
      "durationSeconds": 4.0,
      "evidence": [{ "kind": "inference", "text": "Thunder is plausible but not audible in a still image" }]
    }
  ]
}
```

**生成結果**: モデルが生成したSEを検証後、`AudioAssetRef`として登録する。画像から音を復元したものではなく、画像を参考に生成した音である。

### 19.8 実装段階と受け入れテスト

| 段階 | 実装対象 | 受け入れ条件 |
|---|---|---|
| A | Image Input + VLM解析 | 画像を読み込み、観測と推測を区別した解析結果を表示できる |
| B | Sound Description | 解析結果から編集可能なSE候補を1件以上生成できる |
| C | AI Audio Generator | Generate操作で非同期ジョブを起動し、正常な音声アセットを保存できる |
| D | グラフ連携 | 生成済みアセットを既存のFilter / Effect / Output等で加工・書き出しできる |
| E | 領域・複数候補 | 指定領域を解析し、音源別候補を選択できる |
| F | 運用品質 | キャンセル、失敗、古い結果、キャッシュ、ライセンス未確認時の扱いが正しい |

**必須テストケース**
- [ ] 単一音源画像から、音源候補を生成できる。
- [ ] 複数物体の画像から、対象音源を選べる。
- [ ] 画像にない動作・音を観測事実として断定しない。
- [ ] 不正画像・不正領域・空プロンプト・非対応時間を拒否する。
- [ ] Generate前の入力変更では重いAI生成が走らない。
- [ ] 生成中のキャンセルと失敗後の再実行ができる。
- [ ] 古いジョブ結果が新しい設定の結果を上書きしない。
- [ ] 生成結果をプロジェクト保存・再読み込み後も参照できる。
- [ ] 生成した音声を既存のDSP処理・書き出しに使用できる。
- [ ] ライセンス未確認モデルを商用配布物へ自動同梱しない。

### 19.9 実装エージェント向けの境界条件

- 既存のImage/Input、Audio Asset、ノード型、Undo/Redo、保存スキーマを調査し、同等機能を重複実装しない。
- VLM、検出、領域分割、音声生成は**モデルアダプター**で分離する。
- ノードピンを流れる**データ**と、Analyze/Generateの**ジョブ実行制御**を混同しない。
- モデル未導入でも、モックアダプターで解析→候補→生成→アセット化の状態遷移をテスト可能にする。
- 実際のモデルの入出力、必要GPU、対応時間、商用利用・再配布条件は採用時に個別確認する。

## 20. 画像認識・SE生成フロー統合仕様（改訂版）

> 第21章のレビュー内容を第20章に統合した正式版。旧第20章の重複図と旧テスト表は削除し、参照番号を第20章に統一する。ジョブ再生成は常に新規jobId。

### 20.1 レビュー結果と改善優先度

旧第20章の4種類の図、S01〜S08の契約、FT-001〜FT-032をレビューした。基本構成は妥当だが、実装エージェントが状態遷移と責務を誤解しないよう以下を明確化する。

| 優先度 | 対象 | 問題・曖昧さ | 改善方針 |
|---|---|---|---|
| P0 | 20.1 全体図 | 領域検証が画像解析前に明示されず、手動候補入力への経路が不十分 | 領域検証ゲートと手動入力分岐を追加 |
| P0 | 20.3 状態図 | `Completed`と再生成の扱い、キャンセルと検証の競合が曖昧 | ジョブの終端状態とノードの最新結果を分離し、再生成は**新規jobId**とする |
| P0 | 20.4 シーケンス | Sound DescriptionがUI内で動作するように読め、ジョブキューと保存失敗経路が不明 | Sound Descriptionを独立サービスとして表現し、ジョブキューとAsset Storeの失敗を明示 |
| P0 | 20.5〜20.6 | `S06`の正常出力に一時ファイルが含まれ、S07との責務境界が曖昧 | S06は`jobId`と生成結果の一時参照、S07は**検証済みアセットの確定**と明記 |
| P1 | 20.2 認識方式 | 類似度経路をVLMの観測事実と同等に正規化する誤解があり得る | 類似度由来は「候補・スコア」として区別し、観測事実に昇格させない |
| P1 | 20.1 / 20.6 | 画像認識・音声生成のライセンス判定が同じゲートに見える | **商用実行可否**と**配布同梱可否**を分け、各アダプターとビルドで検査 |
| P1 | 20.7 | 表形式テストは前提条件と操作が混在し、再現性が弱い | FT-001〜032をGiven/When/Thenへ変換し、検証層と証跡を追加 |
| P1 | 20.3 | 進捗イベント遅延・重複・順不同の扱いが未規定 | `jobId`と単調増加`eventSeq`で古いイベントを無視 |
| P2 | 図全般 | 一枚の図に正常・例外・復旧が混在して読みづらい | 用途別の4図を個別提示し、レビュー時の参照名を固定 |

**設計判断**: ジョブの状態は不変の実行履歴とし、ノードの表示状態（最新結果・Outdated・プレビュー可能性）は別に管理する。`Completed → Queued`は同じジョブの再開を意味せず、**別ジョブを生成する操作**として実装する。第20.3節の旧図は概念図であり、実装時は本章20.3節を優先する。

### 20.2 Mermaid図A：画像からSEまでの全体フロー（改訂版）

```mermaid
flowchart TD
    A(["画像選択"]) --> B["画像読み込み・検証 S01"]
    B --> C{"有効な画像か"}
    C -- No --> X1["画像エラー・再選択"]
    C -- Yes --> D["領域とFocusを指定 S02"]
    D --> E{"領域は有効か"}
    E -- No --> X2["領域を修正"]
    X2 --> D
    E -- Yes --> F["画像解析 S03"]
    F --> G{"解析成功か"}
    G -- No --> X3{"復旧方法を選択"}
    X3 -- 再解析 --> F
    X3 -- 手動記述 --> H["音源候補を作成 S04"]
    G -- Yes --> H
    H --> I{"候補があるか"}
    I -- No --> J["手動候補を入力"]
    J --> K["候補選択・編集 S05"]
    I -- Yes --> K
    K --> L{"設定・商用実行条件OKか"}
    L -- No --> X4["設定・モデルを修正"]
    X4 --> K
    L -- Yes --> M["Generateで新規ジョブ作成 S06"]
    M --> N{"生成成功か"}
    N -- No --> X5["失敗・取消を表示し前回結果保持"]
    X5 --> K
    N -- Yes --> O["音声検証・アセット確定 S07"]
    O --> P{"検証と保存成功か"}
    P -- No --> X6["不完全ファイルを破棄"]
    X6 --> K
    P -- Yes --> Q["DSP・プレビュー・書き出し S08"]
    Q --> R(["完了"])
```

### 20.3 Mermaid図B：画像認識方式とデータ由来（改訂版）

```mermaid
flowchart LR
    A["検証済み画像・領域"] --> B{"認識モード"}
    B -- シーン説明 --> C["VLM"]
    B -- 物体検出 --> D["Detector"]
    B -- 領域分割 --> E["Segmenter"]
    B -- カテゴリ照合 --> F["Embedding"]
    D --> G["対象ボックス選択"]
    E --> G
    G --> C
    F --> H["類似度候補・スコア"]
    C --> I["観測・推測を分離"]
    H --> J["候補由来として記録"]
    I --> K["Sound Description"]
    J --> K
    K --> L["根拠付きSoundCandidate一覧"]
```

### 20.4 Mermaid図C：生成ジョブ状態（改訂版）

```mermaid
stateDiagram-v2
    [*] --> Queued: 新規jobIdでGenerate
    Queued --> Running: ワーカー確保
    Queued --> Cancelled: キューから除去確定
    Queued --> Failed: キュー投入失敗
    Running --> Validating: 推論完了
    Running --> Cancelling: Cancel要求
    Running --> Failed: Runtime失敗
    Cancelling --> Cancelled: 停止確認
    Cancelling --> Validating: 完了が先に確定
    Validating --> Completed: 検証とアセット登録成功
    Validating --> Failed: 検証または保存失敗
    Completed --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

- 終端状態から`Queued`へ戻さない。再生成は別`jobId`を発行する。
- UIは`activeJobId`、`latestCompletedAssetId`、`resultInputHash`、`currentInputHash`を別に保持する。ハッシュが不一致なら`Outdated`を表示。
- イベントには`jobId`、`eventSeq`、`state`、`timestamp`を付け、順不同・重複通知を排除する。
- キャンセル中に推論が先に完了した場合は検証へ進めるが、**最新入力に対応する結果か**を別途判定する。

### 20.5 Mermaid図D：責務分離したシーケンス（改訂版）

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as React
    participant API as Rust/Tauri
    participant V as Vision Adapter
    participant S as Sound Description
    participant Q as Job Queue
    participant R as Audio Runtime
    participant A as Asset Store
    U->>UI: 画像指定・Analyze
    UI->>API: analyzeImage
    API->>V: 画像と領域を解析
    alt 解析成功
        V-->>API: ImageAnalysis
        API->>S: 候補を生成
        S-->>API: SoundCandidate一覧
        API-->>UI: 候補と根拠
    else 解析失敗
        V-->>API: Error
        API-->>UI: エラー・手動入力経路
    end
    U->>UI: 候補編集・Generate
    UI->>API: generateAudio
    API->>API: 設定・ライセンス判定
    alt 実行可能
        API->>Q: 新規jobId・入力スナップショット
        Q->>R: 推論要求
        R-->>API: 一時音声または失敗
        alt 一時音声が有効
            API->>A: 検証・原子的登録
            alt 保存成功
                A-->>API: AudioAssetRef
                API-->>UI: Completed
            else 保存失敗
                A-->>API: SaveError
                API-->>UI: Failed
            end
        else 推論失敗・取消
            API-->>UI: FailedまたはCancelled
        end
    else 実行不可
        API-->>UI: 設定または権限エラー
    end
```

**シーケンスの補足**: `Sound Description`の配置は論理サービスの表現であり、実装先は既存アーキテクチャに合わせて選ぶ。進捗・キャンセルのイベント詳細は20.3節のジョブ状態契約に従う。モデル重みの**製品同梱**判定は実行時判定とは別に配布ビルドで実施する。

### 20.6 ステップ別の入出力契約・検証・エラー処理

| ID | 処理 | 入力 | 正常出力 | 主な検証 | エラー時の動作 |
|---|---|---|---|---|---|
| S01 | Image Input | `ImageRef` / ファイル | `ValidatedImageRef`, 幅・高さ・ハッシュ | 実ファイル形式、デコード、最大画素数、パス権限 | `IMAGE_INVALID`、後続停止、ファイル再選択 |
| S02 | 領域・Focus | `ValidatedImageRef`, `Rect?`, `Focus?` | `ImageSelection` | 正規化座標、正の面積、画像内範囲、Focus長 | `REGION_INVALID`、領域を修正 |
| S03 | Image Analyzer | `ImageSelection`, モデルID・設定 | `ImageAnalysis` | モデル導入、対応タスク、出力スキーマ、タイムアウト | `VISION_*`、限定再試行または手動入力 |
| S04 | Sound Description | `ImageAnalysis`, `UserIntent?` | `SoundCandidate[]`, `SoundSpec` | 候補スキーマ、必須項目、観測/推測の区別 | `CANDIDATE_*`、Focus変更または手動記述 |
| S05 | 編集・確定 | `SoundCandidate`, 編集値 | `ApprovedSoundSpec`, 最終Prompt | 非空文字、時間・Seed・モデル能力 | `CONFIG_INVALID`、UIで修正 |
| S06 | AI Audio Generator | `GenerationRequest`, モデル・Runtime | `jobId`, 一時音声参照 | ライセンス台帳、モデル導入、リソース、設定 | `AUDIO_*`、Failed/Cancelled、前回結果保持 |
| S07 | 検証・アセット化 | 一時音声、`jobId` | `AudioAssetRef`, メタデータ・履歴 | デコード、長さ、チャンネル、サンプルレート、保存整合性 | `OUTPUT_*`、不完全アセット未登録 |
| S08 | DSP・書き出し | `AudioAssetRef`, DSPグラフ | プレビュー / 音声ファイル | 参照解決、デコード、書き出し先、容量 | `ASSET_*` / `EXPORT_*`、再試行可能にする |

#### S01: 画像入力
- **事前条件**: プロジェクトの画像アセット参照が解決できる。
- **成功条件**: 画像をデコードし、EXIF向きを反映した認識用画像を生成。元画像ハッシュ・座標変換情報を保存。
- **失敗条件**: ファイルなし、破損、形式不一致、画像サイズ超過、アクセス拒否。
- **復旧**: UIで具体的な原因を表示し、別画像の選択を許可。壊れた画像をキャッシュに登録しない。

#### S02: 対象指定
- **事前条件**: `ValidatedImageRef`が存在する。
- **成功条件**: `ImageSelection = {imageRef, region?, focus?}`。領域なしは全画像。
- **失敗条件**: 負値、NaN、範囲外、ゼロ面積、元画像更新による領域不整合。
- **復旧**: 選択範囲を編集または全体選択に戻す。無効領域を黙って切り詰めない。

#### S03: 画像認識
- **事前条件**: 対応モデルが導入され、入力画像とタスクに対応する。
- **成功条件**: `observations`と`inferences`を区別した`ImageAnalysis`。出力のモデルID・リビジョンを記録。
- **失敗条件**: モデル未導入、OOM、推論例外、タイムアウト、空応答、JSON不正。
- **復旧**: 構造化出力の再試行は設定上限内に制限。失敗時は手動のシーン記述を許可し、推論成功と偽装しない。

#### S04: SE候補生成
- **事前条件**: `ImageAnalysis`または明示的な手動記述が存在する。
- **成功条件**: `SoundCandidate[]`を返し、各候補に音源、説明、生成プロンプト、根拠種別を含む。
- **失敗条件**: 候補0件、必須フィールド欠落、過大なプロンプト、音源の重複。
- **復旧**: 「候補なし」を表示。ユーザーがFocusを修正、手動候補を追加、再解析できる。

#### S05: ユーザー確認
- **事前条件**: 候補を1件選択、または手動プロンプトを入力している。
- **成功条件**: 編集値を検証し、生成リクエスト用に固定。入力変更は`Outdated`へ反映。
- **失敗条件**: 空Prompt、モデル非対応のDuration/Seed、禁止された設定値。
- **復旧**: 問題フィールドを明示。ユーザーの編集内容を失わずGenerateを無効化する。

#### S06: AI SE生成
- **事前条件**: モデルが導入され、利用形態に対するライセンス判定が適切に完了している。
- **成功条件**: ジョブが`Completed`へ進み、検証対象の一時音声が得られる。
- **失敗条件**: 起動失敗、GPU不足、キュー拒否、タイムアウト、Runtime異常終了、キャンセル。
- **復旧**: ジョブID・エラーコード・再試行可能性を記録。無限自動再試行を禁止。過去の正常な結果を保持。

#### S07: 音声検証・アセット登録
- **事前条件**: ジョブに対応する一時音声が存在する。
- **成功条件**: デコード・メタデータ検証を通過し、原子的な登録で`AudioAssetRef`を取得。
- **失敗条件**: ファイル欠落、ゼロフレーム、デコード不能、非対応形式、書き込み失敗、容量不足。
- **復旧**: 一時ファイルを隔離または削除し、既存アセット参照を保持。履歴に失敗理由を残す。

#### S08: DSP・プレビュー・書き出し
- **事前条件**: `AudioAssetRef`が解決できる。
- **成功条件**: デコード済みバッファを既存DSPへ供給し、再生・書き出しが可能。
- **失敗条件**: アセット削除、デコード失敗、DSP型不一致、出力先の権限不足。
- **復旧**: 失敗箇所を表示。生成ジョブを勝手に再実行せず、アセットの再リンクや書き出し先変更を促す。

### 20.7 エラーコードと共通レスポンス

```ts
type PipelineErrorCode =
  | 'IMAGE_INVALID' | 'IMAGE_NOT_FOUND' | 'IMAGE_TOO_LARGE'
  | 'REGION_INVALID' | 'VISION_MODEL_MISSING' | 'VISION_TIMEOUT'
  | 'VISION_SCHEMA_INVALID' | 'CANDIDATE_EMPTY' | 'CANDIDATE_INVALID'
  | 'CONFIG_INVALID' | 'LICENSE_NOT_APPROVED' | 'AUDIO_MODEL_MISSING'
  | 'AUDIO_OOM' | 'AUDIO_TIMEOUT' | 'AUDIO_RUNTIME_FAILED'
  | 'JOB_CANCELLED' | 'OUTPUT_INVALID' | 'OUTPUT_SAVE_FAILED'
  | 'ASSET_NOT_FOUND' | 'EXPORT_FAILED';

type PipelineError = {
  code: PipelineErrorCode;
  stage: 'image' | 'selection' | 'vision' | 'description' |
         'approval' | 'generation' | 'asset' | 'export';
  jobId?: string;
  retryable: boolean;
  message: string;       // ユーザー向けの安全な説明
  diagnosticId?: string; // 詳細ログの参照。機密情報は含めない
};
```

- **入力エラー**: 同一入力での自動再試行はしない。修正を促す。
- **一時的なRuntimeエラー**: 明示的な再実行を基本とし、内部再試行を実装する場合は上限・バックオフ・キャンセル対応を必須にする。
- **キャンセル**: `Cancelling`を経て停止を確認し、`Cancelled`へ遷移。推論完了が先に確定した場合は`Validating`へ進み、ジョブIDで競合を解決する。
- **ライセンス未承認**: モデルを製品に同梱しない。商用実行を許可するかどうかは第17章の判定ルールに従う。
- **ログ**: 生画像・プロンプト全文・音声データを既定で記録しない。診断ID、ステージ、コード、モデルリビジョン等の最小情報を記録。

### 20.8 Given / When / Then テストケース（FT-001〜FT-032）

各ケースの**Given**は再現可能な固定データ・モック状態、**When**は単一の主要操作、**Then**は観測可能な結果を記載する。第20.8節のIDを維持し、テスト管理ツールと対応付ける。

#### FT-001（正常系）
- **Given**: 正常なPNGとモックVLMが用意されている。
- **When**: PNGを選択しAnalyze。
- **Then**: `ImageAnalysis`が生成され、観測と推測が分離される。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-002（正常系）
- **Given**: 複数の音源候補を含む画像と解析モックがある。
- **When**: 複数物体の画像を解析。
- **Then**: 音源別候補を表示し、選択できる。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-003（正常系）
- **Given**: 編集可能な候補と対応生成モデルが選択されている。
- **When**: 候補を編集しGenerate。
- **Then**: 編集済みPromptが固定され、ジョブが起動する。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-004（正常系）
- **Given**: 音声を返すモックRuntimeと書き込み可能なAsset Storeがある。
- **When**: 生成が成功。
- **Then**: 検証済み`AudioAssetRef`が登録され、再生できる。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-005（正常系）
- **Given**: 生成済みAudioAssetRefと有効なDSPグラフがある。
- **When**: 生成音声をFilter/Effectへ接続。
- **Then**: DSP処理後にプレビュー・書き出しできる。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-006（正常系）
- **Given**: 保存済みノードと生成アセットが存在する。
- **When**: プロジェクト保存・再読み込み。
- **Then**: ノード、設定、履歴、音声アセット参照が復元される。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-007（正常系）
- **Given**: 生成履歴がアセットを参照している。
- **When**: 同じ生成履歴を再選択。
- **Then**: 既存アセットを再利用し、推論が起動しない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-008（正常系）
- **Given**: 画像解析済みでFocusを変更できる。
- **When**: 異なるFocusで再解析。
- **Then**: 解析結果と候補が新しいFocusに対応する。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-009（入力異常）
- **Given**: 破損した画像データがある。
- **When**: 破損画像を読み込む。
- **Then**: `IMAGE_INVALID`を表示し、解析を開始しない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-010（入力異常）
- **Given**: 画像参照が存在しないファイルを指す。
- **When**: 存在しない画像パス。
- **Then**: `IMAGE_NOT_FOUND`、アセット未登録。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-011（入力異常）
- **Given**: 画像サイズ上限が設定されている。
- **When**: サイズ上限を超える画像。
- **Then**: `IMAGE_TOO_LARGE`、安全に処理を停止。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-012（入力異常）
- **Given**: 正規化座標の領域入力が有効である。
- **When**: 領域がゼロ面積または範囲外。
- **Then**: `REGION_INVALID`、修正可能なUIを表示。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-013（解析異常）
- **Given**: VLMモデルが未導入である。
- **When**: VLMが未導入。
- **Then**: `VISION_MODEL_MISSING`、Generateを誤起動しない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-014（解析異常）
- **Given**: VLMモックが不正JSONを返す。
- **When**: VLMが不正JSONを返す。
- **Then**: 上限付き再試行後に`VISION_SCHEMA_INVALID`。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-015（解析異常）
- **Given**: VLMが規定時間内に応答しない。
- **When**: VLMがタイムアウト。
- **Then**: `VISION_TIMEOUT`、ジョブを終了し再実行可能。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-016（候補異常）
- **Given**: Sound Descriptionが空の候補一覧を返す。
- **When**: Sound Descriptionが0件返す。
- **Then**: `CANDIDATE_EMPTY`、手動入力へ進める。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-017（設定異常）
- **Given**: 生成設定画面が開いている。
- **When**: 空Promptまたは非対応Duration。
- **Then**: `CONFIG_INVALID`、Generate不可、編集値保持。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-018（設定異常）
- **Given**: 選択モデルのcapabilitiesでSeedが非対応である。
- **When**: モデルがSeed非対応。
- **Then**: Seed設定を無効化し、無効値を渡さない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-019（生成異常）
- **Given**: 正常な前回生成結果がありRuntimeがOOMを返す。
- **When**: AI RuntimeがOOM。
- **Then**: `AUDIO_OOM`、前回の正常結果を保持。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-020（生成異常）
- **Given**: Runtimeが処理中に異常終了する。
- **When**: AI Runtimeが異常終了。
- **Then**: `AUDIO_RUNTIME_FAILED`、中途ファイル未登録。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-021（キャンセル）
- **Given**: ジョブがQueued状態にある。
- **When**: Queued中にCancel。
- **Then**: 停止確認後`Cancelled`、推論を開始しない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-022（キャンセル）
- **Given**: ジョブがRunning状態にある。
- **When**: Running中にCancel。
- **Then**: `Cancelling`から終端状態へ遷移し、UIが固まらない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-023（競合）
- **Given**: 異なる入力スナップショットの2ジョブがある。
- **When**: 古いジョブが新しいジョブの後に完了。
- **Then**: 古い結果で現行出力を上書きしない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-024（状態）
- **Given**: 直前の生成結果が存在する。
- **When**: 生成後にPromptを編集。
- **Then**: `Outdated`表示、Generateなしでは再推論しない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-025（出力異常）
- **Given**: Runtimeが破損音声を返す。
- **When**: 空または破損した音声を返す。
- **Then**: `OUTPUT_INVALID`、アセット未登録。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-026（保存異常）
- **Given**: アセット保存先の空き容量がない。
- **When**: 保存先容量不足。
- **Then**: `OUTPUT_SAVE_FAILED`、既存アセットを保持。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-027（アセット異常）
- **Given**: 登録済み音声アセットが削除されている。
- **When**: 参照音声を削除。
- **Then**: `ASSET_NOT_FOUND`、再リンク操作を提示。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-028（書き出し異常）
- **Given**: 出力先に書き込み権限がない。
- **When**: 出力先に書込権限なし。
- **Then**: `EXPORT_FAILED`、再生成せず出力先変更可能。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-029（ライセンス）
- **Given**: 未検証のモデルが配布候補に含まれる。
- **When**: 未検証モデルを配布ビルドに同梱。
- **Then**: ビルドを失敗させ、対象モデルを列挙する。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-030（ライセンス）
- **Given**: 商用実行判定がNeedsReviewのモデルが選択されている。
- **When**: 商用実行判定がNeedsReview。
- **Then**: `LICENSE_NOT_APPROVED`として実行を抑止する。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-031（プライバシー）
- **Given**: 診断ログ出力が有効で推論が失敗する。
- **When**: 推論失敗時のログを検査。
- **Then**: 生画像・Prompt全文・音声データが既定で残らない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

#### FT-032（再起動）
- **Given**: 生成中にプロセスが異常終了する。
- **When**: Running中にアプリが異常終了。
- **Then**: 不完全ファイルが完成アセットとして復元されない。
- **証跡**: 状態・エラーコード・ジョブID・アセットID・UI表示の該当項目を記録する。

### 20.9 テスト実施・合否記録テンプレート

各FTケースに次の記録を紐づける。未実施を成功と扱わない。

```yaml
testId: FT-001
status: NotRun  # NotRun / Passed / Failed / Blocked
level: Integration  # Unit / Integration / E2E / Manual / Release
fixtureId: vision-mock-001
runtimeRevision: null
executedAt: null
executedBy: null
actualResult: null
evidencePaths: []
defectIds: []
```

### 20.10 追加推奨テスト（第20章の不足分）

| ID | Given | When | Then |
|---|---|---|---|
| FT-033 | `eventSeq=5`まで反映済み | `eventSeq=4`と`5`が再送される | UI状態は後退せず重複処理されない |
| FT-034 | 旧入力で実行中のジョブがある | 入力変更後に旧ジョブが完了する | 履歴には保存できるが現行出力に自動反映しない |
| FT-035 | 2つのGenerate要求が同時到着する | Rustが要求を処理する | それぞれ固有jobIdと入力スナップショットを持つ |
| FT-036 | `Conditional`ライセンスで必須NOTICEが未同梱 | 配布ビルドを実行する | ビルドは失敗し不足義務を表示する |
| FT-037 | Sound Descriptionが手動入力に切り替わっている | VLM失敗後に手動Promptを確定する | VLM成功と誤表示せず、明示的Generateへ進める |
| FT-038 | 一時音声は生成されたが保存先が満杯 | アセット確定を試みる | `Failed`となり部分ファイルと参照が完成品に残らない |

### 20.11 改訂版の受け入れ条件

- [ ] 第20.2〜20.5節の4つのMermaid図が個別に表示できる。
- [ ] `Queued`、`Running`、`Cancelling`、`Validating`、終端状態の遷移が実装と一致する。
- [ ] FT-001〜FT-032をGiven/When/Thenで管理し、結果証跡を残せる。
- [ ] FT-033〜FT-038の追加テストを実施し、イベント競合とライセンス義務を確認する。
- [ ] S01〜S08の責務分界、手動入力フォールバック、失敗時の前回アセット保持が確認できる。
- [ ] 統合済み第20章を正式仕様とし、旧第21章は廃止する。

### 20.12 Given/When/Thenの曖昧さレビューと判定基準

| 重要度 | 対象テスト | 曖昧な点 | テスト実装で固定する条件・判定 |
|---|---|---|---|
| P0 | FT-001, FT-002, FT-008 | 「正しく」「対応する」の期待値が未定義 | 固定fixtureに期待する`observations`/`inferences`/候補IDをJSONで用意し、必須要素を照合。実モデル品質評価は別の手動テスト |
| P0 | FT-003, FT-023, FT-034, FT-035 | ジョブ競合の勝者が不明 | `jobId`、入力ハッシュ、イベント順序を固定し、現行出力が最新入力と一致することを検証 |
| P0 | FT-004, FT-025, FT-026, FT-038 | 「有効な音声」「保存失敗」が曖昧 | fixtureを48kHz/mono/48000framesのWAVとし、失敗時は完成アセットID未発行・一時ファイル未公開を確認 |
| P0 | FT-021, FT-022 | キャンセル完了の境界が曖昧 | キュー取消確定とワーカー停止確認をモックイベントで発生させ、許可された終端状態のみを検証 |
| P1 | FT-005, FT-006, FT-007 | 「再生」「復元」「再利用」が主観的 | 出力ファイル存在、デコード可能性、参照ID一致、Runtime呼び出し回数が増えないことを検証 |
| P1 | FT-014, FT-015 | 再試行上限・タイムアウト値が未定義 | テスト設定`maxAttempts=2`、`timeoutMs=1000`を使用。実運用値とは分離 |
| P1 | FT-017, FT-018 | 非対応設定の挙動が不明 | `capabilities`固定値を使い、UI無効化とバックエンド拒否の両方を検証 |
| P1 | FT-029, FT-030, FT-036 | ライセンス状態の前提が曖昧 | `verificationStatus=Unverified` / `commercialUseStatus=NeedsReview` / 必須NOTICE欠落を個別fixture化 |
| P1 | FT-031, FT-032 | 「残らない」「復元されない」の検査範囲が不明 | ログ出力・Asset Store・再起動後のプロジェクト参照を検査 |

**共通ルール**
1. 各Givenにはfixture ID、モデル能力、保存先、初期ジョブ状態を記録する。外部AIの確率的出力を完全一致で検証しない。
2. Whenは1つの主操作を起点とし、並行イベントはタイムスタンプではなく明示的なイベント投入順で再現する。
3. ThenはUI表示だけでなく、状態・保存データ・Runtime呼び出し回数・エラーコードを検証する。
4. タイムアウトやサイズ上限はテスト設定で固定し、プロダクトの未決定値を暗黙に確定しない。
5. FT-001〜FT-038は**仕様上の受け入れテスト定義**であり、実装・実行済みを意味しない。

### 20.13 Mermaid構文検証ガイド

- 4図はそれぞれ独立した`mermaid`コードフェンスに格納する。
- Flowchartは`flowchart TD`または`flowchart LR`、Stateは`stateDiagram-v2`、Sequenceは`sequenceDiagram`で始める。
- ノードIDはASCII英数字、ラベルは二重引用符で囲む。状態名はASCII、矢印は`-->`、シーケンスは`->>` / `-->>`に統一する。
- `mermaid-cli`（`mmdc`）を導入した環境では、各フェンスを個別`.mmd`に抽出し、1図ずつSVGへ変換して構文エラーを確認する。CIでは非ゼロ終了コードを失敗とする。
- 本編集環境には`mmdc`がないため、**実レンダラーでの構文検証は未実施**。コードフェンス数・図種・ノード参照の静的検査のみ実施。
- 図のレンダリング成功だけでなく、手動入力分岐、キャンセル競合、ライセンス判定、失敗時の前回アセット保持が図と実装で一致するかレビューする。

### 20.14 画像認識AIモデルの詳細レビュー・推奨用途（旧第21章統合）

> **評価の位置づけ**: 本章の「レビュー」はK-SFX-Graphの要件（画像からSE候補を作る）に対する**設計レビュー**であり、実測ベンチマークや利用者レビューの集計ではない。2026-12-13時点で公式モデルカードの最新記述をオンライン照合できていないため、性能、必要VRAM、ライセンス、商用配布可否の最終判断は保留する。モデル名は**評価候補**であり採用確定ではない。第15〜18章の暫定評価・ライセンス台帳と併読すること。

#### 20.15 選定方針とおすすめ度

画像認識には役割が異なる4つの技術がある。**画像の意味を文章化するVLM**、**対象の位置を見つける検出モデル**、**領域を切り出すセグメンテーション**、**定義済みカテゴリとの類似度を求める埋め込みモデル**である。これらを同じ精度指標で直接順位付けしない。

- ★★★★★: K-SFX-Graphの該当役割で優先評価する。
- ★★★★☆: 強い代替候補、または拡張機能の有力候補。
- ★★★☆☆: 条件を絞った補助用途に適する。
- **おすすめ度は用途適合性の暫定評価**。モデル単体の優劣・実測精度・商用利用許可を意味しない。

| モデル・系列 | 役割 | おすすめ度 | 最も適したK-SFX-Graph機能 | 初期採用判断 |
|---|---|---|---|---|
| **Qwen2.5-VL（3B / 7B等）** | VLM | ★★★★★ | 情景説明、音源候補、観測と推測の構造化 | **第一候補** |
| **Florence-2（base / large）** | Caption / Detection | ★★★★★ | 物体検出、画像キャプション、領域候補 | **領域機能の第一候補** |
| **InternVL 2.5系列** | VLM | ★★★★☆ | 複雑な情景の詳細解析、比較評価 | 比較候補 |
| **LLaVA-NeXT系列** | VLM | ★★★★☆ | 汎用キャプション、VLMアダプター互換性試験 | 比較候補 |
| **PaliGemma 2** | Vision-language | ★★★★☆ | タスク別キャプション・検出構成 | 条件付き比較 |
| **Grounding DINO** | Open-vocabulary Detection | ★★★★☆ | ユーザー指定語による音源物体の位置特定 | 領域拡張候補 |
| **SAM 2** | Segmentation | ★★★★☆ | 対象の精密マスク・切り出し | 領域拡張候補 |
| **CLIP / OpenCLIP** | Image-text Embedding | ★★★☆☆ | 固定SEカテゴリの候補検索・順位付け | 軽量補助候補 |
| **YOLO11** | Object Detection | ★★★☆☆ | 既知物体カテゴリの高速検出 | ライセンス確認後に評価 |

※SAM 2は「領域を切り出す」役割に限れば高い適合性があるため、本章では第15章の総合評価と異なる★★★★☆とした。評価軸を明示しているため、矛盾した性能順位ではない。

#### 20.16 Qwen2.5-VL：画像全体の意味理解（★★★★★）

**推奨用途**: 画像の情景・物体・位置関係を説明し、効果音になり得る対象を列挙する。初期実装の`Image Analyzer`の第一候補。

**設計レビュー**
- **強み**: 自由形式の画像質問とシーン説明を単一のVLM経路にまとめやすい。`Focus`を使い「画像中で音を出しそうな対象」を質問できる。観測・推測を分ける構造化出力の設計と相性がよい。
- **弱み・リスク**: 静止画像から音や動作を断定する誤推測、長文の冗長化、JSON形式崩れ。モデルサイズにより実行負荷が異なる。
- **適した例**: 雷のある空 → 雲と稲光を観測し、雷鳴を**推測候補**として提示。工場画像 → 機械・金属・空間の候補を列挙。
- **不向きな用途**: 正確な物体境界マスク、画像からの実際の音の復元、時間方向の動作認定。
- **推奨設定**: `Focus`、出力言語、最大候補数、観測と推測を別配列にしたスキーマ、タイムアウト。3B/7B等は実機品質・速度で選ぶ。
- **検証ポイント**: 観測の誤認率、推測の断定率、JSONスキーマ準拠率、候補の網羅性、推論時間・ピークメモリ。
- **ライセンス**: 第16〜18章の個別チェックポイント記録を参照。商用配布判定は未確定。

#### 20.17 Florence-2：キャプションと対象領域検出（★★★★★）

**推奨用途**: `Image Input`の画像から物体のラベル・位置を抽出し、ユーザーが効果音の対象を選べるようにする。

**設計レビュー**
- **強み**: キャプションと位置情報を扱う視覚タスクを組み合わせやすく、音源選択UIの実装に向く。VLMの前段で対象領域を絞れる。
- **弱み・リスク**: 長い音響説明や音の質感の推論は主目的ではない。タスク指定や出力形式が一般的なチャットVLMと異なる。
- **適した例**: 車と人が写った画像から車の領域を選択し、VLMへCropを渡す。街の画像から複数の物体候補を表示する。
- **不向きな用途**: 画像だけから完成したSEプロンプトを作る単独モデルとしての利用。
- **推奨設定**: `taskType`（caption / detection等）、領域座標の正規化、候補数上限、対象選択UI。
- **検証ポイント**: ボックスの位置妥当性、複数対象の分離、対象の見落とし、推論負荷、Crop後のVLM品質。
- **ライセンス**: 選択するbase/largeの個別モデルカード・重みの条件を確認。

#### 20.18 InternVL 2.5：複雑なシーンの比較候補（★★★★☆）

**推奨用途**: 複数物体が重なる画像や複雑な室内・工場シーンで、Qwen2.5-VLとの出力比較に使う。

**設計レビュー**
- **強み**: 汎用VLMとして詳細な画像説明を比較評価できる。VLMアダプターの差し替え性検証に適する。
- **弱み・リスク**: モデル構成・サイズ・依存関係が選択するチェックポイントに左右される。詳細な説明でも音の事実性は保証しない。
- **適した例**: 複数の機械・作業領域が写る画像から音源候補を分ける。
- **不向きな用途**: 境界マスク生成を単独で担うこと。
- **検証ポイント**: 多物体の取り違え、JSON正規化、メモリ、ベースモデルのライセンス。
- **ライセンス**: コードと重み・ベースLLMの条件を個別確認するまで商用配布判定は保留。

#### 20.19 LLaVA-NeXT：汎用VLMの比較・互換性検証（★★★★☆）

**推奨用途**: Image Analyzerの代替VLMとして、画像説明品質とモデルアダプターの汎用性を検証する。

**設計レビュー**
- **強み**: 画像を自然文で説明する構成の比較対象として使いやすい。VLMごとのプロンプト形式差をアダプターで吸収する試験に適する。
- **弱み・リスク**: ベースLLMやvision towerの違いが推論環境・利用条件へ影響する。構造化出力の品質はチェックポイント次第。
- **適した例**: 森や街の画像を説明させ、音源候補の取りこぼしをQwen2.5-VLと比較する。
- **不向きな用途**: 正確な物体ボックスやマスクの単独生成。
- **検証ポイント**: 画像説明の網羅性、観測・推測の区別、応答形式、依存モデルの利用条件。
- **ライセンス**: LLaVA本体だけでなくベースLLM・画像エンコーダー・重みを別々に確認。

#### 20.20 PaliGemma 2：タスク特化の画像理解（★★★★☆）

**推奨用途**: 汎用チャットVLMとは別に、特定のキャプション・認識タスクへ最適化した経路を評価する。

**設計レビュー**
- **強み**: 明確な入力タスクを定義した画像解析パイプラインの候補になる。タスク別モデルの能力情報をUIへ反映する設計に適する。
- **弱み・リスク**: チェックポイント・タスクに応じて期待出力が変わる。自由なSEプロンプト生成まで一つのモデルに任せると設計が複雑になる。
- **適した例**: 特定カテゴリのキャプションを作り、Sound DescriptionでSE用の語彙に変換する。
- **不向きな用途**: 一律のチャット形式であらゆる音響イベントを推定すること。
- **検証ポイント**: タスク適合、出力の一貫性、導入コスト、Gemma利用規約。
- **ライセンス**: Gemma Terms of Useの対象版、再配布・通知条件を確認。

#### 20.21 Grounding DINO：テキスト指定の物体検出（★★★★☆）

**推奨用途**: 「車」「鐘」「犬」などユーザーが指定した音源候補を画像内から探し、矩形領域を返す。

**設計レビュー**
- **強み**: 固定カテゴリに限定されないテキスト指定の対象検出。領域指定UIと連携しやすい。
- **弱み・リスク**: 検出した物体が実際に音を出しているかは分からない。対象語の曖昧さによって検出結果が変わる。
- **適した例**: 街の画像で「motorcycle」を指定し、その領域からエンジン音候補を作る。
- **不向きな用途**: 情景全体の長文説明、音の質感の直接生成。
- **検証ポイント**: テキスト対象との一致、誤検出、矩形座標の精度、モデル重みの配布条件。
- **ライセンス**: コードと重みの条件を個別確認。

#### 20.22 SAM 2：対象領域の精密分割（★★★★☆）

**推奨用途**: ユーザーがクリックまたは矩形指定した対象をマスク化し、VLMに渡す画像領域を整える。

**設計レビュー**
- **強み**: 矩形より精密な対象切り出しが可能。背景の影響を減らした対象解析UIを構築できる。
- **弱み・リスク**: 物体の意味や音源カテゴリを自動的に確定するモデルではない。マスク境界の精度が音響説明の品質を保証するわけではない。
- **適した例**: 複数の車両がある画像から1台を選択し、その車両に関連するSE候補を生成する。
- **不向きな用途**: 単独で画像の意味説明やSEプロンプトを作ること。
- **検証ポイント**: マスクの選択対象一致、背景混入、UI操作性、Cropとの比較、GPU負荷。
- **ライセンス**: 公式コード・チェックポイント・依存物の条件を確認。

#### 20.23 CLIP / OpenCLIP：固定SEカテゴリへの検索（★★★☆☆）

**推奨用途**: `Engine`, `Thunder`, `Bird`, `Wind`等、K-SFX-Graph内で定義したSEカテゴリの候補を画像からランキングする。

**設計レビュー**
- **強み**: 画像とカテゴリ説明文の類似度を使い、限定カテゴリで軽量な候補提示経路を作れる。生成型VLMが不要な場合の代替手段になる。
- **弱み・リスク**: 類似度は確率でも音の存在証明でもない。カテゴリの文言設計に結果が依存する。自由な音響説明文を生成しない。
- **適した例**: 画像に対して「雨」「風」「車」などのカテゴリ候補を並べる。
- **不向きな用途**: 未知の情景を詳細に説明すること、物体の境界検出。
- **検証ポイント**: カテゴリ文言の影響、Top-k候補の妥当性、誤分類、個別重みのライセンス。
- **ライセンス**: CLIPとOpenCLIPは別プロジェクト。コードと採用する重みをそれぞれ確認。

#### 20.24 YOLO11：既知物体の高速検出（★★★☆☆）

**推奨用途**: 対象カテゴリが明確な画像で、物体位置を高速に取得する。対象選択UIの補助として評価する。

**設計レビュー**
- **強み**: 既知カテゴリの検出ワークフローに向き、矩形候補の一覧化を行いやすい。
- **弱み・リスク**: 学習済みカテゴリ外の音源や抽象的な情景理解に弱い。商用クローズドソース製品ではAGPL-3.0とEnterprise条件の確認が重要。
- **適した例**: 車・人・動物等の検出結果から、ユーザーが対象を選択する。
- **不向きな用途**: 「風が強そう」「雷鳴が響きそう」などの音響的推論。
- **検証ポイント**: 対応カテゴリ、推論速度、誤検出、商用統合時のライセンス義務。
- **ライセンス**: Ultralyticsの対象製品・契約条件を正式確認するまで同梱を承認しない。

#### 20.25 ユースケース別の推奨組み合わせ

| ユースケース | 推奨構成 | 理由 | 留意点 |
|---|---|---|---|
| **画像1枚からSEを提案** | Qwen2.5-VL → Sound Description → AI Audio Generator | シーン理解から候補提案までの最短経路 | 推測を観測事実と混同しない |
| **画像内の特定物体からSEを作る** | Florence-2 → 対象選択 → Qwen2.5-VL → SE生成 | 検出と説明を分離できる | 領域と元画像の座標対応を維持 |
| **指定語で音源を探す** | Grounding DINO → 対象選択 → VLM | テキスト指定の対象検索 | 指定語が曖昧なら再指定を促す |
| **複雑な形の物体を選択** | SAM 2 → Crop / Mask → VLM | 精密な対象領域を使える | マスクだけでは意味認識できない |
| **定義済みSEカテゴリを提案** | CLIP / OpenCLIP → カテゴリテンプレート | 自由文生成を避けられる | スコアは相対的な候補順位 |
| **多物体シーンの品質比較** | Qwen2.5-VL vs InternVL 2.5 vs LLaVA-NeXT | 同一fixtureで説明品質を比較 | 速度・メモリ・ライセンスも評価 |
| **既知物体の高速選択** | YOLO11 → 対象選択 → VLM | 検出処理を分離 | 商用ライセンスを先に確認 |

#### 20.26 Image Analyzerのモデル選択UI仕様

- **モデル一覧**: 名称、タスク種別、導入状態、おすすめ用途、おすすめ度、ローカル実行可否、ライセンス確認状態。
- **モデル詳細**: 公式モデルカードURL、モデルID、リビジョン、実行デバイス、対応タスク、対応入力、推論負荷の実測値（未測定なら「未測定」）。
- **タスク切替**: `Scene Description` / `Object Detection` / `Grounding` / `Segmentation` / `Category Ranking`。対応しないタスクは無効化する。
- **プレビュー**: 解析結果、検出矩形・マスク、観測と推測の区別、音源候補一覧。
- **エラー**: モデル未導入、非対応タスク、OOM、タイムアウト、JSON不正、ライセンス未承認を別表示。
- **比較**: 同じ画像・領域・Focusで複数モデルを実行し、結果・実行時間・メモリ・候補数を並べて比較する（モデルごとの独立ジョブ）。

#### 20.27 モデル選定の評価シート・採用ゲート

**実測評価用の共通シート**（実測値を作り込まない）:

```yaml
modelId: null
revision: null
task: SceneDescription
hardware: null
fixtureSet: null
measuredAt: null
metrics:
  schemaValidRate: null
  observationErrorRate: null
  unsupportedInferenceRate: null
  candidateCoverage: null
  medianLatencyMs: null
  peakMemoryMiB: null
review:
  strengths: []
  weaknesses: []
  recommendedUseCases: []
license:
  verificationStatus: Unverified
  commercialUseStatus: NeedsReview
  redistributionStatus: NeedsReview
finalDecision: Pending
```

**採用前チェック**
- [ ] 同一画像セットで候補モデルを比較した。
- [ ] 画像の観測事実と推測を区別できることを確認した。
- [ ] 複数音源・曖昧な画像・領域指定・画像に音がない場合を試験した。
- [ ] 推論時間・メモリを対象ハードウェアで実測した。
- [ ] モデルごとの入力・出力形式をアダプターで正規化できた。
- [ ] 第18章のモデル別ライセンス台帳で、コード・重み・依存関係の確認を完了した。
- [ ] 商用実行とモデル同梱を別々に承認した。
- [ ] 第20章のGiven/When/Thenテストと接続できるモックを用意した。

#### 20.28 最終推奨と実装順序

1. **Phase A**: Qwen2.5-VLによる画像説明と`ImageAnalysis`の構造化。画像から音を断定しないルールを実装。
2. **Phase B**: Sound DescriptionでSE候補を生成・編集。AI Audio Generatorと接続。
3. **Phase C**: Florence-2による物体検出と領域選択を追加。
4. **Phase D**: Grounding DINO / SAM 2で対象選択を拡張。必要ならCLIP / OpenCLIPでカテゴリランキング。
5. **Phase E**: InternVL 2.5、LLaVA-NeXT、PaliGemma 2等の代替モデルを実機比較し、モデルアダプターの互換性を検証。

**最優先の推奨構成は「Qwen2.5-VL + Sound Description + AI Audio Generator」**。対象物体の選択が重要になった段階でFlorence-2を追加する。これは設計上の暫定推奨であり、性能と商用利用条件の実機・公式確認後に最終決定する。

#### 20.29 参照先（採用時に要再確認）

- Qwen2.5-VL: https://huggingface.co/collections/Qwen/qwen25-vl
- Florence-2: https://huggingface.co/microsoft/Florence-2-base
- InternVL: https://github.com/OpenGVLab/InternVL
- LLaVA-NeXT: https://github.com/LLaVA-VL/LLaVA-NeXT
- PaliGemma 2: https://ai.google.dev/gemma/docs/paligemma
- Grounding DINO: https://github.com/IDEA-Research/GroundingDINO
- SAM 2: https://github.com/facebookresearch/sam2
- CLIP: https://github.com/openai/CLIP
- OpenCLIP: https://github.com/mlfoundations/open_clip
- YOLO11: https://docs.ultralytics.com/models/yolo11/

※上記は公式情報の確認先候補。今回の改訂時に各ページの最新内容を直接照合したものではない。


### 20.30 比較評価の原則・測定プロトコル

**対象ごとに別ランキング**を作る。VLM・検出・分割・埋め込みモデルのスコアを一つのランキングで直接比較しない。第20.15節の星評価は設計上の暫定推奨であり、以下の実測採点とは別物とする。

#### 評価セット
- 画像セットは用途ごとに少なくとも「単一音源」「複数音源」「曖昧な情景」「音が推測しにくい静止画像」「領域選択」を含める。初期の評価セット目標は各カテゴリ20画像、計100画像。**これはテスト設計目標であり、収集済みのデータではない**。
- 画像ID、権利・出所、解像度、正解注釈、許容される推測、評価者、版を記録する。評価セットの更新では旧版との結果を直接混ぜない。
- 同じGPU/CPU、量子化設定、推論バッチ、プロンプト、最大出力長、ウォームアップ条件で比較する。各条件を3回以上実行し中央値とばらつきを記録する。
- 検出モデルはIoU等の位置精度、分割モデルはmask IoU等、埋め込みモデルはTop-k適合率を用い、VLMとは別集計にする。

#### 共通採点尺度（各評価項目0〜5点）

| 点 | 判定基準 |
|---|---|
| 0 | 動作しない、必須要件を満たさない、評価不能 |
| 1 | 多くの入力で失敗し、手動補正が常に必要 |
| 2 | 基本動作するが、頻繁な誤認・手動補正が必要 |
| 3 | 主要ユースケースで利用可能、限定的な修正が必要 |
| 4 | 主要ユースケースで安定し、少数の修正で済む |
| 5 | 評価セットで高い適合性を示し、目標値を満たす |

上記はレビュー用の**定性的な採点ルーブリック**。採点者は根拠となる定量指標、サンプルID、失敗例を併記する。未測定項目は`null`とし、0点を付けない。

#### VLM（画像からSE候補を作る用途）の重み付き評価

| 評価項目 | 重み | 測定・レビュー観点 |
|---|---:|---|
| 観測事実の正確性 | 25% | 画像にある対象・情景を誤認しない |
| 音源候補の妥当性 | 20% | 対象に対応するSE候補の適合率・網羅性 |
| 推測の明示と抑制 | 15% | 音や動作を観測事実として断定しない |
| 構造化出力の安定性 | 15% | `ImageAnalysis`スキーマの検証成功率 |
| 応答速度 | 10% | 同一環境でのレイテンシ中央値 |
| メモリ・導入容易性 | 10% | ピークメモリ、ランタイム導入難度 |
| 領域・Focusへの追従 | 5% | 指定した対象を説明できるか |
| **合計** | **100%** | |

計算式: `総合点（100点満点） = Σ(各項目の0〜5点 × 重み[%] ÷ 5)`。未測定項目がある場合は**総合点を算出せず「評価未完了」**とする。実測値を0〜5点に変換する閾値は、評価開始前にハードウェアと品質目標に応じて固定する。

**採用ゲート（採点とは別）**: 必須機能が動作し、対象ハードウェアで実行でき、商用実行・配布形態に対するライセンス審査が完了していること。高得点でもライセンス未承認なら採用不可。

### 20.31 モデル別採点表（未測定テンプレート）

**VLM用。すべて未測定であり、架空の点数を記載しない。**

| モデル | 観測25 | SE候補20 | 推測15 | JSON15 | 速度10 | 導入10 | Focus5 | 総合/100 | 判定 |
|---|---|---|---|---|---|---|---|---|---|
| Qwen2.5-VL | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未算出 | 評価待ち |
| InternVL 2.5 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未算出 | 評価待ち |
| LLaVA-NeXT | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未算出 | 評価待ち |
| PaliGemma 2（該当タスク構成） | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未測定 | 未算出 | 評価待ち |

**検出・領域・分類モデルの用途別採点欄**

| モデル | 主指標 | 補助指標 | 実行時間 | ピークメモリ | 統合難度 | ライセンス審査 | 判定 |
|---|---|---|---|---|---|---|---|
| Florence-2 | box精度: 未測定 | caption品質: 未測定 | 未測定 | 未測定 | 未測定 | 未確認 | 保留 |
| Grounding DINO | text-grounding精度: 未測定 | 誤検出: 未測定 | 未測定 | 未測定 | 未測定 | 未確認 | 保留 |
| SAM 2 | mask IoU: 未測定 | 選択対象一致率: 未測定 | 未測定 | 未測定 | 未測定 | 未確認 | 保留 |
| CLIP / OpenCLIP | Top-k適合率: 未測定 | カテゴリ安定性: 未測定 | 未測定 | 未測定 | 未測定 | 未確認 | 保留 |
| YOLO11 | box精度: 未測定 | 誤検出: 未測定 | 未測定 | 未測定 | 未測定 | 未確認 | 保留 |

**採点結果レコード例（値は未測定）**

```json
{
  "evaluationId": "vision-eval-v1",
  "modelId": null,
  "modelRevision": null,
  "role": "VLM",
  "fixtureSetVersion": null,
  "hardwareProfile": null,
  "scoredAt": null,
  "scorer": null,
  "scores": {
    "observationAccuracy": null,
    "soundCandidateQuality": null,
    "inferenceDiscipline": null,
    "schemaStability": null,
    "latency": null,
    "deployment": null,
    "focusAdherence": null
  },
  "totalScore": null,
  "evidenceAssetIds": [],
  "licenseReviewId": null,
  "decision": "Pending"
}
```

### 20.32 用途別推奨構成を実装要件に変換

以下は**推奨構成の実装契約**。各構成はノード・アダプターの組み合わせで表現し、特定モデル名をノードの型に固定しない。

| 要件ID | 用途 | 必須ノード・処理 | 入出力契約 | UIとエラー条件 | 受け入れ基準 |
|---|---|---|---|---|---|
| UC-01 | 画像全体からSE提案 | Image Input → VLM Analyzer → Sound Description → Audio Generator | `ImageRef → ImageAnalysis → SoundCandidate[] → AudioAssetRef` | Analyze/Generate分離、観測・推測表示、モデル未導入エラー | 画像1枚から候補を編集して生成・書き出し可能 |
| UC-02 | 特定物体からSE | Detector → 対象選択 → VLM → Sound Description | `Detection[] → Region → ImageAnalysis → SoundCandidate[]` | 矩形選択・元画像座標変換・未検出時の手動領域 | 選択物体のみをFocusに含めて再解析できる |
| UC-03 | テキスト指定音源の検索 | Grounding Adapter → 対象選択 → VLM | `ImageRef + Query → Detection[] → Region` | Query編集、0件時の再指定、誤検出修正 | 指定語の候補ボックスを選択・修正できる |
| UC-04 | 精密領域指定 | Segmentation Adapter → Mask/Crop → VLM | `ImageRef + Point/Box → MaskRef → ImageSelection` | マスクプレビュー、Undo/Redo、領域不正エラー | マスクを保持してVLMに対象領域を渡せる |
| UC-05 | 固定SEカテゴリ提案 | Embedding Adapter → Category Ranker → Sound Description | `ImageRef + CategoryText[] → RankedCategory[]` | Top-k表示、スコアを確率と表示しない | 候補カテゴリを選択し手動Promptへ変換できる |
| UC-06 | 複数VLM比較 | Model Comparison → 複数Vision Adapter | `EvaluationInput → EvaluationResult[]` | 同一fixture、各ジョブ独立、失敗モデルの分離 | モデル別の出力・時間・メモリ・スキーマ結果を比較可能 |
| UC-07 | 既知物体の高速選択 | Object Detector → 対象選択 → VLM | `ImageRef → Detection[] → Region` | 対応カテゴリ表示、ライセンス未承認モデルの配布拒否 | 既知物体の候補を選択してVLMへ渡せる |

#### UC-01：基本画像→SE生成（必須・Phase 1）
- **機能**: 画像検証、VLM解析、SoundCandidate生成、編集、明示的Generate、音声検証、アセット化、DSP接続。
- **例外**: 解析失敗時は手動Promptへ移行可能。SE生成失敗時は前回の正常アセットを保持。
- **テスト対応**: FT-001〜FT-008、FT-013〜FT-020、FT-024〜FT-026、FT-037〜FT-038。

#### UC-02・UC-03：対象物体の選択（Phase 2）
- **機能**: `Detection`型（`label`, `box`, `score`, `modelId`）、候補一覧、画像上のボックス表示、ユーザー修正、正規化座標で保存。
- **例外**: 検出0件は空候補として扱い、手動領域選択を可能にする。スコアは確率として表示しない。
- **テスト追加**: `Given` 複数物体の固定画像、`When` 物体を選択、`Then` 指定RegionとVLM入力Cropが一致。

#### UC-04：精密領域選択（Phase 3）
- **機能**: `MaskRef`の保存、座標系変換、領域プレビュー、Undo/Redo、マスクなし時の矩形フォールバック。
- **例外**: マスクが空・画像サイズと不一致なら解析を停止し、再選択を促す。
- **テスト追加**: `Given` 固定マスク、`When` Cropを生成、`Then` 対象領域と背景の扱いが指定ポリシーに一致。

#### UC-05：カテゴリランキング（Phase 3）
- **機能**: カテゴリ辞書ID・版、画像とテキスト候補の埋め込み、Top-k順位、テンプレートによるSoundSpec変換。
- **例外**: カテゴリ辞書が空なら実行拒否。異なるモデルのスコアを直接比較しない。
- **テスト追加**: `Given` 固定画像とカテゴリ辞書、`When` ランキング、`Then` 候補IDと順位がモック期待値に一致。

#### UC-06：モデル比較（Phase 4）
- **機能**: 同一fixture・同一Focus・モデル別アダプター、独立jobId、結果表、実行環境・リビジョンの記録、採点表への転記。
- **例外**: 1モデル失敗しても他モデル結果を破棄しない。未測定を0点にしない。
- **テスト追加**: `Given` 2つのモックVLM、`When` 比較実行、`Then` モデル別の結果とエラーが独立して記録される。

#### UC-07：既知物体の高速検出（Phase 4・任意）
- **機能**: 対応カテゴリ一覧、検出矩形、対象選択、VLMへのCrop接続。
- **採用条件**: 商用実行とモデル重み再配布の審査完了。YOLO11に固定せず代替Detectorを許可する。

### 20.33 非機能要件・採用判定・追加受け入れテスト

- **モデル差し替え**: Vision Adapterは`capabilities`で対応タスクを宣言し、ノード・UIは非対応機能を無効化する。
- **再現性**: 評価には画像ハッシュ、Region、Focus、モデルID/リビジョン、推論設定、ハードウェア、実行日時を保存する。
- **性能**: 固定閾値を根拠なく設定しない。対象PCの実測後、用途ごとに許容レイテンシ・メモリ上限をADRで決定する。
- **品質**: 画像の観測と音の推測を区別し、推測に根拠種別を残す。音が推定できない画像では候補0件も正常に扱う。
- **権利**: 第18章の個別ライセンス台帳に商用実行・再配布の確認記録がないモデルは商用配布物へ同梱しない。
- **ジョブ**: 解析・比較・SE生成を非同期実行し、`jobId`と入力ハッシュで競合を防ぐ。

| テストID | Given | When | Then |
|---|---|---|---|
| MT-001 | VLM評価fixtureと期待観測ラベルがある | Qwen2.5-VLアダプターをモック実行 | `ImageAnalysis`がスキーマに準拠し観測/推測が分離される |
| MT-002 | 同一画像と2つのVLMモックがある | 比較評価を実行 | 両モデルの結果・ジョブID・実行条件が独立して保存される |
| MT-003 | 検出対象が0件の画像がある | Detectorを実行 | 手動Region指定に切り替えられ、SE生成を勝手に開始しない |
| MT-004 | 有効な矩形領域がある | VLMへCropを渡す | 座標変換後の対象領域が元画像の選択と一致する |
| MT-005 | セグメンテーション結果が空である | Maskを確定しようとする | 入力エラーを表示し解析を開始しない |
| MT-006 | カテゴリ辞書とランキング結果がある | Sound Descriptionへ渡す | 候補順位とスコアの出所が保持され、確率表示されない |
| MT-007 | 評価項目が1つ未測定である | 総合点を計算 | `totalScore=null`となり「評価未完了」と表示される |
| MT-008 | 全7項目の採点が0〜5で揃う | 重み付き総合点を計算 | 指定式に従い0〜100の範囲で算出される |
| MT-009 | 高得点だがライセンス未確認のモデルがある | 商用配布ビルドを実行 | スコアに関係なく同梱が拒否される |
| MT-010 | 2モデルのうち片方のRuntimeが失敗する | 比較を実行 | 成功モデルの結果は保持し、失敗モデルだけエラーを記録する |

**実装順序**: UC-01 → UC-02 → UC-03/UC-04/UC-05 → UC-06 → UC-07。UC-07は必須ではない。第20.14〜20.29節のモデルレビューは参考情報、第20.30〜20.33節の評価・実装契約は採用判断と実装の基準とする。

### 20.34 画像認識モデルの無料利用・費用・商用利用の整理

> **確認状況（2026-12-13）**: 以下は公開モデルの代表的な利用形態に基づく**暫定的な費用評価**。この改訂時点で各配布元の最新の料金・利用規約・個別モデルカードをオンライン照合できていない。**無料で入手できること、商用利用できること、モデル重みを製品へ再配布できることは別問題**。採用前に第18章の個別ライセンス台帳と公式配布元で確認すること。

#### 「無料」の4つの意味

1. **モデルのダウンロード料金**: 公開重みを無償で取得できるか。アカウント登録・規約同意が必要な場合がある。
2. **ローカル推論料金**: モデル提供者への従量課金なしで、自分のPCで実行できるか。GPU購入費、電気代、ストレージ、保守費は別。
3. **クラウド/API利用料金**: 同じモデルでもホスティング事業者やAPI経由では有料・無料枠制限付きの場合がある。
4. **商用利用・再配布条件**: 無償提供でも、表示義務、利用規模制限、禁止用途、ソース公開義務、商用契約があり得る。

#### 候補別の費用・利用条件（暫定）

| モデル | 公開モデルの無償入手 | ローカル推論のモデル利用料 | 商用利用・再配布の注意 | K-SFX-Graphへの評価 |
|---|---|---|---|---|
| **Qwen2.5-VL** | 代表的な公開重みは無償入手候補 | 自前実行なら通常は従量モデル利用料なし | 個別サイズ・版のLICENSEと重み再配布条件を確認 | **無料ローカル画像理解の第一候補** |
| **Florence-2** | 代表的な公開重みは無償入手候補 | 自前実行なら通常は従量モデル利用料なし | 対象チェックポイントのライセンス表示・再配布条件を確認 | **無料の物体検出・キャプション候補** |
| **InternVL 2.5** | 公開重みの無償入手候補あり | 自前実行なら通常は従量モデル利用料なし | コード・重み・ベースLLMの条件が異なる場合がある | 比較用候補、導入前に権利確認 |
| **LLaVA-NeXT** | 公開重みの無償入手候補あり | 自前実行なら通常は従量モデル利用料なし | ベースLLM・vision tower・派生重みを別々に確認 | 比較用候補 |
| **PaliGemma 2** | 公開重みの無償入手候補あり | 自前実行なら通常は従量モデル利用料なし | Gemma利用条件・規約同意・再配布条件を確認 | タスク特化の条件付き候補 |
| **Grounding DINO** | 代表的な公開重みは無償入手候補 | 自前実行なら通常は従量モデル利用料なし | コードと重みの条件を個別確認 | 指定物体検出の追加候補 |
| **SAM 2** | 代表的な公開重みは無償入手候補 | 自前実行なら通常は従量モデル利用料なし | コード・重み・依存コンポーネントの条件を確認 | 領域分割の追加候補 |
| **CLIP / OpenCLIP** | 公開重みの無償入手候補あり | 自前実行なら通常は従量モデル利用料なし | 個別チェックポイントのライセンスを確認 | 固定SEカテゴリの検索候補 |
| **YOLO11（Ultralytics）** | 公開コード・重みを無償利用できる形態がある | 自前実行なら通常は従量モデル利用料なし | **AGPL-3.0またはEnterprise契約**。クローズドソース商用統合では慎重に判断 | 無料＝商用閉源製品に自由に同梱可能、ではない |

※「無償入手候補」は**今回の個別チェックポイントについて無償配布を実際に確認済みという意味ではない**。公式モデルカードの配布可否・条件・リビジョンを採用時に確認する。

#### K-SFX-Graphの推奨運用

- **初期実装**: Qwen2.5-VLをローカルで画像説明に使い、Florence-2は物体選択が必要になった段階で追加する。
- **実行方式**: `Local Model`を既定の候補とし、クラウドAPIを使う場合は別Providerとして料金・無料枠・送信先・同意を表示する。
- **モデル配布**: 本体に重みを無条件に同梱しない。ユーザーによる別途導入・アプリからの初回ダウンロード・同梱を区別し、方式ごとにライセンスを審査する。
- **費用UI**: `モデル利用料: 無料/有料/未確認`、`ローカル/クラウド`、`追加費用の可能性`、`ライセンス確認状態`を別フィールドとして表示する。
- **不確実性**: VRAM要件・速度・GPU対応はモデルサイズ、量子化、OS、Runtimeで変わるため、実測前に固定値を断定しない。

#### モデル費用メタデータ（提案）

```json
{
  "modelId": "example-model-id",
  "revision": null,
  "distributionCost": "NeedsReview",
  "localInferenceProviderFee": "NeedsReview",
  "cloudPricing": null,
  "requiresAccount": null,
  "requiresTermsAcceptance": null,
  "commercialUseStatus": "NeedsReview",
  "redistributionStatus": "NeedsReview",
  "pricingSourceUrl": null,
  "licenseSourceUrl": null,
  "verifiedAt": null
}
```

- `distributionCost`は`Free` / `Paid` / `Conditional` / `NeedsReview`。
- `localInferenceProviderFee`は`None` / `Paid` / `NeedsReview`。`None`でもハードウェア・電力・保守コストはゼロではない。
- `cloudPricing`はProvider別に料金単位、無料枠、上限、最終確認日を記録する。無料枠があっても恒久無料と表示しない。
- `pricingSourceUrl`と`verifiedAt`が未設定なら、UIで「料金未確認」と明示する。

#### 追加受け入れテスト

| ID | Given | When | Then |
|---|---|---|---|
| CT-001 | ローカル公開モデルの料金が未検証 | モデル一覧を表示 | 「無料確定」と表示せず「料金未確認」を示す |
| CT-002 | ローカルモデルと有料APIモデルが登録済み | Providerを切り替える | 実行場所、料金区分、データ送信先が更新される |
| CT-003 | モデルのダウンロードは無料だが再配布は未承認 | 商用配布ビルドを実行 | 重みの同梱を拒否する |
| CT-004 | APIに無料枠と従量課金がある | API設定を開く | 無料枠・上限・課金条件を区別して表示する |
| CT-005 | ユーザーがローカル実行を選択 | SE用画像を解析する | 明示的に外部APIを選ばない限り画像を外部送信しない |

**確認先**: 各モデルの公式URLは第18.2節・第20.29節を参照。料金についてはモデル提供者の配布ページと、実際に選択するホスティング/API事業者の公式料金ページを別々に記録する。

### 20.35 公式ライセンス・無料利用条件のモデル別確認表

> **検証状況**: この環境では公式サイトの最新原文を直接取得できないため、以下は公式確認先を付けた**暫定台帳**である。確認日は全件「未確認」、公式URLは照合先であり閲覧済み証跡ではない。ライセンスの種類は代表的な配布形態に基づく情報であり、採用する正確なチェックポイントでの再確認を必須とする。商用利用と重みの再配布は独立に審査する。

| モデル | 代表的なライセンス・規約（要原文照合） | 無料ローカル利用の見込み | 商用利用・同梱時の重要条件 | 公式確認先 | 確認日 |
|---|---|---|---|---|---|
| Qwen2.5-VL | 公開チェックポイントにApache-2.0の例 | 公開重みの自己実行は通常モデル従量課金なし | 個別サイズ・派生版のLICENSE、NOTICE、重みの配布条件 | https://huggingface.co/collections/Qwen/qwen25-vl | 未確認 |
| Florence-2 | 代表的なMicrosoft公開モデルはMIT | 同上 | モデルカードと重み、著作権・ライセンス表示 | https://huggingface.co/microsoft/Florence-2-base | 未確認 |
| InternVL 2.5 | コード・重み・ベースLLMで異なる可能性 | 公開重みの自己実行は通常従量課金なし | 個別モデルカード・ベースLLM・派生条件 | https://github.com/OpenGVLab/InternVL | 未確認 |
| LLaVA-NeXT | コードとベースモデルのライセンスが別 | 同上 | Llama系等のベースLLM、vision tower、追加重み | https://github.com/LLaVA-VL/LLaVA-NeXT | 未確認 |
| PaliGemma 2 | Gemma Terms of Use等 | 無償入手できる公開モデルの候補 | 規約同意、禁止用途、配布時の条件 | https://ai.google.dev/gemma/terms | 未確認 |
| Grounding DINO | 代表的な公式コードはApache-2.0 | 公開重みの自己実行は通常従量課金なし | 重みと依存コンポーネントの別条件 | https://github.com/IDEA-Research/GroundingDINO | 未確認 |
| SAM 2 | 代表的な公式公開物はApache-2.0 | 同上 | チェックポイント・依存物・NOTICE | https://github.com/facebookresearch/sam2 | 未確認 |
| CLIP / OpenCLIP | 代表的なコードはMIT | 同上 | 個別重み・学習済みチェックポイントの別条件 | https://github.com/openai/CLIP / https://github.com/mlfoundations/open_clip | 未確認 |
| YOLO11 | UltralyticsのAGPL-3.0 / Enterprise | AGPL等の条件下で無償利用の形態あり | 閉源商用アプリではAGPL義務または商用契約の確認が重要 | https://www.ultralytics.com/license | 未確認 |

**確認時の記入項目**: 正式モデルID、固定リビジョン、コードLICENSE URL、重みLICENSE URL、原文の該当条項、確認日、確認者、無料ダウンロード可否、ローカル実行料金、商用実行可否、再配布可否、表示義務、利用規模制限、証跡保存先。第18章の個別シートと紐づける。

### 20.36 ローカル実行のPCスペック目安

以下は**推論方式・量子化・入力解像度に大きく依存する概算の計画値**であり、各モデルの公式最低要件・実測値ではない。数値はモデルの選択と導入計画に使う暫定的なメモリ予算。GPUのVRAMとシステムRAMは別々に確保する。推論時はモデル重み以外に画像テンソル、KVキャッシュ、ランタイム等の領域が必要。

| モデル・構成 | GPU VRAM計画目安 | システムRAM計画目安 | 推奨する実行環境・注意 |
|---|---|---|---|
| Qwen2.5-VL 3B（4bit等） | 約4〜8GB以上 | 16GB以上 | 小型VLMの試験開始点。Runtimeと画像サイズ次第で増減 |
| Qwen2.5-VL 7B（4bit等） | 約8〜12GB以上 | 16〜32GB | 品質重視の候補。長い出力・高解像度は追加メモリが必要 |
| Qwen2.5-VL 7B（FP16/BF16等） | 約16〜24GB以上 | 32GB以上 | 重みだけで約14GB級、実行時の余裕が必要 |
| Florence-2 base / large | 約4〜8GB以上を初期予算 | 16GB以上 | モデルサイズ・タスクに応じて縮小可能な場合あり |
| InternVL 2.5 | **サイズ依存・一律提示不可** | 16〜64GB以上を構成別に検討 | 小型版から大型版まで幅広い。モデルID選定後に実測 |
| LLaVA-NeXT | 約8〜24GB以上を構成別に検討 | 16〜32GB以上 | ベースLLM・量子化・vision towerに依存 |
| PaliGemma 2 | 約6〜16GB以上を構成別に検討 | 16〜32GB以上 | サイズと解像度・精度による |
| Grounding DINO | 約4〜8GB以上を初期予算 | 16GB以上 | 画像解像度とバックボーンに依存 |
| SAM 2 | 約4〜12GB以上を初期予算 | 16〜32GB | モデルサイズ・画像/動画モードで変動 |
| CLIP / OpenCLIP | 約2〜6GB以上を初期予算 | 8〜16GB | バックボーンとバッチサイズに依存 |
| YOLO11 | 約2〜8GB以上を初期予算 | 8〜16GB | n/s/m/l/xなどのサイズと入力解像度に依存 |

**推奨開発PC（K-SFX-Graphの初期検証用）**
- OS: WindowsまたはLinuxの64bit環境（Rust/Tauriと選択したAI Runtimeの対応状況を確認）。
- CPU: 比較的新しい6〜8コア級を目安。CPUのみでも動作するモデルはあるが、生成待ち時間が大きくなる可能性がある。
- RAM: **32GB推奨**。小型モデルのみなら16GBから試験可能。
- GPU: NVIDIA GPU等、選択Runtimeが対応するGPU。**VRAM 12GB程度を推奨開始点**、7B非量子化や複数モデル同時ロードにはより大容量が必要。
- ストレージ: SSD、モデル・キャッシュ・生成結果用に**少なくとも30〜100GB程度の空き容量を計画**。導入モデル数に応じて増やす。
- CPU実行・Apple Silicon・AMD GPUは対応Runtimeと量子化形式を個別検証し、GPU対応を一律に保証しない。
- 複数モデルを同時常駐させるとVRAMを合算して必要になるため、初期実装は**モデルの順次ロード/アンロード**を推奨する。

**実測記録**: `modelId`, `revision`, `quantization`, `runtime`, `OS`, `GPU`, `VRAM`, `RAM`, `imageResolution`, `batchSize`, `peakVramMiB`, `peakRamMiB`, `loadTimeMs`, `inferenceTimeMs`, `success`。未測定なら値は`null`。

### 20.37 無料利用・費用・ローカル実行のGiven/When/Then受け入れテスト

| ID | Given | When | Then |
|---|---|---|---|
| CT-006 | `distributionCost=NeedsReview`、公式確認日が空のモデルがある | モデル一覧を表示する | 無料確定と表示せず「料金未確認」を表示する |
| CT-007 | `distributionCost=Free`かつ`redistributionStatus=NeedsReview`のモデルがある | 商用配布ビルドを実行する | ダウンロード無料でも重みの同梱を拒否し、ライセンス未承認を記録する |
| CT-008 | `commercialUseStatus=NeedsReview`のモデルがある | 商用実行モードで解析を要求する | 実行を拒否し`LICENSE_NOT_APPROVED`を返す |
| CT-009 | ローカル実行モデルとクラウドAPIモデルがある | Providerを切り替える | 料金区分、外部送信有無、送信先を正しく更新する |
| CT-010 | ローカル実行を選択しネットワーク送信を禁止している | 画像解析を実行する | 外部への画像送信が発生しない |
| CT-011 | GPU VRAMがモデルの必要メモリを満たさないとRuntimeが判定する | 推論開始を要求する | 実行前警告またはOOMエラーを表示し、アプリは異常終了しない |
| CT-012 | モデルが未導入で、ダウンロード元と利用規約が未確認である | Installを押す | 無条件にダウンロードせず、確認が必要な情報を表示する |
| CT-013 | モデルのダウンロードが途中で失敗する | インストールを再試行する | 不完全な重みを導入済みと扱わず、検証済みファイルのみ使用する |
| CT-014 | 2つのモデルが同時にGPUメモリを要求する | 連続して画像解析を実行する | 設定した順次ロード/アンロード方針に従い、OOM時もジョブ状態が整合する |
| CT-015 | モデルIDと量子化方式が固定され、計測モックがある | 推論を実行する | 実行時間・ピークVRAM/RAM・環境情報をモデル評価記録に保存する |
| CT-016 | API無料枠の残量が不明である | 料金情報を表示する | 「無制限無料」と表示せず、無料枠と従量課金の確認が必要と示す |
| CT-017 | `requiresTermsAcceptance=true`で同意記録がない | モデル導入を開始する | 規約確認・同意の操作を要求し、同意なしに導入しない |
| CT-018 | 商用利用承認済みだが再配布は禁止のモデルがある | ローカルでの実行と商用配布ビルドをそれぞれ行う | 承認済みの実行は許可し、重みの同梱のみ拒否する |

**テスト方法**: ライセンス・料金情報は固定fixtureで注入し、ネットワーク遮断・ディスク容量不足・OOMはモックRuntimeで再現する。実機テストではハードウェア別のメモリ・レイテンシを記録する。CT-006〜CT-018は仕様上のテスト定義であり、実行済みではない。

### 20.38 モデル別PCスペック比較・導入判断表

> **評価条件**: 静止画像1枚、バッチ1、ローカル推論を想定。VRAM/RAMは実測値や公式最低要件ではなく**余裕を含めた暫定計画目安**。モデルのバージョン、量子化、画像解像度、コンテキスト長、Runtime、GPUで変化する。速度の絶対値は実機計測まで未定義とする。特にモデル系列のサイズが未確定の場合は数値を確定しない。

| モデル・推奨構成 | VRAM計画目安 | RAM計画目安 | GPUなし | PC負荷の相対目安 | 推奨用途・判断 |
|---|---:|---:|---|---|---|
| **Qwen2.5-VL 3B / 4bit** | 4〜8GB | 16GB以上 | Runtime対応なら可能だが低速になり得る | 中 | **低コストの画像説明第一候補** |
| **Qwen2.5-VL 7B / 4bit** | 8〜12GB | 16〜32GB | 可能な構成あり、速度は要検証 | 中〜高 | 画像理解品質を比較する候補 |
| **Qwen2.5-VL 7B / FP16等** | 16〜24GB | 32GB以上 | 現実的な速度は要検証 | 高 | 大容量GPUでの比較用 |
| **Florence-2 base** | 2〜4GBを試験開始目安 | 8〜16GB | 対応Runtimeなら可能 | 低〜中 | **物体検出・キャプション** |
| **Florence-2 large** | 4〜8GBを試験開始目安 | 16GB以上 | 対応Runtimeなら可能 | 中 | 領域選択の品質比較 |
| **InternVL 2.5** | モデルサイズ次第。小型でも要実測 | 16〜64GB以上を構成別に検討 | 小型構成で検討可能 | 中〜非常に高 | 複雑なシーンの比較用 |
| **LLaVA-NeXT** | 8〜24GBを構成別に検討 | 16〜32GB以上 | 対応構成あり、低速の可能性 | 中〜高 | VLMアダプター比較 |
| **PaliGemma 2** | 6〜16GBを構成別に検討 | 16〜32GB以上 | 対応構成あり | 中〜高 | タスク特化の認識 |
| **Grounding DINO** | 4〜8GBを試験開始目安 | 16GB以上 | 対応構成あり | 中 | 指定物体の領域検出 |
| **SAM 2** | 4〜12GBを試験開始目安 | 16〜32GB | 対応構成あり | 中〜高 | 精密な領域分割 |
| **CLIP / OpenCLIP** | 2〜6GBを試験開始目安 | 8〜16GB | 対応構成あり | 低〜中 | 固定SEカテゴリの候補検索 |
| **YOLO11 n/s系** | 2〜4GBを試験開始目安 | 8〜16GB | 対応構成あり | 低 | 既知物体の高速検出。ライセンス要注意 |
| **YOLO11 m/l/x系** | 4〜12GB以上を構成別に検討 | 16GB以上 | 対応構成あり | 中〜高 | 高負荷の検出比較。ライセンス要注意 |

※Florence-2 baseやYOLO11 n/sの目安は第20.36節のシリーズ全体向け保守的予算をサイズ別に細分化した**試験開始値**であり、動作保証ではない。InternVL・LLaVA・PaliGemmaは具体的なモデルID未選定のため広い範囲で表記する。

#### PC構成別の推奨モデル

| PC区分 | 構成目安 | 最初に試すモデル | 注意点 |
|---|---|---|---|
| **A: GPUなし・省コスト** | RAM 16〜32GB、SSD | Florence-2 base、CLIP/OpenCLIP、小型検出モデル | CPU対応Runtimeを確認。推論時間は要実測 |
| **B: エントリーGPU** | VRAM 6〜8GB、RAM 16〜32GB | Qwen2.5-VL 3B量子化、Florence-2 | モデル同時常駐を避け、画像解像度を制限 |
| **C: 推奨開発PC** | VRAM 12GB、RAM 32GB、SSD | Qwen2.5-VL 3B/7B量子化、Florence-2、Grounding DINO | 7B量子化はRuntime・画像サイズ次第。順次ロード推奨 |
| **D: 高性能PC** | VRAM 16〜24GB以上、RAM 32〜64GB | Qwen2.5-VL 7B高精度、SAM 2、複数VLM比較 | 複数モデル同時ロード時は合計メモリを計測 |

#### K-SFX-Graph向けの導入優先順位

1. **まずFlorence-2 base**: 物体検出・画像キャプションを比較的軽い構成で確認する。
2. **次にQwen2.5-VL 3B量子化**: 画像の意味理解とSE候補抽出を検証する。
3. **VRAM 12GB級ならQwen2.5-VL 7B量子化**: 3Bと品質・速度・メモリを同じ画像セットで比較する。
4. **領域選択が必要になったらGrounding DINO / SAM 2**: 追加ロードによるピークVRAMと待ち時間を測定する。
5. **複数VLM比較は最後**: InternVL、LLaVA-NeXT、PaliGemma 2のモデルIDを固定してから計測する。

#### 実測時の比較条件と記録

- 同一画像セット、同一解像度、バッチ1、同一PC、同じ量子化条件（対応する場合）で比較する。
- 初回ロード時間とウォームアップ後の推論時間を分け、3回以上の中央値・ピークVRAM/RAM・失敗率を記録する。
- **速度・メモリ・精度を一つの点数に混ぜず**、第20.30〜20.31節の評価表に用途別に記録する。
- GPUなし、VRAM不足、モデル未導入、非対応Runtimeのケースは、実行失敗とモデル品質評価を区別する。
- ローカル実行が無料でも、GPU・電力・SSD容量などの費用は別に見積もる。

#### 追加受け入れテスト（Given / When / Then）

| ID | Given | When | Then |
|---|---|---|---|
| PT-001 | PCのVRAMが8GBで、モデルの必要VRAMが未測定 | モデル選択画面を開く | 動作保証を表示せず、計画目安と未測定を区別する |
| PT-002 | 同一画像と3B/7Bの比較用モックがある | 比較推論を実行する | モデルごとのロード時間・推論時間・ピークメモリを別々に記録する |
| PT-003 | 2モデルの同時ロードで予算超過が予測される | 2つ目のモデルをロードする | 順次ロード/アンロードを適用するか明示的な警告を出す |
| PT-004 | GPUがなくCPU対応Runtimeが選択されている | Florence-2 baseを実行する | CPU実行モードとしてジョブが管理され、GPU必須と誤表示しない |
| PT-005 | モデルID・量子化・入力解像度が異なる計測結果がある | 比較表を表示する | 条件差を表示し、無条件の速度順位を確定しない |
| PT-006 | 7BモデルがOOMで失敗し、前回の3B生成結果がある | 7B推論を実行する | OOMを記録し、前回の正常なAudio Assetを保持する |

**公式確認先**: モデルの配布元・モデルカードは第18.2節および第20.35節を参照。必要メモリは各モデルの選択リビジョン・推論Runtime・量子化方式について公式推奨条件と実機計測を照合して確定する。

### 20.39 PCスペック別モデル構成の実装要件

> 本節は20.36・20.38節の概算予算を実装要件に変換する。ハードウェアの推奨値は**公式最低要件でも動作保証でもない**。モデルID、量子化、推論Runtime、画像解像度に応じた実測値を優先する。

#### PCプロファイルと自動選択

| ID | 判定目安 | 初期推奨モデル | 必須実装動作 | フォールバック |
|---|---|---|---|---|
| HW-A | GPUなし、RAM 16GB以上 | Florence-2 base、軽量CLIP | CPU対応Runtimeのみ表示し、推論を非同期実行 | 手動プロンプト入力 |
| HW-B | VRAM 6〜8GB、RAM 16GB以上 | Qwen2.5-VL 3B量子化、Florence-2 | 1モデルずつロード、画像解像度制限、メモリ警告 | Florence-2または手動入力 |
| HW-C | VRAM 12GB前後、RAM 32GB以上 | Qwen2.5-VL 3B/7B量子化、Florence-2 | モデル切替・アンロード・メモリ計測 | 7B失敗時に3Bへ切替提案 |
| HW-D | VRAM 16〜24GB以上、RAM 32〜64GB | Qwen2.5-VL 7B、SAM 2、比較用VLM | 複数モデル比較、ジョブごとのリソース予約 | 順次実行・量子化版への切替 |

- `HW-A`〜`HW-D`は**推奨UIプロファイル**であり、モデルの起動可否をVRAMだけで確定しない。
- RAMが不足するPCや未知のGPUでは`Custom/Unknown`を表示し、ユーザーが対応モデルを手動選択できる。
- CPU命令セット、OS、GPUドライバー、Runtime互換性、ディスク空き容量も事前検証する。
- モデル選択後にアダプターの実測/公開メタデータと照合し、`Supported` / `Warning` / `Unsupported` / `Unknown`を表示する。`Unknown`を`Supported`に自動変換しない。

#### 実装契約

| 要件ID | 機能 | 入力 | 出力・動作 | エラー/例外 |
|---|---|---|---|---|
| HW-REQ-01 | PC情報検出 | OS、CPU、RAM、GPU、VRAM、空きディスク | `HardwareProfile`を生成 | 取得不可の項目は`null`、推測しない |
| HW-REQ-02 | モデル適合判定 | `HardwareProfile`、`ModelRuntimeRequirement` | 適合状態・理由・警告 | Runtime非対応は`Unsupported` |
| HW-REQ-03 | モデル推奨 | PCプロファイル、タスク、導入済みモデル | 優先候補一覧とフォールバック | ライセンス未承認は商用利用候補から除外 |
| HW-REQ-04 | メモリ予算管理 | VRAM/RAM予算、ロード済みモデル | 順次ロード・アンロード・予約 | OOM時にジョブ失敗、アプリ継続 |
| HW-REQ-05 | モデル導入 | モデルID・revision・URL・サイズ・hash | ダウンロード検証後に登録 | 容量不足/破損時は未導入状態を維持 |
| HW-REQ-06 | 性能計測 | 実行ジョブと環境情報 | ロード時間・推論時間・ピークRAM/VRAM | 計測不可は`null`、0と区別 |
| HW-REQ-07 | フォールバック | OOM/Runtime非対応/モデル未導入 | 軽量モデル・CPU・手動入力を提案 | ユーザー操作なしに別モデルで生成しない |

#### データ型（提案）

```ts
type HardwareProfile = {
  os: string;
  cpuModel?: string;
  cpuLogicalCores?: number;
  cpuArchitecture?: string;
  ramTotalMiB?: number;
  gpus: Array<{ name: string; vendor?: string; vramTotalMiB?: number; driverVersion?: string }>;
  diskFreeMiB?: number;
};

type ModelRuntimeRequirement = {
  modelId: string;
  revision: string;
  quantization?: string;
  runtimeId: string;
  supportedOS: string[];
  supportedDevices: Array<'CPU' | 'GPU'>;
  estimatedRamMiB?: number;
  estimatedVramMiB?: number;
  modelDownloadMiB?: number;
  source: 'Measured' | 'Official' | 'Estimated' | 'Unknown';
};

type CompatibilityResult = {
  status: 'Supported' | 'Warning' | 'Unsupported' | 'Unknown' | 'Blocked';
  reasons: string[];
  fallbackModelIds: string[];
};
```

**判定の順序**: (1) OS/Runtime互換性 → (2) モデルの導入・ライセンス状態 → (3) ディスク容量 → (4) RAM/VRAM予算 → (5) 実行提案。VRAMの空き容量は他プロセスで変化するため、起動前判定は保証ではない。

### 20.40 モデル別CPU・RAM・ストレージ比較

> CPU欄は**開発PCで試験を開始するためのコア数目安**であり、モデルの公式必要CPUコア数ではない。ストレージは**重みと関連ファイルの仮の予算範囲**で、モデルサイズ・精度・量子化・追加依存物で大きく変わる。空き容量には一時ダウンロードとキャッシュ用の余裕を別途確保する。すべて未実測。

| モデル・構成 | CPU計画目安 | RAM計画目安 | モデル保存容量の仮予算 | 注意点 |
|---|---|---|---|---|
| Qwen2.5-VL 3B / 4bit | 6コア級 | 16GB以上 | 3〜8GB | 量子化形式・画像処理ファイルを含むか確認 |
| Qwen2.5-VL 7B / 4bit | 6〜8コア級 | 16〜32GB | 5〜12GB | KVキャッシュと画像入力でRAM増加 |
| Qwen2.5-VL 7B / FP16等 | 8コア級 | 32GB以上 | 15〜25GB | 精度・重み形式による |
| Florence-2 base | 4〜6コア級 | 8〜16GB | 1〜4GB | CPU推論はRuntime依存 |
| Florence-2 large | 6コア級 | 16GB以上 | 2〜6GB | 追加ライブラリ容量を別計上 |
| InternVL 2.5 | 6〜12コア級を構成別検討 | 16〜64GB以上 | モデルID未選定のため未確定 | サイズ幅が大きく単一予算不可 |
| LLaVA-NeXT | 6〜8コア級 | 16〜32GB以上 | 8〜30GB | ベースLLM・vision towerを含めて計算 |
| PaliGemma 2 | 6〜8コア級 | 16〜32GB以上 | 5〜20GB | チェックポイント・精度による |
| Grounding DINO | 4〜6コア級 | 16GB以上 | 1〜6GB | バックボーン・重みに依存 |
| SAM 2 | 6〜8コア級 | 16〜32GB | 1〜8GB | 静止画像/動画モードでメモリ差 |
| CLIP / OpenCLIP | 4〜6コア級 | 8〜16GB | 1〜6GB | バックボーン別に変動 |
| YOLO11 n/s | 4〜6コア級 | 8〜16GB | 1〜3GB | 重み自体よりRuntimeの容量が支配的な場合あり |
| YOLO11 m/l/x | 6〜8コア級 | 16GB以上 | 1〜6GB | モデルサイズ・精度で変動 |

**ストレージ予算の計算**: `必要空き容量 = 重み + Runtime/依存物 + ダウンロード一時領域 + キャッシュ + 生成音声 + 安全余裕`。ダウンロード時の一時領域を考慮し、重み容量と同程度の追加空きを計画する。複数モデルを導入する場合は容量を合算する。上表の数値は容量保証や公式配布サイズではない。

### 20.41 PCプロファイルのGiven/When/Then受け入れテスト

| ID | Given | When | Then |
|---|---|---|---|
| HT-001 | GPUなし・RAM16GBの固定HardwareProfile | モデル候補を表示 | HW-A候補とCPU互換性の警告が表示される |
| HT-002 | VRAM8GB・RAM16GB、3B量子化対応Runtime | モデルを選択 | HW-Bとして順次ロードを提案し、動作保証と表示しない |
| HT-003 | VRAM12GB・RAM32GB、3Bと7Bのモデル情報 | モデル比較を開く | 両モデルのメモリ予算と実測有無を区別して表示する |
| HT-004 | GPU情報の取得に失敗した | PC情報を検出 | VRAMを`null`で保存し、`Unknown`と表示する |
| HT-005 | ディスク空きが必要容量未満 | モデルをインストール | 容量不足を表示し、未完成重みを導入済みにしない |
| HT-006 | 2モデルの同時ロードがVRAM予算を超える | 2つ目をロード | 既存モデルのアンロードか実行延期を提案する |
| HT-007 | 7B推論がOOMになり3Bモデルが利用可能 | エラーを受信 | 3Bへの切替を提案し、自動でモデルを変更しない |
| HT-008 | CPUのみ対応するRuntimeがある | CPU推論を開始 | GPUなしを理由に一律拒否せずジョブ状態を管理する |
| HT-009 | モデルのメモリ目安が未測定 | 適合判定を実行 | `Unknown`または警告を返し、確実に動作すると表示しない |
| HT-010 | 同一モデルの量子化違いが登録されている | 容量とRAMを比較 | 各revision/量子化ごとの予算と根拠を区別する |
| HT-011 | 実行時間・ピークRAMが計測できない | 評価結果を保存 | 計測値を`null`とし0ms/0MiBとして記録しない |
| HT-012 | 商用利用は未承認だがハードウェア適合のモデルがある | 商用モードの推奨一覧を表示 | 性能適合のみで採用せずライセンス未承認を明示する |

**実装優先順位**: HW-REQ-01/02 → HW-REQ-03 → HW-REQ-04/05 → HW-REQ-06/07。ハードウェア適合性とライセンス適合性は別々に判定する。テストは固定HardwareProfileとモックRuntimeで自動化し、実機の性能計測は別に実施する。

### 20.42 モデル別要件の横断比較表（実装判定用）

> **暫定計画値**: 以下は第20.38・20.40節をまとめた初期予算であり、公式最低要件・実測値ではない。CPUは推論の必要最低コア数ではなく開発PCの目安。ストレージはモデル関連ファイルの仮予算で、Runtime、ダウンロード一時領域、キャッシュは別途計上する。

| モデル / 量子化 | CPU目安 | RAM | VRAM | モデル保存容量 | 主な用途 |
|---|---|---|---|---|---|
| Qwen2.5-VL 3B / 4bit | 6コア級 | 16GB以上 | 4〜8GB | 3〜8GB | 画像理解・SE候補 |
| Qwen2.5-VL 7B / 4bit | 6〜8コア級 | 16〜32GB | 8〜12GB | 5〜12GB | 高品質画像理解候補 |
| Qwen2.5-VL 7B / FP16等 | 8コア級 | 32GB以上 | 16〜24GB | 15〜25GB | 高精度比較 |
| Florence-2 base | 4〜6コア級 | 8〜16GB | 2〜4GB | 1〜4GB | キャプション・検出 |
| Florence-2 large | 6コア級 | 16GB以上 | 4〜8GB | 2〜6GB | 検出品質比較 |
| InternVL 2.5 | 構成別に6〜12コア級 | 16〜64GB以上 | モデルID未選定 | モデルID未選定 | 複雑なシーン |
| LLaVA-NeXT | 6〜8コア級 | 16〜32GB以上 | 8〜24GB | 8〜30GB | VLM比較 |
| PaliGemma 2 | 6〜8コア級 | 16〜32GB以上 | 6〜16GB | 5〜20GB | タスク特化 |
| Grounding DINO | 4〜6コア級 | 16GB以上 | 4〜8GB | 1〜6GB | 指定物体検出 |
| SAM 2 | 6〜8コア級 | 16〜32GB | 4〜12GB | 1〜8GB | 領域分割 |
| CLIP / OpenCLIP | 4〜6コア級 | 8〜16GB | 2〜6GB | 1〜6GB | SEカテゴリ検索 |
| YOLO11 n/s | 4〜6コア級 | 8〜16GB | 2〜4GB | 1〜3GB | 高速物体検出 |
| YOLO11 m/l/x | 6〜8コア級 | 16GB以上 | 4〜12GB以上 | 1〜6GB | 高負荷物体検出 |

### 20.43 推奨モデル構成の判定ロジック（実装仕様）

#### 20.43.1 判定原則

1. **タスクで絞る**: `SceneDescription`、`Detection`、`Grounding`、`Segmentation`、`CategoryRanking`の対応能力を確認する。モデル名ではなくcapabilitiesで判断。
2. **ライセンスで絞る**: 商用実行は`verificationStatus=Verified`かつ`commercialUseStatus=Allowed/Conditional（義務履行済み）`を要求。重みの同梱は別途`redistributionStatus`を確認。
3. **Runtimeで絞る**: OS、CPUアーキテクチャ、命令セット、GPUバックエンド、ドライバーと量子化形式の互換性を確認。
4. **ディスクで絞る**: 導入済みなら追加ダウンロード不要。未導入ならモデルサイズ、依存物、一時領域、安全余裕の合計を確認。
5. **メモリで評価する**: 空きRAM/VRAMから他プロセスと既存ロードモデルの使用量を考慮。モデルの要件が未測定なら`Unknown`、概算だけなら最大でも`Warning`。容量だけで`Supported`を保証しない。
6. **候補を順位付けする**: 同じタスク内で、実測された品質、レイテンシ、メモリ余裕、導入済み、ユーザーの品質/速度優先度を比較する。未測定値はスコア0に置換しない。
7. **フォールバックを提示する**: OOMや非対応時は小型量子化モデル、CPU対応Runtime、手動入力を提示。ユーザー操作なしにモデルを変更しない。

#### 20.43.2 判定ステータスと理由コード

- `Supported`: **対象環境・選択revision・設定で実測済み**、互換性と予算を満たす。ただし将来の成功保証ではない。
- `Warning`: 互換性はあるが概算予算のみ、メモリ余裕が小さい、または性能未測定。
- `Unknown`: 必須のハードウェア情報やモデル要件が不足し、判定不能。
- `Unsupported`: 必須Runtime非対応、CPU命令セット不一致、明確な容量不足など。
- `Blocked`: 商用実行のライセンス未承認、必須利用規約未同意など、ハードウェアとは独立した実行禁止。

理由コード例: `TASK_UNSUPPORTED`, `LICENSE_NOT_APPROVED`, `RUNTIME_UNSUPPORTED`, `CPU_FEATURE_MISSING`, `MODEL_NOT_INSTALLED`, `DISK_INSUFFICIENT`, `VRAM_INSUFFICIENT`, `RAM_INSUFFICIENT`, `REQUIREMENT_UNKNOWN`, `ESTIMATE_ONLY`, `LOW_MEMORY_MARGIN`。

#### 20.43.3 実装用疑似コード

```ts
function recommendModels(
  hardware: HardwareProfile,
  models: ModelCatalogEntry[],
  task: VisionTask,
  mode: 'Personal' | 'Commercial',
  preference: 'Quality' | 'Balanced' | 'Speed'
): Recommendation[] {
  return models
    .filter(model => model.capabilities.includes(task))
    .map(model => {
      const reasons: string[] = [];
      if (!isLicenseApproved(model, mode))
        return { modelId: model.id, status: 'Blocked', reasons: ['LICENSE_NOT_APPROVED'], rank: null };
      if (!isRuntimeCompatible(model, hardware))
        return { modelId: model.id, status: 'Unsupported', reasons: ['RUNTIME_UNSUPPORTED'], rank: null };
      if (!hasEnoughDiskForInstall(model, hardware))
        return { modelId: model.id, status: 'Unsupported', reasons: ['DISK_INSUFFICIENT'], rank: null };
      const memory = evaluateMemoryBudget(model, hardware);
      if (memory.definitelyInsufficient)
        return { modelId: model.id, status: 'Unsupported', reasons: memory.reasons, rank: null };
      if (memory.requirementsUnknown)
        return { modelId: model.id, status: 'Unknown', reasons: ['REQUIREMENT_UNKNOWN'], rank: null };
      const measured = hasMatchingHardwareBenchmark(model, hardware);
      const status = measured && memory.hasMargin ? 'Supported' : 'Warning';
      if (!measured) reasons.push('ESTIMATE_ONLY');
      if (!memory.hasMargin) reasons.push('LOW_MEMORY_MARGIN');
      return { modelId: model.id, status, reasons, rank: scoreWithinTask(model, preference) };
    })
    .sort(compareRecommendations);
}
```

- `ModelCatalogEntry`、`VisionTask`、`Recommendation`およびヘルパーは概念上の契約。実装時に既存型と統合する。
- `hasEnoughDiskForInstall`は導入済みモデルを区別し、`Unknown`容量を勝手に十分と判定しない。実装では容量不明を`Unknown`へ分岐させる。
- `isLicenseApproved`は個人利用でも必要な利用条件・規約同意を検証する。個人利用を無条件許可しない。
- `scoreWithinTask`は**同じタスクの評価済み候補のみ**比較し、欠損した品質・速度の値から架空の順位を作らない。
- `Blocked`と`Unsupported`は推奨一覧で理由付き表示し、実行ボタンを無効化する。`Warning`/`Unknown`は明示的な注意表示とユーザー操作の下で試行可能とするか、製品ポリシーで制御する。

#### 20.43.4 PCプロファイル別の推奨初期順位（評価前のルール）

| PC条件 | SceneDescription | Detection | Segmentation | CategoryRanking |
|---|---|---|---|---|
| GPUなし / RAM16GB以上 | CPU対応の小型VLMのみ候補、なければ手動入力 | Florence-2 base（CPU対応時） | CPU対応モデルが確認できた場合のみ | CLIP/OpenCLIP（CPU対応時） |
| VRAM 6〜8GB | Qwen2.5-VL 3B量子化 | Florence-2 base | 対応モデルを実測後に提示 | CLIP/OpenCLIP |
| VRAM 12GB / RAM32GB | Qwen2.5-VL 3B、7B量子化（実測比較後） | Florence-2 base/large | SAM 2（サイズ別に実測） | CLIP/OpenCLIP |
| VRAM 16〜24GB以上 | Qwen2.5-VL 7Bと代替VLMを比較 | Florence-2、Grounding DINO | SAM 2 | CLIP/OpenCLIP |

**重要**: 表は評価前の候補順であり、ライセンス未承認・Runtime非対応・容量不足のモデルは上記順位より先に除外する。Groundingは通常Detectionと区別したタスクとして扱う。

### 20.44 判定ロジックのGiven/When/Thenテスト

| ID | Given | When | Then |
|---|---|---|---|
| RT-001 | VRAM8GB・RAM16GB、Qwen3B量子化の要件が概算のみ | SceneDescription候補を取得 | Qwen3Bは最大でも`Warning`となり`ESTIMATE_ONLY`を表示 |
| RT-002 | 同一タスクで実測済み3Bと未測定7Bがある | Quality優先で推薦 | 未測定7Bを架空の高得点で1位にしない |
| RT-003 | ライセンス未承認だがVRAM十分なモデルがある | 商用モードで推薦 | `Blocked`と`LICENSE_NOT_APPROVED`を返す |
| RT-004 | CPU命令セットがRuntime要件に非対応 | モデル適合判定 | `Unsupported`と`CPU_FEATURE_MISSING`を返す |
| RT-005 | 未導入モデルの必要ディスク容量が不明 | 推薦を実行 | 容量十分と断定せず`Unknown`を返す |
| RT-006 | 7BがOOM、3Bが利用可能 | フォールバックを表示 | 3Bへの切替を提案し自動実行しない |
| RT-007 | VRAM情報が取得できない | モデル候補を評価 | `Unknown`を表示し、VRAM値を推測しない |
| RT-008 | タスクがSegmentationでVLMのみが導入済み | 推薦を実行 | VLMをセグメンテーション対応と誤判定しない |
| RT-009 | 同一モデルの4bitとFP16が登録済み | PC適合性を判定 | 量子化ごとにメモリ予算・実測結果を別管理する |
| RT-010 | 個人利用だが規約同意が必須で未同意 | 推薦・実行を要求 | 無条件許可せず`Blocked`として同意操作を案内する |

**実装順序**: まずタスク・ライセンス・Runtimeのハードゲート、次にディスク・メモリ判定、最後に同一タスク内の順位付けとフォールバックを実装する。第20.39節の`CompatibilityResult`には`Blocked`を追加して統一する。
