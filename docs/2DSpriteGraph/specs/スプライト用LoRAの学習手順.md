# スプライト用 LoRA の学習手順

スプライト用 LoRA は、通常のキャラクターイラスト生成向け LoRA とは学習方針が異なります。
本ドキュメントは、スプライトアニメーション向けに最適化された LoRA の学習プロセスを説明します。

---

## 学習目的の違い

### 通常のキャラクター LoRA

```
目的: 高品質イラストを生成する
     ↓
LoRA は「キャラクターらしさ」の表現力を最大化
多様な表情、服装、ポーズのバリエーション対応
```

### スプライト用 LoRA（本ドキュメント）

```
目的: 同じキャラを
      同じ服で
      同じ配色で
      何度も再現する
     ↓
LoRA は「形状・色・ディテール」の一貫性を最大化
フレーム間のブレを最小化することが最優先
```

---

## 学習データ収集

### 推奨枚数

| 段階 | 枚数 | 説明 |
|------|------|------|
| **最低** | 20枚 | 基本的な学習は可能だが、一貫性は低い |
| **推奨** | 50～100枚 | 十分な一貫性が期待できる |
| **理想** | 100～300枚 | 高い一貫性と安定性が実現 |

### 必須の画像構成

方向別（4方向）：

```
正面（Front）
左向き（Left）
右向き（Right）
後ろ向き（Back）
```

ポーズ別：

```
立ち（Idle/Standing）
歩行（Walk）
攻撃（Attack）
ジャンプ（Jump）
```

### ⚠️ NG パターン

**タイプ混在は禁止：**

```
❌ 長袖と半袖が混在
❌ 青服と赤服が混在
❌ 髪型が異なる画像が混在
```

**重要な原則：**

```
LoRA はキャラの一貫性を覚えるため、
学習データの服装は統一する。
```

---

## フォルダ構成と命名

### 推奨フォルダ構成

```
dataset/
├── 0001.png
├── 0002.png
├── 0003.png
├── ...
├── 0001.txt  (キャプション)
├── 0002.txt  (キャプション)
├── 0003.txt  (キャプション)
└── ...
```

### 命名規則

**画像ファイル：**
- `0001.png`、`0002.png` など
- ゼロパディング（4桁推奨）で統一

**キャプションファイル：**
- 画像と同じベース名で `.txt` 拡張子
- UTF-8 エンコーディング

---

## キャプション設計

### シンプルなキャプション

**最小限でも可：**

```
hero_character
```

### 詳細なキャプション

**サンプル：**

```
hero_character,
blue long sleeve coat,
brown boots
```

### キャプション作成のポイント

**短めがおすすめ** - 長いキャプションは学習効率が低下

**必須要素（絶対に含める）：**

```
- 長袖 / 半袖（服装の種類）
- 靴（脚部の装備）
- 髪色（キャラクタリティ）
```

**推奨要素（できれば含める）：**

```
- キャラクター名
- 服装の色
- 武器（装備している場合）
- ポーズ（立ち、歩き、攻撃など）
```

### キャプション例

**方向別の場合：**

```
hero_character, blue coat, standing, front view
hero_character, blue coat, standing, side view, left
hero_character, blue coat, standing, side view, right
hero_character, blue coat, standing, back view
```

**ポーズ別の場合：**

```
hero_character, blue coat, walking, mid-stride
hero_character, blue coat, attacking, sword raised
hero_character, blue coat, jumping, mid-air
```

---

## 学習設定

### SDXL の場合

**パラメータセット A（標準）：**

```
Network Rank (r): 32
Network Alpha (α): 16
比率（Alpha/Rank）: 0.5
```

**パラメータセット B（高精度）：**

```
Network Rank (r): 64
Network Alpha (α): 32
比率（Alpha/Rank）: 0.5
```

### 学習率

**推奨値：**

```
1e-4 から開始

微調整が必要な場合：
  低めに調整: 5e-5
  高めに調整: 2e-4
```

### エポック数

```
推奨: 10～20 エポック
  データが 100 枚以上: 10～15 エポック
  データが 50～100 枚: 15～20 エポック
  データが 20～50 枚: 20～30 エポック
```

---

## 具体的な学習設定（SDXL + kohya_ss）

スプライト用途なら、以下を前提に推奨設定を紹介します：

**学習目的：**
```
同じキャラを
同じ服装で
同じ髪型で
何百フレームも生成する
```

一般的な「イラスト LoRA」より、強めにキャラ固定を狙う設定です。

### 推奨学習データ構成

**基本構成（40枚）：**

```
正面（Front）      10枚
左向き（Left）     10枚
右向き（Right）    10枚
後ろ向き（Back）   10枚
━━━━━━━━━
合計              40枚
```

**理想構成（80～120枚）：**

```
各方向 20～30枚
複数ポーズ（Idle, Walk, Attack, Jump など）をバランス良く含める
```

### キャプション設計

**シンプル（非推奨）：**

```
hero_character
```

**詳細（推奨）：**

```
hero_character,
blue_long_sleeve_coat,
brown_boots,
silver_hair
```

**重要な原則：**
- 服装の詳細（長袖・色）を明記
- 靴の色を明記
- 髪色を明記
- アンダースコアで単語を接続（スペース区切り不可）

### kohya_ss 推奨設定

**基本設定（YAML 形式）：**

```yaml
base_model: sdxl

network_module: networks.lora

network_dim: 64

network_alpha: 32

resolution: 1024,1024

batch_size: 4

epoch: 10

learning_rate: 0.0001

unet_lr: 0.0001

text_encoder_lr: 0.00001

optimizer: AdamW8bit

lr_scheduler: cosine

min_snr_gamma: 5

cache_latents: true

mixed_precision: bf16
```

### スプライト向け最適化パラメータ

**通常設定（Rank 64）：**

| パラメータ | 値 | 説明 |
|-----------|-----|------|
| network_dim | 64 | LoRA ランク（キャラ固定） |
| network_alpha | 32 | Alpha 値（Rank の 50%） |
| epoch | 8～12 | エポック数（50枚データの場合） |
| repeat | 10 | リピート回数（データブーストなし） |

**Character 固定モード（服装の色・形を極力固定）：**

```yaml
network_dim: 128

network_alpha: 64
```

このモードは以下の場合に使用：
- 服装の色が絶対に変わらないようにしたい
- 袖や靴のディテールを完全に固定したい
- データが 100 枚以上ある場合（過学習のリスク注意）

### Validation Prompt（学習中の確認）

毎 Epoch ごとに出力画像を確認するためのプロンプト：

```
hero_character
walking
full body
pixel art character
blue long sleeve coat
brown boots
```

**確認ポイント：**
- キャラの形状が一貫しているか
- 服装の色が変わっていないか
- 袖・靴の形状が維持されているか

### 学習後の推奨生成設定

```yaml
LoRA Weight: 0.8

CFG: 5

Steps: 25

Sampler: DPM++ 2M Karras
```

**各パラメータの意味：**

| パラメータ | 値 | 説明 |
|-----------|-----|------|
| LoRA Weight | 0.8 | LoRA の影響度（1.0 は過度に強い） |
| CFG | 5 | Classifier-free Guidance（高すぎると不自然） |
| Steps | 25 | サンプリングステップ数 |
| Sampler | DPM++ 2M Karras | 推奨サンプラー |

### DWPose + IP-Adapter 連携設定

**生成パイプライン：**

```
Character LoRA
        ↓
DWPose（ポーズ骨格）
        ↓
IP-Adapter（参照画像）
        ↓
生成
```

**IP-Adapter 部位別ウェイト設定：**

```yaml
face:    1.0

hair:    1.2

clothes: 1.4

weapon:  0.8
```

**各部位の推奨値の根拠：**

| 部位 | ウェイト | 理由 |
|------|---------|------|
| face | 1.0 | 顔は認識可能で、過度でない |
| hair | 1.2 | 髪型のブレを最小化 |
| clothes | 1.4 | 服装が最優先（色・形状を完全固定） |
| weapon | 0.8 | 武器は若干の変化を許容 |

### KImageGraph 用 LoRA 設定

**JSON 形式で LoRA 設定を定義：**

```json
{
  "model": "sdxl",

  "network_dim": 64,
  "network_alpha": 32,

  "learning_rate": 0.0001,

  "batch_size": 4,

  "epoch": 10,

  "caption_strategy": "character_and_costume",

  "target": [
    "face",
    "hair",
    "sleeve",
    "boots",
    "weapon"
  ]
}
```

**各フィールドの説明：**

| フィールド | 説明 |
|-----------|------|
| model | ベースモデル（sdxl） |
| network_dim | LoRA ランク |
| network_alpha | Alpha 値 |
| learning_rate | 学習率 |
| batch_size | バッチサイズ |
| epoch | エポック数 |
| caption_strategy | キャプション戦略（character_and_costume: キャラと服装を重視） |
| target | 学習対象部位（顔、髪、袖、靴、武器） |

---

## 推奨される初期設定値

スプライト用途で**最も失敗しにくい設定**：

```
画像枚数      50～80枚

Network Dim   64

Network Alpha 32

Epoch         10

LoRA Weight   0.8
```

**この設定の特徴：**
- 学習時間：1～2時間（高性能 GPU）
- 一貫性：かなり高い
- 生成品質：十分
- 失敗リスク：低い

---

## 高度な設定：袖・靴の色ブレ対策

**症状：** 袖や靴の色がフレーム間で異なる

**最も効果的な対策：**

```
Character LoRA
        ↓
Clothes Reference（IP-Adapter 1.4 適用）
        ↓
共通パレット減色
        ↓
色ブレがほぼ消える
```

**実装手順：**

1. **Character LoRA を学習**
   ```
   上記推奨設定（Rank 64）で学習
   ```

2. **Clothes Reference 画像を準備**
   ```
   キャラの服装が最もはっきり見える画像を 1～2 枚
   ```

3. **IP-Adapter で適用**
   ```yaml
   clothes: 1.4  # 服装を強く固定
   ```

4. **全フレーム生成**
   ```
   Walk・Run・Attack などの全フレームを生成
   ```

5. **共通パレット生成**
   ```
   すべてのフレームから色を収集
   統一パレット作成（256 色以下）
   ```

6. **一括減色**
   ```
   全フレームを統一パレットで再量子化
   色ブレが消える
   ```

---

## kohya_ss 用のコマンド

kohya_ss（Kohya's Stable Diffusion Training Scripts）を使用した実践的なコマンドを紹介します。

### ディレクトリ構成

kohya_ss で学習する場合の推奨フォルダ構成：

```
project_root/
├── dataset/
│   └── 10_hero/
│       ├── hero_001.png
│       ├── hero_001.txt
│       ├── hero_002.png
│       ├── hero_002.txt
│       └── ...
│
├── models/
│   └── sd_xl_base_1.0.safetensors
│
└── output/
    └── (学習後の LoRA が保存される)
```

**ディレクトリの説明：**

| ディレクトリ | 説明 |
|-----------|------|
| `dataset/10_hero/` | 学習用画像とキャプションを配置（`10_` プレフィックスでリピート回数を指定） |
| `models/` | ベースモデル（SDXL 1.0） |
| `output/` | 学習後の LoRA ファイルが出力される |

### 学習コマンド

**基本的な kohya_ss 学習コマンド：**

```bash
accelerate launch sdxl_train_network.py \
  --pretrained_model_name_or_path="./models/sd_xl_base_1.0.safetensors" \
  --train_data_dir="./dataset" \
  --output_dir="./output" \
  --output_name="hero_sprite_lora" \
  --resolution="1024,1024" \
  --network_module=networks.lora \
  --network_dim=64 \
  --network_alpha=32 \
  --train_batch_size=4 \
  --max_train_epochs=10 \
  --learning_rate=1e-4 \
  --unet_lr=1e-4 \
  --text_encoder_lr=1e-5 \
  --optimizer_type="AdamW8bit" \
  --lr_scheduler="cosine" \
  --mixed_precision="bf16" \
  --save_precision="bf16" \
  --cache_latents \
  --min_snr_gamma=5 \
  --caption_extension=".txt" \
  --save_every_n_epochs=1
```

**各パラメータの説明：**

| パラメータ | 値 | 説明 |
|-----------|-----|------|
| pretrained_model_name_or_path | SDXL 1.0 | ベースモデルのパス |
| train_data_dir | ./dataset | 学習用データセットディレクトリ |
| output_dir | ./output | 学習後の LoRA 出力先 |
| output_name | hero_sprite_lora | 出力される LoRA ファイル名 |
| resolution | 1024,1024 | 学習解像度 |
| network_dim | 64 | LoRA ランク |
| network_alpha | 32 | Alpha 値 |
| train_batch_size | 4 | バッチサイズ |
| max_train_epochs | 10 | エポック数 |
| learning_rate | 1e-4 | 学習率 |
| optimizer_type | AdamW8bit | 最適化器（メモリ効率良好） |
| cache_latents | - | 潜在空間をキャッシュ（高速化） |
| min_snr_gamma | 5 | 損失スケーリング（安定性向上） |

### スプライト向け高固定化設定

**症状：** 服装・髪・靴の色が変わる

**対応：** Rank と Alpha を上げる

```bash
# 標準設定から以下を変更
--network_dim=128 \
--network_alpha=64 \
```

**使用ケース：**
- 100 枚以上の学習データがある
- 服装の色・形を絶対に変えたくない
- 袖や靴のディテールを完全固定したい

### データセット例（キャプション）

**推奨形式：**

```
hero_character,
silver_hair,
blue_long_sleeve_coat,
brown_boots,
fantasy_adventurer
```

**重要な原則：**

```
毎回必ず固定要素を入れることが重要

silver_hair         ← 髪色は絶対に固定
blue_long_sleeve_coat ← 服装は絶対に固定
brown_boots         ← 靴の色は絶対に固定
fantasy_adventurer  ← キャラクタータイプ
```

**キャプション設計のコツ：**

```
固定要素（毎フレーム共通）
  ↓ 色、素材、形状が変わらない要素
  silver_hair, blue_long_sleeve_coat, brown_boots

変動要素（ポーズに応じて変更可）
  ↓ ポーズごとに異なる要素
  standing, walking, attacking
```

### 生成時の LoRA 設定

**基本的な使用方法：**

生成プロンプトの冒頭に LoRA トークンを追加：

```
<lora:hero_sprite_lora:0.8> hero_character, blue_long_sleeve_coat, brown_boots, standing
```

**LoRA Weight の推奨値（スプライト用途）：**

| ウェイト | 説明 | 用途 |
|---------|------|------|
| 0.5～0.7 | 弱い | ベースモデルとのブレンド（柔軟性重視） |
| **0.7～0.9** | **推奨** | **バランス型（スプライト用途）** |
| 0.9～1.0 | 強い | 一貫性最優先（キャラ固定） |
| 1.0以上 | 非常に強い | 危険（過学習、変形リスク） |

### KImageGraph 向けノード設定

**Character LoRA 生成ノードのデフォルト値（JSON 形式）：**

```json
{
  "model": "SDXL",

  "network_dim": 64,
  "network_alpha": 32,

  "resolution": 1024,

  "batch_size": 4,

  "epoch": 10,

  "learning_rate": 0.0001,

  "optimizer": "AdamW8bit",

  "caption_strategy": "character_costume",

  "cache_latents": true,

  "min_snr_gamma": 5
}
```

**ノードパラメータの説明：**

| パラメータ | 説明 |
|-----------|------|
| model | ベースモデル（SDXL） |
| network_dim | LoRA ランク（64推奨） |
| network_alpha | Alpha 値（Rank の 50%） |
| resolution | 学習解像度（1024×1024） |
| batch_size | バッチサイズ（GPU メモリに応じて） |
| epoch | エポック数 |
| learning_rate | 学習率（1e-4 推奨） |
| optimizer | 最適化器（AdamW8bit 推奨） |
| caption_strategy | キャプション戦略（character_costume: キャラと服装重視） |
| cache_latents | 潜在空間キャッシュ（高速化） |
| min_snr_gamma | 損失スケーリング（安定性） |

---

## 推奨される実装フロー（最終まとめ）

スプライト生成の最高品質を目指すフロー：

### Step 1: 学習データ準備

```
画像 50～80 枚を収集
├ 4方向（Front/Left/Right/Back）均等
├ 複数ポーズ（Idle/Walk/Attack/Jump）
└ 服装・色・髪型は統一
```

### Step 2: LoRA 学習

```bash
accelerate launch sdxl_train_network.py \
  --network_dim=64 \
  --network_alpha=32 \
  --max_train_epochs=10 \
  ... (その他パラメータ)
```

**出力:** `hero_sprite_lora.safetensors`

### Step 3: 生成時の推奨設定

```
Character LoRA: 0.8
IP-Adapter: 1.0
DWPose: (ポーズ骨格)
```

**理由：** この組み合わせが「髪・袖・靴」の一貫性が最も出やすい

### Step 4: フレーム生成

```
Walk（8フレーム）
Run（8フレーム）
Attack（6フレーム）
Jump（4フレーム）
合計: 26フレーム生成
```

---

## 学習結果の確認手順

スプライト用 LoRA を学習したら、毎回同じ手順で評価することが重要です。
評価なしでは「学習が良いのか悪いのか」が判断できません。

本セクションは **KImageGraph 向けに評価フローを標準化** するガイドです。

---

## Step 1: 基準プロンプトを固定

すべての評価で同じプロンプトを使用して、一貫性のある評価を実現します。

**評価用ポジティブプロンプト：**

```
hero_character
full body
standing
blue_long_sleeve_coat
brown_boots
pixel art character
white background
```

**評価用ネガティブプロンプト：**

```
short sleeve
different outfit
deformed hands
extra fingers
cropped
```

**プロンプト設計のコツ：**
- 固定要素をすべて含める（blue_long_sleeve_coat など）
- ポーズは「standing」に統一（Step 2 での比較基準用）
- 背景は「white background」に統一（色を含むパーツとの分離）

---

## Step 2: LoRA 強度テスト

同じプロンプトで複数の LoRA Weight を試して、最適な値を見つけます。

**テスト対象 Weight：**

```
0.4  - 弱い（参考値）
0.6  - 低め
0.8  - 推奨値
1.0  - 強い
1.2  - 非常に強い
```

**評価シート例（CSV 形式）：**

```csv
Weight,Face,Hair,Sleeve,Boots,Overall_Score
0.4,△,△,×,×,40
0.6,○,△,△,△,60
0.8,○,○,○,○,85
1.0,○,○,◎,○,95
1.2,◎,◎,◎,◎,92
```

**評価記号の意味：**

| 記号 | 説明 |
|------|------|
| ◎ | 完璧。ディテールが正確 |
| ○ | 良好。基本形状が揃っている |
| △ | 可。見分けがつくがブレがある |
| × | 不可。大きく変化している |

**評価のポイント：**
- Face：顔の向き・目・口が揃っているか
- Hair：髪型・髪色が変わらないか
- Sleeve：袖の長さ・色・ボリュームが同じか
- Boots：靴の形状・色が同じか

**結果の見方：**
```
Weight 0.8 が ○○○○ なら、
それが最適値の目安
```

---

## Step 3: 方向テスト

キャラが異なる方向を向いても、形状が保たれるかテストします。

**テスト対象方向：**

```
Front  - 正面
Left   - 左向き
Right  - 右向き
Back   - 背面
```

**確認項目：**

```
髪型    - 方向による見え方が自然か
服      - 方向で服のシルエットが変わらないか
靴      - 靴の形状が方向で変わらないか
武器    - 武器を持っている場合、保持位置が正確か
```

**評価シート例（CSV 形式）：**

```csv
Direction,Face,Hair,Coat,Boots
Front,OK,OK,OK,OK
Left,OK,OK,OK,OK
Right,OK,OK,OK,OK
Back,OK,OK,OK,OK
```

**結果の見方：**
```
すべて OK なら、
4方向でのキャラ再現性が高い
```

---

## Step 4: DWPose テスト

実際の生成ワークフロー（DWPose + LoRA）でテストします。

**テスト対象ポーズ（最低 5 ポーズ）：**

```
Stand     - 立ち
Walk01    - 歩行ステップ 1
Walk05    - 歩行ステップ 5（中盤）
Attack01  - 攻撃モーション
Jump01    - ジャンプモーション
```

**評価項目：**

```
顔が同じか     - 表情・向きの一貫性
袖が同じか     - 袖の色・形状の一貫性
靴が同じか     - 靴の色・形状の一貫性
武器が同じか   - 武器の持ち方・色の一貫性
```

**評価シート例：**

```csv
Pose,Face,Hair,Sleeve,Boots,Weapon
Stand,OK,OK,OK,OK,OK
Walk01,OK,OK,OK,△,OK
Walk05,OK,OK,△,OK,OK
Attack01,OK,OK,OK,OK,OK
Jump01,△,OK,OK,OK,OK
```

---

## Step 5: 一貫性スコア計算（重要）

8 フレーム歩行を生成して、フレーム間の一貫性を定量的に測定します。

**テスト対象フレーム：**

```
Walk01, Walk02, Walk03, ..., Walk08
合計: 8 フレーム
```

**フレーム間評価シート例（CSV 形式）：**

```csv
Frame,Hair,Sleeve,Boots,Overall
01,OK,OK,OK,OK
02,OK,OK,OK,OK
03,NG,OK,OK,△
04,OK,OK,OK,OK
05,OK,NG,OK,△
06,OK,OK,OK,OK
07,OK,OK,OK,OK
08,OK,OK,OK,OK
```

**スコア計算式：**

```
一致率 = OK数 / 全チェック数 × 100%
```

**計算例：**

```
OK数: 23
全チェック数: 24（3部位 × 8フレーム）
一致率: 23/24 × 100% = 95.8%
```

**合格ライン：**

```
一致率 ≥ 94%  → 合格
一致率 90～93% → 再学習検討
一致率 < 90%   → 再学習必須
```

---

## Step 6: 色ブレ確認（CIE ΔE）

全フレームの色が統一されているかを科学的に測定します。

**測定対象色：**

```
袖の色     - 青い長袖の色を取得
靴の色     - 茶色い靴の色を取得
髪の色     - シルバーの髪色を取得
```

**フレーム別色データ例（CSV 形式）：**

```csv
Frame,SleeveColor,BootsColor,HairColor
01,#356ED6,#8B6F47,#C0C0C0
02,#346DD5,#8C7048,#BFBFBF
03,#3770D8,#8B6F47,#C1C1C1
04,#356DD6,#8D7049,#BFBEBF
```

**色差計算（CIE ΔE）：**

```
ΔE < 5    → 人間の目では区別できない（合格）
ΔE 5～10  → わずかに異なる（要確認）
ΔE > 10   → 明らかに異なる（不可）
```

**計算例：**

```
フレーム01の袖色：#356ED6 (RGB: 53, 110, 214)
フレーム03の袖色：#3770D8 (RGB: 55, 112, 216)

ΔE = √((Δr)² + (Δg)² + (Δb)²) ≈ 3.6
     ↓
ΔE < 5 → 合格
```

---

## Step 7: 4 方向歩行テスト（最終試験）

すべての要素を統合した最終評価です。

**テスト内容：**

```
Front Walk   - 正面での歩行（8フレーム）
Left Walk    - 左向き歩行（8フレーム）
Right Walk   - 右向き歩行（8フレーム）
Back Walk    - 背面歩行（8フレーム）
━━━━━━━━━━━━━━━━━━━━━━━
合計: 32フレーム生成
```

**評価項目：**

```
袖      - 色・形状・ボリュームの一貫性
靴      - 形状・色の一貫性
髪      - 髪型・色の一貫性
武器    - 保持位置・形状の一貫性
頭サイズ - 各方向での相対サイズの一貫性
```

**評価シート例：**

```csv
Direction,Sleeve,Boots,Hair,Weapon,Head_Size,Overall
Front Walk,OK,OK,OK,OK,OK,OK
Left Walk,OK,△,OK,OK,OK,△
Right Walk,OK,OK,OK,OK,OK,OK
Back Walk,△,OK,△,OK,△,△
```

**合格基準：**
```
4方向すべてで
各項目が ○以上
```

---

## 学習失敗のサイン

### パターン① 過学習（Overfitting）

**症状：**

```
顔は完璧に再現される
しかし、ポーズが崩れる
線画が劣化している
異なる服装が生成される
```

**原因：**
- エポック数が多すぎる
- 学習率が高すぎる
- データセットが小さい

**対策：**

```
Epoch 10 → 8
または
Learning Rate 1e-4 → 5e-5
```

### パターン② 学習不足（Underfitting）

**症状：**

```
袖の色が変わる
靴の色が変わる
髪型が変わる
LoRA が効いている実感がない
```

**原因：**
- エポック数が不足
- Rank が低すぎる
- キャプションが不正確
- データセットが不十分

**対策：**

```
Epoch 10 → 15～20
または
Rank 64 → 128

または

キャプションを詳細化
blue_long_sleeve_coat, brown_boots, silver_hair など
```

---

## KImageGraph 用 QualityReport

LoRA の品質を JSON 形式で記録します。

**QualityReport スキーマ：**

```json
{
  "lora_name": "hero_sprite_lora",
  "training_date": "2026-11-29",
  
  "consistency_metrics": {
    "face_consistency": 0.97,
    "hair_consistency": 0.95,
    "sleeve_consistency": 0.92,
    "boots_consistency": 0.94,
    "weapon_consistency": 0.98
  },
  
  "color_metrics": {
    "sleeve_color_variation": 0.03,
    "boots_color_variation": 0.04,
    "hair_color_variation": 0.02
  },
  
  "directional_metrics": {
    "front_consistency": 0.96,
    "left_consistency": 0.94,
    "right_consistency": 0.95,
    "back_consistency": 0.92
  },
  
  "overall_score": 0.95,
  "recommendation": "APPROVED"
}
```

**各メトリクスの説明：**

| メトリクス | 説明 | 目標値 |
|-----------|------|-------|
| face_consistency | 顔の一貫性スコア | 95%以上 |
| hair_consistency | 髪の一貫性スコア | 95%以上 |
| sleeve_consistency | 袖の一貫性スコア | 90%以上 |
| boots_consistency | 靴の一貫性スコア | 90%以上 |
| weapon_consistency | 武器の一貫性スコア | 95%以上 |
| color_variation | 色差（ΔE 値）| 5以下 |
| overall_score | 総合スコア | 93%以上 |

---

## 合格基準（推奨）

LoRA の合格判定スコア：

```
Face      ≥ 95%
Hair      ≥ 95%
Sleeve    ≥ 90%
Boots     ≥ 90%
Weapon    ≥ 95%

Overall   ≥ 93%
```

**重要な原則：**

```
スプライト用途では
「イラストとして綺麗か」よりも
「歩行8フレームで同じキャラに見えるか」
を最重要評価項目にする
```

**評価の優先順位：**

```
1位: 一貫性スコア（94%以上）
   → 歩行時にキャラが安定しているか

2位: 色ブレ確認（ΔE < 5）
   → 色が統一されているか

3位: 4方向テスト（全方向OK）
   → どの角度からでも認識できるか

4位: 顔の綺麗さ
   → イラスト品質は二次的
```

---

## 評価フロー実装チェックリスト

LoRA 学習後の評価を実行するチェックリスト：

### 準備フェーズ
- [ ] 基準プロンプト（ポジティブ・ネガティブ）を決定
- [ ] テスト用の LoRA Weight リスト（0.4～1.2）を準備
- [ ] 評価シート（CSV テンプレート）を用意

### Step 1-2: LoRA 強度テスト
- [ ] 5段階の Weight で画像生成
- [ ] 各結果を Face / Hair / Sleeve / Boots で評価
- [ ] Overall Score を記録

### Step 3: 方向テスト
- [ ] 4方向（Front/Left/Right/Back）で生成
- [ ] 各方向で形状ブレを確認
- [ ] 評価シートに記録

### Step 4: DWPose テスト
- [ ] 5ポーズ以上で DWPose + LoRA 生成
- [ ] 顔・袖・靴・武器の一貫性を確認
- [ ] 評価シートに記録

### Step 5: 一貫性スコア
- [ ] 8フレーム歩行を生成
- [ ] フレーム間で 3部位を評価
- [ ] 一致率を計算（94%以上で合格）

### Step 6: 色ブレ確認
- [ ] 各フレームから袖・靴・髪の色を抽出
- [ ] ΔE 値を計算
- [ ] ΔE < 5 で合格

### Step 7: 4方向歩行テスト
- [ ] 32フレーム（4方向 × 8フレーム）を生成
- [ ] 全方向での一貫性を確認
- [ ] 最終評価を記録

### レポート作成
- [ ] QualityReport JSON を生成
- [ ] 合格 / 再学習 を判定
- [ ] 改善点があれば記録

---



## 画像解像度

### スプライト向けでも高解像度推奨

```
推奨: 1024x1024
最低: 768x768
```

### ⚠️ NG パターン

```
❌ 64x64 を直接学習しない
```

### 解像度設定の理由

```
Step 1: 高解像度（1024x1024）で LoRA を学習
        → ディテールが正確に学習される
                ↓
Step 2: 生成時に高解像度で出力
                ↓
Step 3: DWPose で骨格抽出
                ↓
Step 4: 生成
                ↓
Step 5: 減色処理で スプライト解像度に変換
        → 低解像度での直接学習より品質が高い
```

---

## 学習後の推奨フロー

### 基本構成

```
Character LoRA + DWPose
        ↓
通常でもかなり揃う
```

### 推奨構成（高い一貫性が必要な場合）

```
Character LoRA
        ↓
Direction Master
        ↓
IP-Adapter
        ↓
DWPose
        ↓
生成
```

### 最大一貫性構成

```
Character LoRA + Direction Master + Reference Pack
        ↓
IP-Adapter
        ↓
DWPose
        ↓
全フレーム生成
        ↓
共通パレット生成
        ↓
減色処理
```

---

## KImageGraph 向け推奨フロー

KImageGraph ノードベースシステムでの実装フロー：

```
Character Definition ノード
  キャラクター定義（名前、特徴）
        ↓
Reference Images ノード
  学習用画像の読み込み
        ↓
Caption Generator ノード
  自動キャプション生成（オプション）
        ↓
Training Dataset ノード
  データセット構築
        ↓
LoRA Trainer ノード
  LoRA 学習実行
        ↓
Character LoRA モデル（出力）
        ↓
Master Generator ノード
  4方向マスター画像生成
        ↓
MasterPack（出力）
```

### 各ノードの役割

| ノード | 役割 | 入力 | 出力 |
|--------|------|------|------|
| Character Definition | キャラ情報の定義 | テキスト | 定義メタデータ |
| Reference Images | 画像の一括読み込み | フォルダパス | 画像配列 + メタデータ |
| Caption Generator | キャプション自動生成 | 画像配列 | キャプション付き画像 |
| Training Dataset | 学習用データセット構築 | キャプション付き画像 | 学習用パッケージ |
| LoRA Trainer | LoRA 学習実行 | 学習用パッケージ + 設定 | Character LoRA（.safetensors） |
| Master Generator | 4方向マスター生成 | Character LoRA + ポーズ定義 | 4方向マスター画像 |

---

## 一貫性を最大化するための工夫

### 学習データの質を上げる

**必須要素を明確に見える画像を増やす：**

```
髪型      - フロント、サイド、バックで異なる見え方を学習
袖        - 腕の動きに応じた袖の見え方を学習
靴        - 立ち、歩き、ジャンプでの見え方を学習
武器      - 保持、使用、非保持の状態を学習
```

### 4方向マスターを含める

```
学習データに Front, Left, Right, Back を必ず含める
        ↓
LoRA がそれぞれの方向での形状を学習
        ↓
Direction Master 生成時に高精度な結果が得られる
```

### データのバランス

```
推奨比率：
  Front   : 25%
  Left    : 25%
  Right   : 25%
  Back    : 25%
        ↓
各方向が均等に学習される
```

---

## 実践的な学習パイプライン例

### 推奨フロー（著者推奨）

```
Step 1: 50 枚程度の統一されたキャラ画像を収集
        必須: 4方向 × 複数ポーズ（Idle, Walk, Attack, Jump）
                ↓
Step 2: Character LoRA を学習
        Rank: 32, Alpha: 16, Learning Rate: 1e-4
                ↓
Step 3: 4方向マスター画像を生成
        Character LoRA + 方向別ポーズ定義
                ↓
Step 4: DWPose で骨格抽出
                ↓
Step 5: IP-Adapter で参照画像を適用（1.0～1.3）
                ↓
Step 6: 全フレームを生成
        複数モーション（Idle/Walk/Run/Attack など）
                ↓
Step 7: 共通パレット生成
        全フレームの色統計を取得
                ↓
Step 8: 減色処理
        統一パレットで全フレームを再量子化
                ↓
完成: 高一貫性のスプライトアニメーション
```

### 枚数目安

| フェーズ | 枚数 | 時間目安 |
|---------|------|---------|
| Step 1 収集・生成 | 50枚 | 2～4時間 |
| Step 2 LoRA学習 | - | 2～4時間 |
| Step 3 マスター生成 | 4枚 | 15分 |
| Step 4-6 フレーム生成 | 24～40枚 | 1～2時間 |
| Step 7-8 色処理 | - | 15分 |
| **合計** | **80～90枚** | **6～12時間** |

---

## よくある問題と対処法

### 問題① 学習後のモデルが重い / 生成が遅い

**原因：** Network Rank が高すぎる

**対応：**
```
Rank: 64 → 32 に下げて再学習
学習時間は短くなるが、一貫性はほぼ変わらない
```

### 問題② キャラが認識されない / 色が大きく変わる

**原因：** キャプションが不正確または短すぎる

**対応：**
```
キャプションに詳細を追加：
  × "character"
  ○ "hero_character, blue long sleeve coat, brown boots"
```

### 問題③ フレーム間でキャラの大きさが変わる

**原因：** Direction Master の教示データが不十分

**対応：**
```
① LoRA 学習データに 4方向バランス良く含める
② Direction Master 生成前にキャラのスケーリング補正
③ DWPose で骨格ベースのスケーリング統一
```

### 問題④ 高解像度で学習・生成は時間がかかる

**原因：** スペック不足

**対応：**
```
① GPU メモリが足りない場合:
   解像度: 1024×1024 → 768×768
   Batch Size を下げる
   
② CPU のみの場合:
   クラウド GPU サービス（Google Colab等）を利用
   
③ トータル時間を短縮したい場合:
   段階的学習（低解像度 → 高解像度）
```

---

## チェックリスト

LoRA 学習を進める際のチェックリスト：

### データ準備フェーズ
- [ ] 50～100枚のキャラ画像を収集した
- [ ] 4方向（Front/Left/Right/Back）を含めた
- [ ] 複数ポーズ（Idle/Walk/Attack/Jump など）を含めた
- [ ] 服装が統一されている（混在なし）
- [ ] 髪色・靴の色が統一されている
- [ ] フォルダ構成（画像 + txt キャプション）が正確

### キャプション作成フェーズ
- [ ] すべての画像にキャプションを作成した
- [ ] 「長袖」「靴」「髪色」を含めた
- [ ] キャプションが短めにまとめられている（1〜3行）
- [ ] 句読点は統一されている

### 学習設定フェーズ
- [ ] Network Rank/Alpha を設定（32/16 または 64/32）
- [ ] 学習率を設定（1e-4 推奨）
- [ ] エポック数を設定（データ量に応じて 10～30）
- [ ] 画像解像度を設定（1024×1024 推奨）

### 学習実行フェーズ
- [ ] LoRA 学習を実行した
- [ ] 学習ログを確認（Loss が低下）
- [ ] `.safetensors` または `.ckpt` が生成された

### 検証フェーズ
- [ ] LoRA を ComfyUI/WebUI に読み込んだ
- [ ] DWPose で複数ポーズを生成した
- [ ] フレーム間でキャラの形状がぶれていないか確認
- [ ] 色ブレがないか確認

### 後処理フェーズ
- [ ] Direction Master を生成した（必要に応じて）
- [ ] IP-Adapter を適用した（必要に応じて）
- [ ] 全フレーム共通パレット化した（スプライト用途）
- [ ] 減色処理を実行した

---

## 参考資料

- [スプライト画像の一貫性を保つ方法](./スプライト画像の一貫性を保つ方法.md) - LoRA 学習後の推奨フロー
- [IP-Adapter ガイド](./IP-Adapter.md) - IP-Adapter との組み合わせ方
- [Multi Reference IP-Adapter ガイド](./Multi-Reference-IP-Adapter.md) - 部位別参照の実装

---

## 外部リソース

- **Stable Diffusion WebUI** - LoRA 学習用 UI
- **ComfyUI** - ノードベース学習パイプライン
- **KImageGraph** - 本プロジェクトのノードベースエディタ
