# ゲームBGMの作成手順（アクションゲーム）

<style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style>

アクションゲームのBGMは、RPGのように「楽曲を聴かせる」よりも、次の目的を優先します。

```text
プレイヤーの操作を加速させる
状況の変化を伝える
緊張感を維持する
```

そのためK-Music-Graphでは、次の設計が有効です。

```text
メロディ中心
  ↓
リズム中心
```

## Step1 シーン定義

曲を作る前にゲーム状況を定義します。

例:

```text
ステージ探索
雑魚戦
中ボス
ボス
タイムアタック
```

型:

```typescript
type ActionScene =
  | "Stage"
  | "Combat"
  | "MiniBoss"
  | "Boss"
  | "Chase";
```

## Step2 エネルギー設計

アクションゲームでは最重要です。

ステージ:

```text
40 ↓ 50 ↓ 60
```

雑魚戦:

```text
60 ↓ 80 ↓ 70
```

ボス:

```text
60 ↓ 80 ↓ 100 ↓ 90
```

K-Music-Graph:

```text
Scene
  ↓
EnergyCurve
```

## Step3 BPM決定

目安:

```text
探索       100～120
戦闘       130～150
ボス       140～180
高速戦闘   180～220
```

例:

```text
Action Boss
  ↓
160 BPM
```

## Step4 コード進行

アクションゲームは、長いコード進行より短いループが向いています。

ダーク系:

```text
Dm Bb F C
```

ヒーロー系:

```text
Am F C G
```

## Step5 リズム先行

RPG:

```text
メロディ
  ↓
伴奏
```

アクション:

```text
ドラム
  ↓
ベース
  ↓
リフ
  ↓
メロディ
```

## Step6 ドラム設計

基礎:

```text
Kick
Snare
HiHat
```

例:

```text
Kick   1 1& 3 3&
Snare  2 4
HiHat  16分
```

## Step7 ベース設計

アクションゲームはオスティナートを多用します。

例（Dm）:

```text
D A D A
```

16分反復:

```text
D A D A
```

## Step8 ギター/ストリングスリフ

主旋律よりリフを先に作る構成が有効です。

例:

```text
D5 D5 F5 A5
```

繰り返し:

```text
D D F A
```

## Step9 メロディ

アクションゲームのメロディは短くします。

RPG:

```text
16小節旋律
```

アクション:

```text
2～4小節モチーフ
```

例:

```text
A C D F
```

反復して定着させます。

## Step10 アダプティブ化

K-Music-Graphの強みです。

EnemyCount 0:

```text
Padのみ
```

EnemyCount 3:

```text
Drums追加
```

EnemyCount 10:

```text
Choir追加
```

BossHP 30%:

```text
Phase2
```

## K-Music-Graph推奨ノード

```text
Scene
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
Drum Generator
  ↓
Bass Generator
  ↓
Riff Generator
  ↓
Melody Generator
  ↓
Counter Melody
  ↓
Arrangement
  ↓
Humanize
```

## ボス戦の完成例

```text
Boss
  ↓
160 BPM
  ↓
Drums Epic
  ↓
Bass Ostinato
  ↓
Riff D D F A
  ↓
Melody A C D F
  ↓
Choir
  ↓
Brass
  ↓
Final Boss Mix
```

アクションゲーム向けでは、`Melody Generator` より前に `Drum Generator`、`Bass Generator`、`Riff Generator` を置く構成が有効です。  
実際のアクションBGMはメロディよりリズムとリフが中心になるため、この順序の方が自然な楽曲になりやすくなります。

## アクション用ノード構成を実装

アクションゲーム専用では、RPG向けの「Melody中心」ではなく「Rhythm中心」へノード構造を変更します。

### Action Music Graph 全体構成

```text
Scene
  ↓
ActionPreset
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
Rhythm Layer
  ↓
Bass Layer
  ↓
Riff Layer
  ↓
Melody Layer
  ↓
Arrangement
  ↓
Humanize
  ↓
Output
```

### 1. ActionPreset

シーンから全体構成を決定します。

```typescript
export type ActionPreset =
  | "Stage"
  | "Combat"
  | "MiniBoss"
  | "Boss"
  | "FinalBoss"
  | "Chase";
```

Boss時の生成例:

```text
BPM 150-180
Energy 60-100
Drums Epic
Bass Ostinato
Riff Aggressive
Humanize BossBattle
```

### 2. Rhythm Layer

最重要レイヤーです。  
Drum Generator:

- 入力: `EnergyCurve`, `TempoCurve`
- 出力: `DrumPattern`

パターン:

```text
Theme
BuildUp
Climax
Phase2
```

例:

```text
Kick   1 1& 3 3&
Snare  2 4
HiHat  16分
```

### 3. Bass Layer

ドラムの次に重要です。  
Bass Generator:

- 入力: `ChordProgression`, `EnergyCurve`
- 出力: `BassPattern`

例:

```text
Dm
↓
D A D A
↓
D2 A2 D3 A2
```

### 4. Riff Layer

アクションゲーム特有の中心レイヤーです。

```text
RPG      -> 主旋律中心
Action   -> リフ中心
```

Riff Generator:

- 入力: `Scale`, `Chord`, `Energy`
- 出力: `RiffData`

例:

```text
D D F A
```

16分化:

```text
D5 D5 F5 A5
```

ループ:

```text
D D F A
D D F A
D D F A
```

### 5. Melody Layer

主旋律レイヤーです。

- 入力: `Motif`
- 推奨: 4小節以内

例:

```text
A C D F
```

### 6. Counter Layer

ボス戦以上で有効です。

- 入力: `Main Melody`
- 出力: `Horn`, `Choir`, `Strings`

### 7. Arrangement Layer

各楽器へ展開します。

- 入力: `Melody`, `Bass`, `Riff`
- 出力: `Strings`, `Brass`, `Choir`, `Bass`, `Percussion`

### 8. Adaptive Music

K-Music-Graphの強みです。

```text
EnemyCount 0-3   -> Stage
EnemyCount 4-10  -> Combat
EnemyCount 11+   -> Climax

BossHP 100-50    -> Phase1
BossHP 50-0      -> Phase2
```

### ノード定義

```text
Composition
│
├─ DrumGenerator
├─ BassGenerator
├─ RiffGenerator
├─ MelodyGenerator
├─ CounterMelody
├─ OstinatoGenerator
└─ HarmonyGenerator
```

### AI生成時の流れ

自然言語:

```text
高速アクションゲームのボス戦第二形態あり
```

AI出力:

```json
{
  "preset": "FinalBoss",
  "bpm": 170,
  "riff": "Aggressive",
  "bass": "Ostinato",
  "drums": "Epic",
  "humanize": "FinalBoss"
}
```

ノード生成:

```text
BossPreset
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
DrumGenerator
  ↓
BassGenerator
  ↓
RiffGenerator
  ↓
MelodyGenerator
  ↓
CounterMelody
  ↓
Arrangement
  ↓
Humanize
```

K-Music-Graphに実装する場合、最重要は `Riff Generator` の追加です。  
アクション専用プリセットでは **Drums → Bass → Riff → Melody** の順に生成することで、実際のゲーム音楽に近い結果を作りやすくなります。

## 関連ドキュメント

- [MusicGraph](../index.md)
- [ゲームBGMの作成](./ゲームBGMの作成.md)
- [ゲームBGMの作成手順](./ゲームBGMの作成手順.md)
