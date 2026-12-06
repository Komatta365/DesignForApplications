# ゲームBGMの作成手順（RPG）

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

## 1. 目的

このドキュメントは、RPG向けBGMを設計・作曲するための手順を定義します。

RPG音楽では、次の3要素が特に重要です。

```text
テーマ性
記憶に残る旋律
シーンとの結び付き
```

アクションゲームのような瞬間的な盛り上がりだけでなく、長時間聴ける世界観と覚えやすい旋律を重視します。

実装時の構造は「[K-Music-Graph RPG Music System](./K-Music-Graph%20RPG%20Music%20System.md)」、Section形式は「[03_K-Music-Graph_JSONSchema](./03_K-Music-Graph_JSONSchema.md)」を参照します。

## 2. RPG音楽の設計方針

RPGでは、曲を先に作らず次の順で設計します。

```text
ゲーム
  ↓
シーン
  ↓
感情
  ↓
音楽
```

良い例:

```text
雪国の町
  ↓
静か
温かい
少し寂しい
  ↓
木管中心
テンポは遅め
優しい旋律
```

悪い例:

```text
とりあえずコード進行を作る
```

## 3. シーン定義

最初に、どの用途の楽曲かを明確にします。

### 町

特徴:

```text
安心
休息
日常
```

目安:

```text
Energy 10～30
Tension 0～20
```

### フィールド

特徴:

```text
冒険
旅
期待
```

目安:

```text
Energy 20～50
Tension 10～30
```

### 探索

特徴:

```text
長時間再生
変化が必要
飽きにくい
```

目安:

```text
Energy 20～40
Tension 10～30
```

### ダンジョン

特徴:

```text
不安
緊張
未知
```

目安:

```text
Energy 10～30
Tension 50～80
```

### 戦闘

特徴:

```text
緊迫
スピード感
興奮
```

目安:

```text
Energy 70～100
Tension 70～100
```

### ボス

特徴:

```text
威圧感
ドラマ性
絶望感
```

目安:

```text
Energy 80～100
Tension 90～100
```

## 4. 感情設計

シーンを音楽パラメータへ変換します。

```typescript
interface MusicIntent {
  mood: string;
  energy: number;
  tension: number;
  complexity: number;
}
```

### Mood

曲の感情です。

例:

```text
平和
温かい
神秘的
悲しい
勇敢
絶望
```

### Energy

勢いを表します。

```text
0: 静寂
50: 通常
100: 最大
```

### Tension

緊張感を表します。

```text
0: 安心
50: 警戒
100: 危機
```

### Complexity

伴奏や対旋律の複雑さを表します。

```text
単純な伴奏
  ↓
複雑な対位法
```

## 5. 世界観テーマ設計

RPGでは曲より先に作品のテーマを作ります。

### 主人公テーマ

例:

```text
A C D F
```

### 敵テーマ

例:

```text
A F E C
```

主人公テーマの反行として使うと、敵と主人公をテーマ的に結び付けられます。

### 国・地域テーマ

例:

```text
雪国テーマ
帝国テーマ
砂漠テーマ
```

### ラスボステーマ

既存テーマを変奏します。

プレイヤーには、聞き覚えがある印象を与えます。

```text
主人公テーマ
  ↓
変調
  ↓
不協和化
  ↓
ラスボステーマ
```

## 6. モチーフ設計

モチーフはRPG音楽の核です。

原則は4～8音で作ることです。

例:

```text
A C D F
```

悪い例:

```text
A C# F Bb E G# C D F
```

複雑すぎるモチーフは、覚えにくく、変奏にも不向きです。

モチーフの条件:

```text
覚えやすい
短い
反復しやすい
変奏しやすい
```

## 7. メロディ設計

モチーフからメロディを構築します。

基本構造:

```text
A
A'
B
A''
```

- `A`: 原形
- `A'`: 変奏
- `B`: 対比
- `A''`: 回帰

最初は完全な旋律ではなく、モチーフを繰り返しながら展開します。

## 8. 探索BGM

探索曲は最も長時間再生されるため、次を重視します。

```text
印象的過ぎない
飽きない
自然に変化する
```

### 推奨構成

```text
Intro
  ↓
Ambient
  ↓
MelodyA
  ↓
MelodyB
  ↓
Variation
  ↓
Ambient
```

### 推奨小節数

| Section | Bars |
|---|---:|
| Intro | 4 |
| Ambient | 8 |
| MelodyA | 16 |
| MelodyB | 16 |
| Variation | 8 |

### 推奨遷移

```text
Ambient
  ↓
MelodyA
  ↓
MelodyB
  ↓
Variation
  ↓
Ambient
```

### バリエーション

| Variation | 楽器・役割 |
|---|---|
| Calm | Pad、Piano |
| Main | Pad、Piano、Flute |
| High | Strings、Flute |
| Sparse | Pad、Bell |
| Adventure | Percussion追加 |
| Scenic | Choir、Strings、Bell |

### 探索BGMの定量的な設計基準

探索BGMは名曲として印象的であることより、30分～1時間聴いても疲れず、世界観を感じられることを優先します。

```json
{
  "scene": "Exploration",
  "energy": 20,
  "tension": 20,
  "complexity": 40,
  "memorability": 60
}
```

目安:

| 項目 | 推奨値 |
|---|---:|
| Energy | 10～40 |
| Tension | 10～30 |
| Complexity | 20～50 |
| Memorability | 50～70 |

ループ時間は`90～180秒`、理想は約`120秒`です。30秒以下のループは避けます。

セクション構成は用途に応じて段階的にします。

```text
最小
Ambient - MelodyA - MelodyB

推奨
Intro - Ambient - MelodyA - MelodyB - Variation

上級
Intro - Ambient - MelodyA - MelodyB - Sparse - Adventure - Scenic
```

`90 BPM、4/4`では、推奨構成の合計は約52小節、約140秒です。

モチーフは強すぎるテーマを避け、原則4～6音にします。

```text
良い例
A C D F

避ける例
15音以上
大跳躍
高速フレーズ
```

主旋律の音域は原則1オクターブ以内とし、目安はC4～C5です。2オクターブ以上の広い跳躍は避けます。

コード進行は安定性を優先します。

```text
I - V - vi - IV
D - A - Bm - G

または
I - iii - IV - V
```

バリエーションは最低3、推奨5～7種類です。

```text
Ambient
Main
High
Sparse
Adventure
Scenic
```

遷移は短い4小節ごとではなく、通常は16小節ごとを推奨します。

再生比率の例:

```json
{
  "Ambient": 20,
  "Main": 40,
  "High": 15,
  "Sparse": 10,
  "Adventure": 10,
  "Scenic": 5
}
```

同じSectionの連続再生を禁止し、直近2Sectionの履歴を保持します。

```json
{
  "excludeCurrent": true,
  "cooldownHistory": 2
}
```

探索のレイヤー数は、通常は3～6レイヤーです。

```text
Pad
Piano
Flute
Strings
Bell
```

Sectionごとの推奨Energy:

| Section | Energy |
|---|---:|
| Ambient | 10 |
| Main | 30 |
| High | 40 |
| Sparse | 5 |
| Adventure | 60 |
| Scenic | 20 |

隣接Section間のEnergy差は±30以内が扱いやすいです。

### Exploration Score

探索BGMは次の4項目で評価します。

| 指標 | 重み | 評価内容 |
|---|---:|---|
| LoopScore | 30% | 長時間再生時のループ違和感 |
| VariationScore | 25% | バリエーション量と自然さ |
| ThemeScore | 20% | モチーフ再利用率 |
| LongPlayScore | 25% | 30分再生時の疲労度 |

```text
ExplorationScore =
LoopScore        * 0.30 +
VariationScore   * 0.25 +
ThemeScore       * 0.20 +
LongPlayScore    * 0.25
```

探索Sectionには最低限、次のメタデータを持たせます。

```json
{
  "bars": 16,
  "energy": 30,
  "tension": 20,
  "rarity": 10,
  "cooldownBars": 16,
  "loopable": true
}
```

探索グラフ全体は次の基準を満たします。

```text
ループ時間: 90～180秒
Variation: 5種類以上
Energy: 10～60
Tension: 10～30
同じSection連続禁止
```

## 9. ダンジョンBGM

ダンジョンでは旋律より環境と緊張感を優先します。

構成:

```text
Drone
  ↓
Tension
  ↓
Mystery
```

- `Drone`: 世界観を維持する低音レイヤー
- `Tension`: 警戒感、不協和、低音パーカッション
- `Mystery`: ベル、逆再生、高音ストリングス

推奨遷移:

```text
Drone
  ├─ TensionA
  ├─ TensionB
  └─ Mystery

TensionA → Drone
TensionB → Drone
Mystery → Drone
```

## 10. 戦闘BGM

戦闘曲はリズムとエネルギー変化を重視します。

構成:

```text
Intro
  ↓
BuildUp
  ↓
Main
  ↓
Climax
```

- `BuildUp`: 戦闘開始、リズム密度上昇
- `Main`: 主旋律、敵との対峙
- `Climax`: 最大盛り上がり

ボス戦では`Phase2`を追加します。

```text
100～70%: BuildUp
69～30%: Main / Climax
29～0%: Phase2
```

## 11. ハーモニー

町、フィールド、ボスで基準となるコード進行例を用意します。

### 町

```text
I
V
vi
IV
```

### フィールド

```text
I
iii
IV
V
```

### ボス

```text
i
♭II
VI
V7
```

探索ではコード進行を複雑にせず、レイヤーと旋律の変化でバリエーションを作ります。

## 12. アレンジ

メロディを楽器へ割り当てます。

### 町

```text
Flute
Piano
Accordion
```

### フィールド

```text
Flute
Strings
Harp
```

### ダンジョン

```text
Low Strings
Synth Pad
Wind / Noise
```

### ボス

```text
Strings
Brass
Choir
Percussion
```

レイヤーは次の役割へ分けます。

```text
Ambient
Melody
Counter Melody
Percussion
Environmental Sound
```

## 13. モチーフ変奏

テーマの統一感を保つため、モチーフを制約付きで変奏します。

### Pitch

```text
Transpose
Invert
Retrograde
Octave
```

- `Transpose`: 移調
- `Invert`: 反行
- `Retrograde`: 逆行
- `Octave`: オクターブ変更

### Rhythm

```text
Density
Syncopation
Swing
Augmentation
Diminution
```

- `Density`: 音数変化
- `Syncopation`: シンコペーション
- `Swing`: スウィング
- `Augmentation`: 音価拡大
- `Diminution`: 音価圧縮

### Ornament

```text
Grace Note
Trill
Mordent
```

装飾はモチーフを隠しすぎない範囲で使用します。

## 14. Adaptive Music設計

RPGではゲーム状況によって音楽を変化させます。

### Energy変化

```text
20: Piano
  ↓
50: Strings追加
  ↓
80: Brass追加
  ↓
100: Percussion追加
```

### Tension変化

```text
安心
  ↓
警戒
  ↓
危険
  ↓
戦闘
```

レイヤーを段階的に追加すると、曲を切り替えずに緊張感を変えられます。

```typescript
interface MusicState {
  energy: number;
  tension: number;
  danger: number;
  complexity: number;
}
```

## 15. 遷移設計

セクション遷移は曲の途中ではなく、小節境界またはSection終了に揃えます。

```typescript
type SyncMode =
  | "Immediate"
  | "NextBar"
  | "SectionEnd";
```

探索→ダンジョンは専用の遷移Sectionを使います。

```text
Exploration
  ↓
DungeonEntry（8 Bars）
  ↓
Dungeon
```

探索からダンジョンへは約2小節のクロスフェードを推奨します。

```text
Flute: 1小節フェードアウト
Bell: 1小節フェードアウト
Drone: 2小節フェードイン
Noise: 3小節フェードイン
```

## 16. RPG音楽チェックリスト

作曲完了前に確認します。

### テーマ

- [ ] 主人公テーマがある
- [ ] 世界観テーマがある
- [ ] モチーフが4～8音でまとまっている
- [ ] 敵テーマやラスボステーマと関連付けられている

### メロディ

- [ ] `A / A' / B / A''`構成になっている
- [ ] 覚えやすい
- [ ] 反復のバランスが取れている
- [ ] 変奏後もモチーフが認識できる

### 探索

- [ ] 10分以上聴ける
- [ ] バリエーションがある
- [ ] ループで違和感がない
- [ ] EnergyとTensionの変化が自然

### ダンジョン

- [ ] 緊張感がある
- [ ] 長時間再生可能
- [ ] Drone、Tension、Mysteryの役割が分離されている

### 戦闘

- [ ] 盛り上がりがある
- [ ] ボスとの差別化がある
- [ ] Phase変化がある
- [ ] BuildUp、Main、Climaxへ自然に接続できる

### 全体

- [ ] 世界観が統一されている
- [ ] テーマが再利用されている
- [ ] Transitionを考慮できる
- [ ] Adaptive Musicに対応できる
- [ ] MIDIまたはAudioへ出力可能

## 結論

RPGのBGMは、次の順で設計します。

```text
シーン
  ↓
感情
  ↓
テーマ
  ↓
モチーフ
  ↓
メロディ
  ↓
ハーモニー
  ↓
アレンジ
  ↓
変奏
  ↓
Adaptive Music
```

特に、次の4要素がRPGらしい一貫した世界観と長時間聴けるBGMを作る上で重要です。

```text
Theme
Motif
Variation
Adaptive Music
```
