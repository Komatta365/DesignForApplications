# K-SFX-Graph：AIモデルを使用した効果音・音声生成 総合設計・実装ガイド

> 本日のチャットで検討した内容を統合した設計・実装資料。対象はK-SFX-Graph（Rust / Tauri / TypeScript / React）。既存リポジトリの実コードを検証した資料ではないため、ファイル配置・既存API・モデル利用条件は導入時に確認する。

## 目次
1. 目的・採用方針
2. AIモデル候補と導入判断
3. 導入方法とシステム構成
4. AI SFX / Speechノード仕様
5. 生成フロー・ジョブ管理・音声アセット
6. 共通JSON契約 v1（TASK-001 Step 2改訂版）
7. 初期7タスクの依存関係と到達目標
8. 全23実装タスク一覧と完了条件
9. TASK-001 Step 1〜7の具体的手順
10. GitHub Copilot実装プロンプト集
11. テスト計画・受け入れ基準
12. 仕様整合性レビューと未決事項

---

## 1. 目的・採用方針

**実現する機能**
- `AI SFX Generator`：テキスト指示から爆発、衝突、足音、機械音、環境音などの効果音を生成。
- `AI Speech Generator`：テキストから人の話し言葉（日本語・英語のセリフ、ナレーションなど）を合成。
- 両者ともGeneratorカテゴリのノードとし、`Audio`出力を既存のModifier / Filter / Effect / Mixer / Outputへ接続する。

**基本方針**
- 無料でローカル実行可能なモデルを優先する。無料ダウンロードは商用利用・再配布の許諾を意味しない。
- AI推論は明示的な`Generate`操作時のみ実行。グラフ評価時や再生時に再生成しない。
- 推論は非同期。生成WAVを保存・キャッシュして通常のAudio Bufferとして処理する。
- モデル固有処理と共通のWorker、ジョブ、音声アセット管理を分離する。
- パラメーター変更時も旧音声を保持し、再生成が必要と表示する。生成失敗時も直前の正常結果を維持する。
- 初期版は入力ピンなし・Audio出力ピン1個。将来はPrompt等の入力ピン公開を検討する。

## 2. AIモデル候補と導入判断

| 用途 | モデル候補 | 適性・注意点 | 初期方針 |
|---|---|---|---|
| 効果音 | Stable Audio Open | テキストから短い効果音を生成。GPU負荷、モデル版、商用利用条件を確認 | 第一候補 |
| 効果音 | AudioLDM 2 | 効果音・環境音など。実装ごとの依存・ライセンスを確認 | 将来候補 |
| 効果音 | AudioGen | 非音楽系の音声生成。配布条件を確認 | 将来候補 |
| 話し声 | Kokoro TTS | TTS。日本語・英語の対応Voice、言語処理依存を確認 | 第一候補 |
| 話し声 | Piper TTS | 軽量TTS。言語・音声モデル単位で確認 | 将来候補 |
| 話し声 | XTTS v2 | 多言語TTS・参照音声など。特にライセンスと声の利用許諾に注意 | 将来候補 |

効果音モデルは指定文の正確な読み上げを主目的としない。話し言葉はTTSモデルで生成する。`Negative Prompt`、`Emotion`、`Pitch`、`Seed`、`Voice Reference`はモデル対応時だけ有効にする。参照音声は使用権限のあるものだけを扱う。

**導入時の実務手順**
1. モデル版・重み・推論ライブラリ・ライセンス・再配布条件を調査する。
2. Pythonの隔離実行環境を用意し、モデルをアプリ本体・プロジェクトから分離して管理する。
3. モデルアダプターに`get_info / get_capabilities / load / generate / unload`を実装する。
4. モデルが提供する言語・Voice・設定範囲を取得し、UIに反映する。
5. 生成したWAVのメタデータと保存先をRustで検証し、正式な音声アセットに登録する。
6. モデル未インストールでも保存済み音声を再生できるようにする。
7. GPUメモリ不足・推論失敗・キャンセル・Worker異常終了をテストする。

## 3. 導入方法とシステム構成

```text
React / React Flow
  ├─ AI SFX Generator / AI Speech Generator UI
  ├─ Model / Prompt / Text / Voice / Generate / Cancel
  └─ 状態・履歴・波形プレビュー
        │ Tauri Commands + Events
        ▼
Rust / Tauri Backend
  ├─ AI Generation Job Manager（状態・キュー・キャンセル）
  ├─ AI Worker Manager（Python子プロセス・IPC）
  ├─ Model Management（インストール状態・バージョン）
  └─ WAV検証・Audio Asset管理
        │ stdin/stdout: JSON Lines
        ▼
Python AI Worker
  ├─ Model Registry
  ├─ Dummy SFX Model
  ├─ Stable Audio Open Adapter
  └─ Kokoro TTS Adapter
        │
        ▼
一時WAV → Rust検証 → Audio Asset → Audio Buffer → 既存ノードグラフ
```

- Python Workerは独立プロセス。stdoutはIPC専用、stderrはログ用。
- `requestId`はIPCリクエスト識別子、`jobId`は生成ジョブ識別子。
- 大きな波形をJSONへ埋め込まず、Rustが許可した一時ファイルを受け渡す。
- 開発中はPython仮想環境を利用し、製品配布時のランタイム同梱・別導入は別途決定する。
- 初期の生成同時実行数は1件。Worker停止を伴う強制キャンセルは他ジョブへの影響を考慮する。

### IPC例

```json
{
  "requestId": "req-001",
  "command": "generate",
  "payload": {
    "jobId": "job-001",
    "modelId": "dummy-sfx",
    "parameters": { "prompt": "Explosion", "duration": 3.0, "seed": 12345 },
    "outputPath": "/tmp/ksfx/job-001.wav"
  }
}
```

```json
{
  "requestId": "req-001",
  "type": "result",
  "payload": {
    "jobId": "job-001",
    "audioPath": "/tmp/ksfx/job-001.wav",
    "duration": 3.0,
    "sampleRate": 48000,
    "channels": 1
  }
}
```

上記は**IPC設計例**。IPCエンベロープの確定はTASK-003で行い、`AIGenerationResult`自体とは分離する。進捗通知は`type: progress`、最終応答は`result`または`error`とする。

## 4. ノード仕様

### 4.1 AI SFX Generator

| 項目 | 仕様 |
|---|---|
| カテゴリ | Generator |
| Model | Stable Audio Openなどから選択 |
| Prompt | 効果音の説明文 |
| Negative Prompt | 対応モデルのみ |
| Duration | 秒数。モデルの対応範囲に制限 |
| Seed | 対応モデルのみ。Randomize可能 |
| Steps / Guidance Scale | 対応モデルのみ |
| 操作 | Generate / Regenerate / Cancel / Preview / Stop / Save Audio |
| ピン | 入力なし、Audio出力1つ |

例：`A powerful futuristic laser shot, sharp attack, short decay`

### 4.2 AI Speech Generator

| 項目 | 仕様 |
|---|---|
| カテゴリ | Generator |
| Model | Kokoroなどから選択 |
| Text | 複数行の読み上げテキスト |
| Language | モデルが対応する言語 |
| Voice | 言語に対応するVoice一覧から選択 |
| Speed | 読み上げ速度 |
| Pitch / Emotion / Seed / Voice Reference | 対応モデルのみ。Pitchは後段のPitch Shiftでも加工可能 |
| 操作 | Generate / Regenerate / Cancel / Preview / Stop / Save Audio |
| ピン | 入力なし、Audio出力1つ |

例：`Text: こんにちは、冒険者さん！`、`Language: ja`

### 4.3 グラフ例

```text
AI SFX Generator ── EQ ── Distortion ── Reverb ── Output
AI Speech Generator ── Pitch Shift ── Compressor ── Output
AI SFX Generator ──┐
                   Mixer ── Output
Noise Generator ───┘
```

### 4.4 UI動作

- 状態：`idle / queued / generating / completed / failed / cancelled`。UI表示として`Ready`を使う場合、内部状態`completed`と区別する。
- 進捗が取得できない場合は数値表示せず処理中を表示。
- Generate中は重複生成を抑制。Cancel可能なら表示。
- PromptやText編集とノードドラッグを競合させない。既存Inspectorがあればそちらを優先。
- モデル未インストール時は管理画面への導線を表示。

## 5. 生成フロー・ジョブ・音声アセット

### 5.1 フロー

1. ユーザーがパラメーターを設定しGenerateを押す。
2. Rustがジョブを登録し`jobId`を即時返却。
3. Job Managerがキューを処理し、Workerへ生成要求。
4. Workerがモデルをロード・推論して一時WAVを保存。
5. Rustがパス、ファイル形式、サイズ、長さ、Sample Rate、Channelsを検証。
6. 正式なAudio Assetへ登録し、Audio Bufferとして出力。
7. 後続ノードは保存済み波形を加工・再生・書き出し。

### 5.2 ジョブ状態遷移

```text
queued → generating → completed
   │         ├──────→ failed
   └─────────┴──────→ cancelled
```

- 完了・失敗・キャンセルは終端状態。再生成は新しいジョブIDを発行。
- キャンセル後の遅延完了通知を採用しない。
- Worker異常終了時は保留中リクエストを失敗として処理する。
- ノード削除・プロジェクト切替後の結果を誤適用しない。

### 5.3 履歴・Freeze・変換

- ノードごとに生成履歴を保持し、複数候補の試聴・選択・削除を可能にする。
- 履歴にはGeneration ID、Model ID/Version、生成パラメーター、日時、Audio Asset ID、Duration、Sample Rate、Channelsを保存。
- Freezeは選択した結果の固定と再生成禁止。通常時も自動再生成はしない。
- Audio Fileノードへの変換時はAsset ID、位置、接続を維持し、Undo/Redo可能にする。
- キャッシュ削除では参照中の音声アセットを保護する。

## 6. 共通JSON契約 v1（TASK-001 Step 2改訂版）

### 6.1 7種類の共通型

| 型 | フィールド / 値 | 備考 |
|---|---|---|
| `AIModelType` | `sfx`, `speech` | 未知値拒否 |
| `AIModelCapabilities` | `supportsSeed`, `supportsNegativePrompt`, `supportsProgress`, `supportsCancellation`, `supportedLanguages`, `availableVoices` | 全フィールド必須。モデルの協調的キャンセルとWorker強制終了は別 |
| `AIModelInfo` | `id`, `name`, `version`, `type`, `installed`, `capabilities` | `installed`は実行環境の状態。将来Rustモデル管理サービスを正本とする |
| `AIGenerationRequest` | `modelId`, `parameters` | parametersはJSON Object。モデル固有の値は後続アダプターで検証 |
| `AIGenerationResult` | `jobId`, `audioPath`, `duration`, `sampleRate`, `channels` | **Rust–Python内部用**。audioPathをReactに直接公開しない |
| `AIGenerationErrorCode` | 後述の9コード | JSONではSCREAMING_SNAKE_CASE |
| `AIGenerationError` | `code`, `message`, `details?` | detailsはJSON Object / null / 省略 |

### 6.2 JSONルール

- JSON：`camelCase`、Rust・Python内部：`snake_case`、TypeScript：`camelCase`。
- `AIModelInfo`のRust内部`model_type`はJSONで`type`。
- 必須フィールド省略不可。任意の`details`は省略・nullを未設定として受け入れ、未設定のシリアライズ時は省略。
- 共通オブジェクトの未知フィールドは原則拒否。`parameters`の未知キーは共通層では許容。
- `parameters`はJSONとして表現可能な値のみ。関数、undefined、NaN、Infinity、循環参照などは禁止。
- `AIGenerationRequest`の正規化UTF-8 JSONサイズは最大**1 MiB（1,048,576バイト）**。IPC生メッセージのサイズ上限はTASK-003で別途設定。
- `duration`は有限の正数（秒）、`sampleRate`は正の整数（u32範囲、Hz）、`channels`は正の整数（u16範囲）。
- ID、表示名、エラーメッセージ等の必須文字列は空白のみを拒否。
- JSON契約は`v1`。モデルバージョンとIPCプロトコルバージョンは別管理。

### 6.3 モデル情報例

```json
{
  "id": "dummy-sfx",
  "name": "Dummy SFX Generator",
  "version": "1.0.0",
  "type": "sfx",
  "installed": true,
  "capabilities": {
    "supportsSeed": true,
    "supportsNegativePrompt": false,
    "supportsProgress": false,
    "supportsCancellation": true,
    "supportedLanguages": [],
    "availableVoices": []
  }
}
```

### 6.4 生成要求例

```json
{
  "modelId": "dummy-sfx",
  "parameters": {
    "prompt": "Explosion",
    "duration": 3.0,
    "seed": 12345
  }
}
```

### 6.5 エラー例とコード

```json
{
  "code": "INVALID_PARAMETERS",
  "message": "Duration must be greater than zero",
  "details": { "field": "duration" }
}
```

`INVALID_REQUEST`、`INVALID_PARAMETERS`、`MODEL_NOT_FOUND`、`MODEL_NOT_INSTALLED`、`MODEL_LOAD_FAILED`、`GENERATION_FAILED`、`GENERATION_CANCELLED`、`WORKER_UNAVAILABLE`、`INTERNAL_ERROR`。

### 6.6 責務境界

- TASK-001：JSON型・構造・意味的バリデーション・3言語互換性。
- TASK-003：IPCメッセージ形式、requestId、プロトコル版、受信サイズ制限。
- TASK-004：モデル別パラメータースキーマとモデル固有検証。
- TASK-008：一時パス・WAV・メタデータの安全性検証。
- TASK-009：React公開用DTO（内部audioPathは直接公開しない）。
- TASK-014：正式なAudio Asset IDへの変換。

## 7. 初期7タスクと依存関係

**推奨順序**：`TASK-001 → TASK-002 → TASK-003 → TASK-004 → TASK-007 → TASK-008 → TASK-009`

| タスク | 成果物 | 依存 |
|---|---|---|
| 001 | 3言語の共通JSON契約・型・検証 | なし |
| 002 | Rust正本のジョブ状態遷移 | 001 |
| 003 | JSON Lines対応Python WorkerとダミーWAV | 001 |
| 004 | Model AdapterとRegistry | 003 |
| 007 | RustのPython子プロセス・IPC管理 | 003 |
| 008 | 非同期ジョブキュー・キャンセル・結果検証 | 002、007 |
| 009 | Tauri Commands・Events・TypeScript API | 008 |

TASK-004とTASK-007はIPC契約確定後に並行可能。

**最初の到達目標**：Reactから`dummy-sfx`へ3秒の生成要求を出し、Pythonが440Hz・48kHz・モノラルのPCM WAVを生成、Rustが結果を検証して`completed`を通知する。GPUや実AIモデルは不要。

## 8. 全23実装タスク一覧と完了条件

| ID | 実装内容 | 主な完了条件 |
|---|---|---|
| TASK-001 | 共通データ型・JSON契約 | Rust/TS/Pythonの型・検証・フィクスチャが一致 |
| TASK-002 | ジョブ状態管理 | queued/generating/completed/failed/cancelledの遷移を安全に管理 |
| TASK-003 | Python Worker | ping、list_models、generate、cancel、shutdownとダミーWAV生成 |
| TASK-004 | モデル共通インターフェース | get_info、get_capabilities、load、generate、unloadとRegistry |
| TASK-005 | Stable Audio Openアダプター | Promptから効果音WAVを生成、モデル固有設定・エラーに対応 |
| TASK-006 | Kokoro TTSアダプター | Text、Language、Voice、Speedで日本語・英語音声を生成 |
| TASK-007 | Rust Workerプロセス管理 | 起動、ping、IPC、異常終了検知、停止・再起動 |
| TASK-008 | Rust生成ジョブマネージャー | キュー、同時実行1、キャンセル、イベント、WAV検証 |
| TASK-009 | Tauri Commands | list/get/generate/cancel/status/voicesをReactから利用 |
| TASK-010 | AI SFX Generatorノード定義 | Generator登録、パラメーター保存、Audio出力 |
| TASK-011 | AI SFX Generator UI | Model/Prompt/Duration/Seed等とGenerate/Cancel/状態表示 |
| TASK-012 | AI Speech Generatorノード定義 | Text/Language/Voice/Speed、Audio出力、保存・復元 |
| TASK-013 | AI Speech Generator UI | Voice一覧取得、Text入力、Generate/Cancel/状態表示 |
| TASK-014 | 生成音声のAudio Asset登録 | WAV保存、Asset ID、メタデータ、再読み込み |
| TASK-015 | Audio出力ピン連携 | Audio Bufferを後続Effect/Outputへ渡し、推論を再実行しない |
| TASK-016 | 生成音声プレビュー | 試聴、停止、波形、再生位置、ノード削除時の停止 |
| TASK-017 | 生成履歴 | 複数結果の保存・選択・削除・プロジェクト復元 |
| TASK-018 | キャッシュ・Freeze | 固定・再生成禁止、参照中アセット保護、モデル非依存再生 |
| TASK-019 | Audio Fileノード変換 | Asset ID・接続・位置を維持しUndo/Redo可能 |
| TASK-020 | モデル管理サービス | インストール検出、導入・削除、整合性・ライセンス確認 |
| TASK-021 | モデル管理UI | 一覧、Install/Uninstall、進捗、GPU要件、ライセンス表示 |
| TASK-022 | 単体テスト | 型、検証、状態遷移、Adapter、Asset、履歴、Freeze |
| TASK-023 | 統合テスト | React→Rust→Python→WAV→Audioグラフ、異常系・保存復元 |

### 実装マイルストーン

1. **基盤**：001、002、003、004、007、008、009。
2. **SFX**：005、010、011、014、015、016。
3. **Speech**：006、012、013。
4. **制作機能**：017、018、019。
5. **モデル管理・品質**：020、021、022、023。テストは各段階でも追加する。

## 9. TASK-001 Step 1〜7の具体的手順

### Step 1：既存コード調査（コード変更なし）
- Rust共通型、Serde、エラー型、Tauri Command、Audio Buffer/Asset、Generatorを確認。
- TypeScript共通型、型自動生成、API、テスト構成を確認。
- Pythonや外部プロセス・IPCの既存実装の有無を確認。
- 成果物：実在するファイルパス、再利用候補、配置案、未確認事項。

### Step 2：共通JSON仕様設計（コード変更なし）
- 7型のフィールド、必須/任意、Enum、命名、null/省略、未知フィールドを確定。
- 内部`audioPath`の公開制限、モデル固有parametersとの責務分離を明記。
- 1MiB上限、数値範囲、エラーコード、契約v1を確定。
- 成果物：本書6章のJSON契約と有効・無効JSON例。

### Step 3：Rust共通型実装
- 既存モジュールへ7型を追加。SerdeでcamelCase、Enumのlowercase / SCREAMING_SNAKE_CASEを設定。
- `model_type`はJSONで`type`。`parameters`は`serde_json::Map<String, Value>`。
- `details: Option<Map<...>>`は省略・null受理、未設定時のシリアライズは省略。
- 型・構造のテストを追加。意味的バリデーションはStep 6に残す。

### Step 4：TypeScript共通型実装
- Rustからの型自動生成があれば優先。なければJSON表現に一致する型を定義。
- `AIModelType = "sfx" | "speech"`、`parameters: Record<string, unknown>`。
- `details?: Record<string, unknown> | null`等、Serdeと同じ省略条件にする。
- `any`を使わず、型チェックと必要な型テストを実行。

### Step 5：Python共通型実装
- 既存Python構成を確認し、標準ライブラリのdataclasses/Enum等を優先。
- Python内部はsnake_case、JSON入出力はcamelCase。
- 7型のJSON変換・構造検証、必須フィールド・Enum・JSON Objectのテストを追加。
- Worker、IPC、実モデルはまだ実装しない。

### Step 6：共通バリデーション
- 文字列の空白のみ、Enum、JSON互換性、数値の有限性・整数範囲を検証。
- `parameters`のJSON Objectと1MiB上限を検証。モデル固有のキー検証はしない。
- Rust、TypeScript（実行時）、Pythonで同じ受理/拒否になるようにする。
- 不正入力でpanic・クラッシュしない。

### Step 7：3言語互換性テスト
- 共通JSONフィクスチャ：SFX/Speechモデル、要求、結果、エラー、details省略/null。
- 異常系：必須欠落、未知Enum、型違い、空文字、負数・ゼロ、範囲外、未知共通フィールド、サイズ超過。
- JSONで表現できないNaN/Infinityは別の値テストで確認。
- キー順序に依存せず、構造・シリアライズ・受理/拒否を比較。
- Rust/TS/Pythonのテストと型チェックが通ればTASK-001完了。

### TASK-001完了チェックリスト

- [ ] Step 1 既存コード調査
- [ ] Step 2 JSON契約v1確定
- [ ] Step 3 Rust型とSerde
- [ ] Step 4 TypeScript型
- [ ] Step 5 Python型とJSON変換
- [ ] Step 6 共通バリデーション
- [ ] Step 7 共通フィクスチャと3言語互換性テスト
- [ ] 既存テストに回帰なし
- [ ] TASK-002への引き継ぎを記録

## 10. GitHub Copilot実装プロンプト集

以下は**各タスクを1回のAgent実行で依頼するための簡潔版**。既存コードと確定仕様を参照させ、実装範囲を限定する。

### 共通プロンプト（各タスクの先頭に追加）

```text
あなたはK-SFX-Graphの実装エージェントです。
既存コード、設計書、命名規則、型共有方式、Audio処理、テスト構成を調査してから実装してください。
既存の仕組みを優先し、重複実装や無関係なリファクタリングを避けてください。
指定タスク以外を実装せず、必要なテストを追加し、ビルド・型チェック・テストを実行してください。
完了時は変更ファイル、追加API/型、テストコマンドと結果、未実装事項、既知の制限を報告してください。
```

### TASK-001 Step別プロンプト（短縮版）

**Step 1**
```text
TASK-001 Step 1：既存コード調査のみ。Rustの共通型・Serde・エラー、TypeScript型共有、Tauri、Audio Buffer/Asset/Generator、Python/IPCの有無、テストコマンドを実コードから確認。ファイルパス、再利用候補、配置案、未確認事項を報告。ファイルは変更せずStep 2へ進まない。
```

**Step 2**
```text
TASK-001 Step 2：Step 1結果に基づき共通JSON契約v1を設計。7型のフィールド、必須/任意、camelCase、Enum、detailsの省略/null、内部audioPath、parametersのJSON制約、1MiB上限、バリデーション責務、3言語互換性、正常/異常JSON例を確定。コード変更なし。Step 3へ進まない。
```

**Step 3**
```text
TASK-001 Step 3：Step 2仕様に従いRustの7共通型とSerde対応を実装。Enum表現、model_type→type、parametersのJSON Object、detailsの省略/nullを一致させる。構造検証テスト、fmt、型チェック、Rustテストを実行。TS/Python/Tauri/Workerは変更しない。
```

**Step 4**
```text
TASK-001 Step 4：RustのJSON表現に一致するTypeScript共通7型を実装。既存のRust→TS型自動生成を優先。camelCase、type、Record<string, unknown>、detailsの任意/null、Enum文字列を一致させる。any禁止。型チェックと関連テストを実行。Rust/Python/UI/Tauriは変更しない。
```

**Step 5**
```text
TASK-001 Step 5：Rust/TSのJSON契約に一致するPython共通7型を実装。内部snake_case、JSON camelCase、dataclasses/Enum等を優先。JSON変換と構造検証、必須欠落・Enum・Object・nullのテストを追加。Worker/IPC/AIモデルは実装しない。
```

**Step 6**
```text
TASK-001 Step 6：3言語の共通型へ意味的バリデーションを実装。空白のみの文字列、有限正数duration、正整数sampleRate/channels、JSON表現可能なparameters、1MiB上限、detailsの型を検証。Rust/TS/Pythonで受理拒否を統一。モデル固有検証、WAV検証、Workerは対象外。
```

**Step 7**
```text
TASK-001 Step 7：3言語で共有する正常/異常JSONフィクスチャと互換性テストを追加。Enum、フィールド名、必須/任意、null/省略、JSON Object、数値範囲、サイズ超過、未知フィールドを検証。NaN/Infinityは別の値テスト。型チェック・テストを実行しTASK-001を完了。TASK-002へ進まない。
```

### TASK-002〜023 各タスクの依頼文

**TASK-002：ジョブ状態管理**
```text
AI生成ジョブのRust共通状態管理を実装。queued/generating/completed/failed/cancelled、jobId、progress（0〜1またはnull）、時刻、result/errorを定義。許可された状態遷移だけを受け入れ、終端状態からの再実行・二重完了・キャンセル後の完了を拒否。単体テストを追加。Worker実行はまだ行わない。
```

**TASK-003：Python Worker**
```text
Python Workerを独立プロセスとして実装。stdin/stdout JSON Lines、requestId、ping/list_models/generate/cancel/shutdown、stderrログ、構造化エラー、正常終了を実装。GPU不要のdummy-sfxで440Hz/48kHz/monoのWAVを生成。大きな音声はRust指定の一時ファイルで受け渡し、キャンセル受付中もIPCを処理できるようにする。Worker単体テストを追加。
```

**TASK-004：モデル共通インターフェース**
```text
Python WorkerにAudioGenerationModelアダプターとModel Registryを追加。get_info/get_capabilities/load/generate/unload、モデルID検索、ロード状態、共通エラー変換を実装。dummy-sfxを登録。モデル固有パラメーターのスキーマと検証責務を分離。実AIモデルはまだ導入しない。
```

**TASK-005：Stable Audio Open**
```text
Stable Audio Openのモデルアダプターを追加。採用する公式推論方法・版・ライセンスを確認し、ロード/アンロード、Prompt、Duration、Seed、Steps、Guidance等の対応パラメーター、WAV保存、メタデータ、GPU不足・失敗時の共通エラーを実装。非対応設定を渡さない。モデル実行テストはGPU環境依存として分離。
```

**TASK-006：Kokoro TTS**
```text
Kokoro TTSアダプターを追加。採用パッケージの日本語・英語依存、Voice一覧、モデル版・利用条件を確認し、Text/Language/Voice/SpeedによるWAV生成、ロード/アンロード、非対応言語・Voiceの検証を実装。Pitch/Emotion/Seedはモデルが対応する場合だけ公開。実モデルテストは環境依存として分離。
```

**TASK-007：Rust Worker管理**
```text
RustにPython Worker Managerを実装。設定可能な実行環境、子プロセス起動/停止、stdin/stdout/stderr、JSON Lines送受信、requestId対応付け、ping、タイムアウト、異常終了時の保留要求失敗処理、再起動とアプリ終了時クリーンアップを追加。Worker異常終了でアプリがクラッシュしないことをテスト。
```

**TASK-008：ジョブマネージャー**
```text
Rustに非同期AI Generation Job Managerを実装。キュー・状態遷移・進捗/完了/失敗イベント・キャンセル・同時実行数1を管理。キャンセル後の遅延結果、ノード削除、プロジェクト切替、Worker異常終了を安全に処理。Rust指定の一時パスとWAV形式・メタデータを検証し、一時ファイルを清掃。正常/異常系テストを追加。
```

**TASK-009：Tauri Commands**
```text
ai_list_models、ai_get_model_info、ai_generate、ai_cancel_generation、ai_get_generation_status、ai_get_available_voicesを追加。生成APIはjobIdを即時返し、ai-generation-job-updatedイベントで状態を通知。React用TypeScript APIラッパーを追加。内部audioPathを直接公開せず公開用DTOを設計。入力検証とテストを実装。
```

**TASK-010：SFXノード定義**
```text
既存GeneratorにAISFXGeneratorを登録。modelId/prompt/negativePrompt/duration/seed/steps/guidanceScale、Audio出力、初期値、保存/復元を実装。生成処理はグラフ評価で実行せず、保存済み音声を参照する。UIはまだ作らない。
```

**TASK-011：SFXノードUI**
```text
AISFXGeneratorのModel/Prompt/Negative Prompt/Duration/Seed/Steps/Guidance、Generate/Cancel、状態・エラー表示を既存UI規約で実装。モデル対応機能で項目を切り替え、パラメーター変更時に再生成必要と表示。入力操作とノードドラッグを競合させない。
```

**TASK-012：Speechノード定義**
```text
AISpeechGeneratorをGeneratorカテゴリに登録。modelId/text/language/voice/speed、Audio出力、初期値、保存/復元を実装。SFXノードと共通の生成基盤を使い、グラフ評価で推論しない。UIはまだ作らない。
```

**TASK-013：SpeechノードUI**
```text
AISpeechGeneratorにModel、複数行Text、Language、対応Voice一覧、Speed、Generate/Cancel、状態・エラーを実装。Voice一覧はモデルと言語に応じて更新。非対応機能は隠すか無効化し、SFXと共通UIを再利用。
```

**TASK-014：Audio Asset登録**
```text
生成一時WAVを既存Audio Asset管理へ安全に登録。Asset ID、メタデータ、生成元ノードID、保存・再読み込み、ファイル名衝突防止、保存失敗時ロールバックを実装。許可外パスへの書き込みを防ぐ。
```

**TASK-015：Audioピン連携**
```text
AI Generatorの選択中Audio AssetをAudio Bufferとして読み込み、既存Audio出力ピンに接続。後続Effect/Outputで再生できるようにし、未生成時の出力規約、キャッシュ更新、サンプルレート・チャンネル整合性を扱う。グラフ評価で推論しない。
```

**TASK-016：音声プレビュー**
```text
既存の再生・波形UIを再利用し、Preview/Stop、波形、再生位置、再生終了・音声変更・ノード削除時の状態更新を実装。グラフ全体の再生と独立して試聴できるようにする。
```

**TASK-017：生成履歴**
```text
ノード単位の生成履歴を実装。generationId/modelId/modelVersion/parameters/audioAssetId/createdAt/duration/sampleRate/channelsを保存し、一覧・試聴・選択・削除・プロジェクト復元を実装。履歴選択時に推論せず、参照中Assetの削除を防ぐ。
```

**TASK-018：キャッシュ・Freeze**
```text
生成音声キャッシュとFreezeを実装。Freeze中は再生成禁止、通常時も自動再生成なし。キャッシュと正式Assetを区別し、参照中Assetの削除を防止。AIモデル未導入でも保存済み音声を再生できることを確認。
```

**TASK-019：Audio File変換**
```text
AI Generatorを既存Audio Fileノードへ変換。選択中Asset ID、ノード位置、出力接続を引き継ぎ、1つのUndo/Redo操作として扱う。未生成時は変換不可。既存グラフ編集コマンドを再利用。
```

**TASK-020：モデル管理サービス**
```text
モデルのインストール検出、情報・版・容量・ライセンス表示、導入・削除、ダウンロード進捗、整合性検証、失敗時の清掃、使用中削除防止を実装。モデル保存先はプロジェクトから分離し、再配布・同意条件を確認。実行環境も管理対象とする。
```

**TASK-021：モデル管理UI**
```text
設定画面にAI Models一覧、導入状態、版、容量、GPU要件、ライセンス、Install/Uninstall、進捗、エラーを追加。未導入時にGeneratorから管理画面へ遷移可能にし、重複操作を防止。
```

**TASK-022：単体テスト**
```text
共通型、入力検証、状態遷移、キャンセル、Adapter、Asset登録、履歴、キャッシュ、Freeze、保存/復元の単体テストを追加。実AI推論はモック化し、GPU不要で再現可能にする。既存テストも実行。
```

**TASK-023：統合テスト**
```text
React→Tauri→Rust→Python Worker→WAV→Audio Asset→Audioグラフの統合テストを実装。ダミーモデルを主に使用し、SFX/Speech、再生、保存復元、キャンセル、Worker異常終了、GPU不足、ノード削除、プロジェクト切替を検証。実モデルは環境依存テストとして分離。
```

## 11. テスト計画・受け入れ基準

### 初期基盤（TASK-001〜009）
- [ ] 3言語のJSON構造・意味的検証が一致。
- [ ] RustからPython Workerを起動しping成功。
- [ ] `dummy-sfx`がモデル一覧に表示される。
- [ ] Reactから`ai_generate`でjobIdを受け取る。
- [ ] 3秒、440Hz、48kHz、モノラルのWAVを生成できる。
- [ ] RustがWAVを検証し`completed`を通知する。
- [ ] 進捗非対応でもUIが処理中を表示する。
- [ ] queued / generatingのキャンセルと遅延応答を安全に扱う。
- [ ] Worker異常終了でアプリがクラッシュしない。
- [ ] アプリ終了時に子プロセスが残らない。

### SFX / Speechノード統合
- [ ] SFX Promptから効果音を生成し、EQ等で加工・再生できる。
- [ ] Speech Textから日本語・英語音声を生成できる（モデル対応を前提）。
- [ ] グラフ再評価でAI推論が再実行されない。
- [ ] 生成履歴の切替、Freeze、Audio File変換、Undo/Redoが動作。
- [ ] プロジェクト再読み込み後、モデルがなくても保存済み音声を再生できる。

### セキュリティ・品質
- [ ] 入力サイズ、JSON型、モデル固有設定、ファイルパスを境界で検証。
- [ ] 一時ファイルのパス逸脱や不正WAVを拒否。
- [ ] キャンセル後の結果、プロジェクト切替後の結果を誤適用しない。
- [ ] ライセンス・商用利用・重みの配布条件を採用モデルごとに確認。

## 12. 仕様整合性レビューと未決事項

### 指摘した12項目と対応

| ID | 論点 | 決定・対応 |
|---|---|---|
| I-01 | Resultの一時パス公開 | 内部用Resultと公開用DTOを分離 |
| I-02 | nullと省略 | 任意detailsは両方受理、未設定は省略して出力 |
| I-03 | 検証責務の重複 | Step 3〜5構造、Step 6意味、Step 7互換性 |
| I-04 | TS型だけでは実行時保証なし | Step 6で実行時検証 |
| I-05 | Capabilities不足 | モデル固有パラメータースキーマはTASK-004 |
| I-06 | parametersの制約 | JSON ObjectとJSON表現可能な値に限定 |
| I-07 | ErrorとIPCの混同 | Error本体とIPCエンベロープを分離 |
| I-08 | 音声メタデータ範囲 | duration有限正数、sampleRate u32、channels u16 |
| I-09 | 契約バージョン | JSON契約v1、IPC/Model版は別管理 |
| I-10 | モデル種別拡張 | 初期はsfx/speech、未知値拒否 |
| I-11 | リクエストサイズ | 正規化UTF-8 JSONで1MiB、IPC生長は別制限 |
| I-12 | installedの正本 | 将来Rustモデル管理サービスが判定 |

### 実装前に現物確認する事項

1. 既存リポジトリのモジュール配置、Serde規則、Rust→TS型自動生成の有無。
2. 既存Audio Buffer、Audio Asset、Generator、Undo/Redoの仕様。
3. Python実行環境の配布形態、モデルファイル保存先、GPU対応方針。
4. Stable Audio Open・Kokoroの採用版、対応言語/Voice/パラメーター、重みとコードのライセンス。
5. 共通JSONで未知フィールドを拒否する設定と、将来の後方互換性の扱い。
6. 正規化JSONサイズの測定方式と各言語での一致。
7. 初期7タスク時点ではAudio Asset登録前なので、Reactへの完了通知で一時ファイルパスを公開しない代替表現。

---

## 最終推奨

**まずTASK-001のJSON契約v1と3言語互換性を完成させ、TASK-002〜009でダミーモデルの生成パイプラインを検証する。** 次にStable Audio OpenによるSFX、KokoroによるSpeech、Audio Assetとノードグラフ連携を実装し、履歴・Freeze・モデル管理を段階的に追加する。

*本書はこのチャットで合意・提案した内容の統合版。モデルの最新ライセンス・性能やリポジトリ実装の検証結果を保証するものではない。*
