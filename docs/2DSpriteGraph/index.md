# 2DSpriteGraph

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

2DSpriteGraph は、2D スプライト画像を効率的に管理・編集するためのノードベースグラフエディタです。

## TODO リスト

2DSpriteGraph 開発の進捗：

- [x] アーキテクチャ設計
- [x] ノードベースUI
- [x] スプライト管理機能
- [x] 変換処理（リサイズ、回転など）
- [x] アニメーション定義
- [x] スプライトシート生成
- [ ] 本番版UI/UX改善
- [ ] パフォーマンス最適化
- [ ] バッチ処理の実装
- [ ] ライブプレビュー機能
- [ ] ユーザーテスト実施
- [ ] ドキュメント動画制作

## 目次

- [概要](#概要)
- [主な機能](#主な機能)
- [使用例](#使用例)
- [出力形式](#出力形式)
- [ワークフロー](#ワークフロー)
- [推奨される用途](#推奨される用途)
- [画像生成でポーズ毎に微妙に違いがでる場合の改善点](#画像生成でポーズ毎に微妙に違いがでる場合の改善点)
- [Stable Diffusion向けの具体的な設定例](#stable-diffusion向けの具体的な設定例)
- [関連ドキュメント](#関連ドキュメント)

---

## 概要

2DSpriteGraph は、以下の機能を提供します：

- **ノードベースエディタ** - 直感的なグラフィカルインターフェース
- **スプライト管理** - 複数の画像ファイルを統一的に管理
- **変換・エフェクト処理** - リサイズ、回転、色調変更などの処理
- **アニメーション対応** - フレーム序列の定義と管理
- **メタデータ出力** - JSON形式でのスプライト情報エクスポート

## 主な機能

### スプライトロード

画像ファイルをプロジェクトにインポート：

```
入力ノード
├─ ローカルファイル選択
├─ PNG/JPG対応
└─ メタデータ抽出
```

### 変換処理

スプライトに対する各種変換操作：

```
変換ノード
├─ リサイズ（スケーリング）
├─ 回転（角度指定）
├─ トリミング（領域選択）
├─ フリップ（水平・垂直反転）
└─ 透明度調整
```

### アニメーション定義

フレームシーケンスの作成：

```json
{
  "animations": [
    {
      "name": "walk_right",
      "frames": [0, 1, 2, 3, 2, 1],
      "frameDuration": 100,
      "loop": true
    },
    {
      "name": "attack",
      "frames": [4, 5, 6],
      "frameDuration": 50,
      "loop": false
    }
  ]
}
```

### 出力処理

処理結果のエクスポート：

```
出力ノード
├─ PNG/WebP形式
├─ スプライトシート生成
└─ メタデータJSON出力
```

## 使用例

### シンプルなスプライト処理フロー

```
画像読込 → リサイズ → トリミング → PNG出力
```

### アニメーション付きスプライトシート

```
複数画像読込
    ↓
個別変換
    ↓
アニメーション定義
    ↓
スプライトシート生成
    ↓
JSON + PNG出力
```

### 複雑な変換パイプライン

```
元画像 → 自動トリミング → 拡大縮小 → 色調補正 → 透明化 → 出力
```

## 出力形式

### スプライトシート（PNG）

複数のスプライトを1つの画像にまとめた形式。ゲームエンジンで効率的に処理できます。

### メタデータ（JSON）

```json
{
  "sprites": [
    {
      "name": "player_idle",
      "x": 0,
      "y": 0,
      "width": 64,
      "height": 64,
      "pivotX": 32,
      "pivotY": 32
    }
  ],
  "atlasWidth": 512,
  "atlasHeight": 512
}
```

### アニメーション定義（JSON）

各スプライトのアニメーション情報を記述：

```json
{
  "animations": {
    "player_walk": {
      "frames": ["player_1", "player_2", "player_3"],
      "speed": 10,
      "loop": true
    }
  }
}
```

## ワークフロー

### 基本的な使用フロー

```
1. プロジェクト作成
   ↓
2. スプライト画像をインポート
   ↓
3. ノードグラフを構築
   ↓
4. 各変換・処理を設定
   ↓
5. アニメーション定義（必要に応じて）
   ↓
6. 出力設定
   ↓
7. エクスポート
```

### チームでの使用

```
資産管理者: スプライト整理・メタデータ管理
     ↓
グラフィッカー: ビジュアル調整・変換処理
     ↓
プログラマー: JSON読込・ゲーム実装
     ↓
検証: 動作確認・品質チェック
```

## 推奨される用途

| 用途 | 説明 |
|------|------|
| ゲーム素材管理 | 2Dゲームの全スプライト素材を統一管理 |
| キャラクターセット | 複数のキャラクター表現を効率的に処理 |
| アニメーション作成 | フレームベースのアニメーション定義 |
| 画像最適化 | ゲーム配布用に画像を自動最適化 |
| アセット自動化 | 大量の素材を一括処理・変換 |

## 画像生成でポーズ毎に微妙に違いがでる場合の改善点

画像生成で「同じキャラクターなのにポーズごとに顔や体型が少し変わる」問題は、多くの生成AIで発生します。改善策は大きく5つあります。

### 1. キャラクター定義を徹底的に固定する

プロンプトに毎回同じ特徴を入れます。

悪い例

```text
青髪の少女
```

良い例

```text
same character,
18-year-old female,
short blue bob haircut,
golden eyes,
small nose,
thin eyebrows,
white jacket,
black skirt,
anime style
```

特徴量が少ないほどAIは毎回補完してしまいます。

### 2. 「Same Character」を強調する

プロンプトの先頭に置くのが効果的です。

```text
same character, same face, same hairstyle,
same outfit, character sheet consistency
```

あるいは

```text
character turnaround consistency
```

も有効です。

### 3. キャラクターシートを先に作る

一番効果があります。

まず

```text
Character Sheet
Front View
Side View
Back View
Neutral Pose
```

を生成します。

その後、

```text
Use the attached character sheet as reference.
Same character.
Running pose.
```

のように参照画像を使います。

画像参照ありとなしでは再現性が大きく違います。

### 4. Seed値を固定する

対応モデルなら有効です。

- 同じSeed
- 同じモデル
- 同じCFG
- 同じ解像度

にすると顔の特徴が維持されやすくなります。

Stable Diffusion系では特に重要です。

### 5. LoRAやキャラクターモデルを使う

大量のポーズが必要ならこれが最強です。

例えば10〜30枚程度の画像から

- LoRA
- Character Embedding
- DreamBooth

を作成すると、

```text
<lora:my_character:1>
running
jumping
sitting
```

のようにポーズだけ変えても同じ人物を維持しやすくなります。

### KSpriteGraph用途なら

もしスプライトアニメーション用（歩行、攻撃、ジャンプなど）を作っているなら、単発生成よりも

1. 正面立ち絵を作成
2. キャラクターシート化
3. そのシートを参照して各ポーズ生成
4. 必要ならControlNet(OpenPose)で骨格固定

という流れが最も安定します。

特に「同一キャラの複数ポーズ」を作る場合は、単なるテキストプロンプト改善より**参照画像 + Pose Control（OpenPose）**の効果が圧倒的に大きいです。どの画像生成AI（Copilot、ChatGPT、Stable Diffusion、ComfyUI、Midjourney等）を使っているか教えていただければ、モデル別の具体的な設定例を提案できます。

## Stable Diffusion向けの具体的な設定例

Stable Diffusionで「同一キャラのポーズ違い」を安定させるなら、次の構成が実用的です。

### 構成① キャラクターシート + ControlNet(OpenPose)

最も実用的です。

#### ベース設定

**Model**

- SDXL系
  - Pony Diffusion XL
  - Animagine XL 3.1
  - AutismMix SDXL
- SD1.5系
  - Anything v5
  - Counterfeit
  - MeinaMix

**Sampler**

```text
DPM++ 2M Karras
```

**Steps**

```text
25～35
```

**CFG**

```text
5～7
```

CFGを上げすぎると顔が崩れます。

### キャラ固定プロンプト

毎回共通部分を完全固定します。

```text
masterpiece,
best quality,

same character,

young female,
short silver hair,
blue eyes,
small mouth,
white jacket,
black skirt,
red ribbon,

anime style,
detailed face
```

#### Negative

```text
worst quality,
bad anatomy,
extra fingers,
different hair color,
different eye color,
different outfit,
deformed face
```

### OpenPoseのControlNet

重み

```text
0.8～1.0
```

Start

```text
0
```

End

```text
1
```

に設定します。

ポーズだけ固定して顔は自由に生成させます。

### 構成② IPAdapter Face

2024年以降はこちらがかなり強いです。

元キャラ画像1枚を渡して

```text
IPAdapter Plus Face
```

を使用。

Weight

```text
0.7～0.9
```

あたり。

効果

- 顔を維持
- 髪型を維持
- 服装を維持

しつつポーズだけ変更できます。

### 構成③ LoRA作成

20〜30枚程度の画像があるならベストです。

#### 学習条件例

画像数

```text
20～50枚
```

Dimension

```text
32
```

または

```text
64
```

Epoch

```text
8～15
```

Learning Rate

```text
1e-4
```

使用時

```text
<lora:hero_character:0.8>

running pose
```

のように呼び出します。これが最も安定します。

### スプライト制作向け（KSpriteGraph想定）

歩行アニメ等なら次の流れが安定します。

#### ① まず基準画像

```text
T-pose
正面
立ち絵
```

を作る

#### ② 全ポーズをOpenPoseで生成

```text
idle
walk1
walk2
walk3
walk4
attack
jump
```

#### ③ 顔固定

ControlNet Reference Only または

```text
IPAdapter Face
```

で顔を固定

### 実際にかなり効くプロンプト

```text
same character,
character consistency,
same face,
same hairstyle,
same outfit,

young female,
short silver hair,
blue eyes,
white jacket,
black skirt,

full body,
running pose,
anime style,
masterpiece
```

これに

- Seed固定
- OpenPose
- IPAdapter Face

を組み合わせると、単なるテキストプロンプトだけの場合と比べて再現性が大幅に向上します。

もし **AUTOMATIC1111**、**Forge**、**ComfyUI** のどれを使っているか分かれば、その環境向けにワークフロー（ノード構成や具体的なパラメータ）まで踏み込んで調整できます。

## 関連ドキュメント

- [IP-Adapter](specs/IP-Adapter.md)
- [キャラクターの一貫性向上](specs/キャラクターの一貫性向上.md)
- [真横を向く設定で画像を生成する方法](specs/真横を向く設定で画像を生成する方法.md)
- [画像認識で左右判定](specs/画像認識で左右判定.md)
- [2頭身でポーズをつける](specs/2頭身でポーズをつける.md)
- [複数の頭身のスケルトンを作成して、モーションを共有](specs/複数の頭身のスケルトンを作成してモーションを共有.md)
- [DesignForApplications 総合ガイド](../index.md)
- [Multi Reference IP-Adapter ガイド](specs/Multi-Reference-IP-Adapter.md)
- [TypeScript + Rust + Tauri ハイブリッドアーキテクチャ](../typescript-react-rust-wasm-tauri/index.md)
- [WebBrowser ゲーム開発](../typescript-react-rust-wasm-tauri/specs/WebBrowserGameDevelopment.md)
- [SFXGraph - 効果音管理](../SFXGraph/index.md)
- [MusicGraph - 音楽管理](../MusicGraph/index.md)
- [ActionGameEditor - アクションゲーム制作](../ActionGameEditor/index.md)
