# ゲームBGMの作成手順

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

ゲームBGMを作る手法は大きく5段階あります。  
K-Music-Graphを作るなら、単なる「作曲」ではなく、

```text
シーン設計
  ↓
感情設計
  ↓
セクション設計
  ↓
作曲
  ↓
アダプティブ化
```

として考えると整理しやすくなります。

## 1. シーン設計

最初に決めるべきなのは曲ではなく用途です。

```text
町
フィールド
ダンジョン
戦闘
ボス
ラスボス
イベント
エンディング
```

例えば:

```text
雪山ダンジョン
```

なら:

```text
寒い
孤独
危険
探索
```

という感情を定義します。

## 2. Energy設計

作曲前にエネルギーカーブを作ります。

町:

```text
20
↓
30
↓
40
↓
30
```

ボス戦:

```text
40
↓
60
↓
80
↓
100
↓
90
```

K-Music-Graphなら

```text
Scene
  ↓
EnergyCurve
```

を必須にすると良いです。

## 3. セクション設計

J-POP型の

```text
Aメロ
Bメロ
サビ
```

はゲームと相性が悪く、ゲーム向けには次がおすすめです。

```text
Intro
Theme
Variation
BuildUp
Climax
Loop
```

町:

```text
Intro
Theme
Variation
Loop
```

戦闘:

```text
Intro
Theme
BuildUp
Climax
Loop
```

ボス:

```text
Intro
Theme
BuildUp
Climax
Phase2
Loop
```

## 4. モチーフ作曲

最重要です。  
いきなりメロディを作らず、まずモチーフを作ります。

```text
モチーフ例: C D G E
```

4音だけで十分です。  
その後、

```text
Motif
  ↓
Phrase
  ↓
Variation
```

へ展開します。

例:

```text
A A' B A
```

## 曲のバリエーションを用意するコツ

ゲームBGMのバリエーションを増やすコツは、曲を増やすのではなく「変化させる軸」を増やすことです。K-Music-Graphでは、モチーフ、編曲、リズム、装飾、緊張度を別ノードとして管理するのが効果的です。

### 1. メロディは1つ、編曲を変える

初心者はMelodyA、MelodyB、MelodyC、MelodyDのように新しいメロディを大量に作りがちです。しかしゲームBGMでは、次のように同じモチーフを残して編曲だけを変えた方が統一感が出ます。

```text
原型
F# A B A

Variation 1
Flute

Variation 2
Oboe

Variation 3
Strings

Variation 4
Bell + Choir
```

プレイヤーには「同じ曲なのに変化している」と感じてもらえます。

### 2. レイヤーをON/OFFする

ゲーム音楽で最も効果的な方法です。

```text
Base
Pad
Piano

Layer1
Strings

Layer2
Percussion

Layer3
Choir
```

組み合わせ例:

```text
A: Pad + Piano
B: Pad + Piano + Strings
C: Pad + Piano + Strings + Percussion
D: Pad + Piano + Choir
```

レイヤーが4トラックでも、組み合わせによって多くのパターンを生成できます。

### 3. コードは同じで旋律だけを変える

探索BGMでは、コード進行を固定して旋律の方向だけを変えると自然に接続できます。

```text
コード
D | A | Bm | G

固定

MelodyA
上昇

MelodyB
下降

MelodyC
休符多め

MelodyD
高音中心
```

同じコード進行を使うため、セクション間で和声的な違和感を抑えられます。

### 4. 楽器を減らす

楽器を増やすより、抜くことで効果が出る場合があります。

```text
通常
Pad
Piano
Flute
Strings

Variation
Pad
Bell
```

急に音が減ることで広さや休息感を作れます。RPGや探索BGMで特に有効です。

### 5. リズムを変える

メロディを変更しなくても、リズムだけで印象を大きく変えられます。

```text
通常
1拍 | 1拍 | 1拍 | 1拍

Variation
付点8分 | 4分
```

楽器が同じでも別のフレーズとして聞こえます。

### 6. オクターブを変える

制作コストが低いバリエーションです。

```text
MelodyA
Flute

MelodyA_High
+12 Semitone

MelodyA_Low
-12 Semitone
```

同じフレーズでも、音域によって明るさや重さが変わります。

### 7. コール＆レスポンスを使う

探索BGMでは、楽器同士で会話する構成がおすすめです。

```text
PatternA
Flute
F# A B A

PatternB
Oboe
E D F# E

遷移
A → B → A → B
```

旋律が短い往復になるため、会話しているように聞こえます。

### 8. ランダムフレーズを追加する

K-Music-Graphでは、装飾用の短いフレーズを確率再生できます。

```text
BirdA / BirdB / BirdC
BellA / BellB / BellC
```

Ambient再生中に、次のような低確率で鳴らすと反復を目立たせにくくなります。

```text
5%
10%
15%
```

ランダムフレーズは主旋律を壊さず、セクションの規則性を残しながら変化を加えられます。

### 9. 緊張度で変化させる

各Sectionに緊張度を持たせると、曲を切り替えずに段階的に盛り上げられます。

| Tension | レイヤー構成 |
|---:|---|
| 0 | Pad + Piano |
| 30 | Pad + Piano + Strings |
| 60 | + Percussion |
| 90 | + Low Brass |

緊張度が上がっても主旋律を維持し、レイヤー追加とリズム密度で変化させる構成が扱いやすいです。

## K-Music-Graph向けのバリエーション構造

曲を量産するのではなく、次の軸を組み合わせます。

```text
Motif
├─ A
└─ B

Orchestration
├─ Light
├─ Normal
└─ Rich

Rhythm
├─ Normal
├─ Sparse
└─ Dense

Decoration
├─ BellA
├─ BellB
└─ BirdA
```

組み合わせ例:

```text
MotifA + Light + Sparse + BellA
MotifA + Rich + Dense + BirdA
```

元のモチーフが同じでも、編成、リズム、装飾によって印象は大きく変わります。実際のゲーム制作では、新しいメロディを10個作るより、モチーフ2個、レイヤー4個、装飾フレーズ10個を組み合わせる方が少ない作業量で多様なバリエーションを生成できます。

## 5. ハーモニー作成

コード進行を設計します。

町:

```text
I V vi IV
```

戦闘:

```text
i VII III VII
```

ボス:

```text
i bII dim V7
```

## 6. 対旋律を作る

初心者作曲の多くは主旋律のみですが、ゲームBGMでは主旋律と対旋律の両立が重要です。

主旋律:

```text
C D E G
```

対旋律:

```text
G F E C
```

## 7. オスティナート

ゲーム音楽の定番です。

```text
C G E G
C G E G
C G E G
```

以下で多用します。

```text
探索
緊張
戦闘
ボス
```

## 8. アレンジ

Energyに応じて楽器を追加します。

町:

```text
Piano
Strings
```

探索:

```text
Piano
Strings
Pad
```

戦闘:

```text
Strings
Brass
Percussion
```

ラスボス:

```text
Strings
Brass
Choir
Percussion
```

## 9. アダプティブ化

K-Music-Graph最大の特徴です。

普通の曲:

```text
固定再生
```

K-Music-Graph:

```text
Danger
  ↓
Energy
  ↓
Composition
```

例:

```text
Danger 0
  ↓
Piano

Danger 50
  ↓
Strings追加

Danger 100
  ↓
Brass / Choir / Percussion
```

## K-Music-Graph向け推奨生成フロー

```text
自然言語
  ↓
MusicIntent
  ↓
SceneType
  ↓
Duration
  ↓
SectionPlan
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
Motif
  ↓
Phrase
  ↓
Variation
  ↓
Counter Melody
  ↓
Harmony
  ↓
Arrangement
  ↓
Adaptive Music
  ↓
Performance
  ↓
Audio
```

特にゲームBGMで品質を大きく左右するのは次の5つです。

```text
EnergyCurve
Motif
Variation
Counter Melody
Arrangement
```

この5つを中心にK-Music-GraphのComposition層を設計すると、単調な自動生成ではなく、ゲームらしい展開のあるBGMを作れるようになります。

## 戦闘BGMの例

K-Music-Graphで生成することを前提にした、通常戦闘BGMの具体例です。

### シーン

```text
RPG通常戦闘

・プレイヤー有利
・テンポ良く戦う
・緊張感あり
・1分程度でループ
```

### MusicIntent

```json
{
  "scene": "Battle",
  "mood": "Heroic",
  "energy": 80,
  "complexity": 70,
  "duration": 60,
  "loop": true
}
```

### Section構成

```text
Intro
Theme
BuildUp
Climax
Loop
```

#### 配分

```text
Intro      8 Bars
Theme     16 Bars
BuildUp   16 Bars
Climax    16 Bars
Loop       8 Bars

合計: 64 Bars
```

### Energy Curve

```text
20
↓
50
↓
80
↓
100
↓
85
```

```json
{
  "points": [
    { "bar": 0, "energy": 20 },
    { "bar": 8, "energy": 50 },
    { "bar": 24, "energy": 80 },
    { "bar": 40, "energy": 100 },
    { "bar": 56, "energy": 85 }
  ]
}
```

### Tempo Curve

Battleプリセット:

```text
Min BPM = 120
Max BPM = 160
```

変換:

```text
120
↓
130
↓
145
↓
160
↓
150
```

### コード進行

Theme:

```text
Am
F
C
G
```

BuildUp:

```text
F
G
Am
Am
```

Climax:

```text
Dm
Am
F
E7
```

Loop:

```text
Am
F
C
G
```

### Motif

戦闘テーマ:

```text
A4 C5 E5 G5
```

特徴:

```text
上昇型
4音
覚えやすい
```

### Phrase

構造:

```text
A
A'
B
A
```

例:

```text
A:  A C E G
A': A C E A
B:  G E D C
A:  A C E G
```

### Counter Melody

Strings:

```text
E
D
C
A
```

ホルン:

```text
A
C
B
G
```

### Ostinato

戦闘感を出す繰り返しパターン:

```text
A E A C
A E A C
A E A C
```

16分主体で構成します。

### 楽器構成

Melody:

```text
Strings Lead
```

Counter:

```text
French Horn
```

Harmony:

```text
Strings Pad
```

Ostinato:

```text
Low Strings
```

Rhythm:

```text
Timpani
Taiko
Snare
```

### Arrangement

Energyに応じて追加:

```text
Energy 20: Strings + Pad
Energy 50: Horn追加
Energy 80: Percussion追加
Energy 100: Choir追加
```

### K-Music-Graph ノード例

```text
Song
  ↓
SectionPlan
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
Chord Progression
  ↓
Motif
  ↓
Phrase
  ↓
Variation
 ├─ Main Melody
 ├─ Counter Melody
 └─ Ostinato
  ↓
Strings / Horn / Choir / Percussion
  ↓
Mixer
  ↓
Reverb
  ↓
Limiter
  ↓
Output
```

### 自然言語入力例

入力:

```text
王道JRPGの通常戦闘曲。
勇者が優勢。
テンポが良く熱い。
ストリングス主体。
1分でループ。
```

理想の自動構築:

```text
Battle
↓
64 Bars
↓
Intro / Theme / BuildUp / Climax / Loop
↓
EnergyCurve生成
↓
TempoCurve生成
↓
Motif生成
↓
Counter Melody生成
↓
Arrangement生成
```

特に戦闘曲は、**主旋律 / 対旋律 / オスティナート** の3層構造にすると、ゲーム音楽らしい厚みが出ます。K-Music-GraphのCompositionノードとしても扱いやすい構成です。

## ボス戦向けに発展

ボス戦BGMでは、通常戦闘曲の発展版ではなく、次の流れを表現する必要があります。

```text
敵の存在感
  ↓
緊張
  ↓
絶望
  ↓
反撃
  ↓
クライマックス
```

K-Music-Graphでは `Battle` ではなく、`Boss Battle` 専用のセクション生成ルールを持つ設計が有効です。

### ボス戦の標準構成

90秒ループ:

```text
Intro
↓
Theme
↓
BuildUp
↓
Climax
↓
Phase2
↓
Loop
```

128小節例:

```text
Intro      8
Theme      24
BuildUp    24
Climax     32
Phase2     24
LoopStart  16
```

### Energy Curve

通常戦闘:

```text
20 ↓ 50 ↓ 80 ↓ 100 ↓ 85
```

ボス戦:

```text
30 ↓ 60 ↓ 80 ↓ 100 ↓ 95 ↓ 85
```

```mermaid
graph LR
  I[Intro 30] --> T[Theme 60] --> B[BuildUp 80] --> C[Climax 100] --> P[Phase2 95] --> L[Loop 85]
```

### Tempo Curve

Catmull-Rom補間前:

```text
110 ↓ 125 ↓ 140 ↓ 160 ↓ 150 ↓ 145
```

補間後イメージ:

```text
110 112 115 118 122 127 133 140 147 154 160 158 155 150 148 145
```

### ボス専用Composition

通常戦闘:

```text
Motif
↓
Phrase
↓
Counter Melody
```

ボス戦:

```text
Motif
↓
Phrase
↓
Counter Melody
↓
Ostinato
↓
Ornament
```

### ボスモチーフ

主旋律そのものより、敵のテーマを短いモチーフとして定義します。

例:

```text
A C Bb F#
```

特徴:

```text
短い
覚えやすい
不安定
```

再利用:

```text
Theme
BuildUp
Phase2
```

### BuildUp

徐々に密度を増やします。

音数:

```text
Theme 40%
↓
BuildUp 70%
```

楽器:

```text
Strings
↓
Strings + Horn + Percussion
```

### Climax

最大出力でレイヤーを追加します。

```text
Choir
Brass
Timpani
```

コード進行もテンションを上げます。

```text
i VII III VII
↓
i bII dim V7
```

### Phase2

ボス戦らしさを作る重要区間です。

```text
HP 50%
↓
曲変化
```

```typescript
export interface PhaseSection {
  phase: number;
  enterCondition: string;
  energyMultiplier: number;
}
```

```typescript
{
  phase: 2,
  enterCondition: "BossHP <= 50",
  energyMultiplier: 1.2
}
```

### Adaptive Layer

ボス戦で最も重要な制御です。

```text
Layer1: Strings
Layer2: Percussion
Layer3: Choir
Layer4: Brass
```

Danger連動:

```text
0   → Strings
50  → Percussion
80  → Choir
100 → Brass
```

### K-Music-Graph用ノード構成

```text
MusicIntent
  ↓
Scene(Boss)
  ↓
Duration(90sec)
  ↓
SectionPlan
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
Motif(Boss Theme)
  ↓
Phrase
  ↓
Variation
  ↓
Counter Melody
  ↓
Ostinato
  ↓
Ornament
  ↓
Strings / Brass / Choir / Percussion
  ↓
Adaptive Layers
  ↓
Mixer
  ↓
Master
```

### ラスボス向け拡張

```text
Intro
Theme
BuildUp
Climax
Phase2
Phase3
Finale
Loop
```

Phaseごとに次を変更します。

```text
Harmony変更
Tempo変更
Instrumentation変更
```

これにより、例えば「氷の竜との最終決戦。第2形態で覚醒する」のような自然言語入力から、

```text
Boss
↓
Phase2あり
↓
EnergyCurve再生成
↓
TempoCurve再生成
↓
Adaptive Layer生成
```

まで自動構築しやすくなります。

K-Music-Graphのボス戦BGMは、**テーマモチーフの反復 / Phase変化 / Adaptive Layer** の3つを中心に設計するのが有効です。

## Phase2の具体的なコード進行

Phase2は単にコードを変えるだけでなく、次の役割を音楽で表現します。

```text
Phase1 = ボスのテーマ提示
Phase2 = 覚醒・変身・本気
```

K-Music-Graphでは、Phase2専用の進行テンプレートを持つ設計が有効です。

### パターン1: 王道JRPG覚醒型

Phase1:

```text
Am
F
C
G
```

Phase2:

```text
Dm
Bb
F
C

Dm
Bb
Gm
A7
```

特徴:

```text
短調を強調
緊張感増加
最後にA7でループ回帰
```

Energy:

```text
80 → 95
```

### パターン2: ラスボス型

キー:

```text
D Minor
```

Phase2:

```text
Dm
Eb
Bb
A

Dm
Bb
Gm
A7
```

ローマ数字:

```text
i
♭II
VI
V

i
VI
iv
V7
```

特徴:

```text
♭II使用
不気味
絶望感
```

FFやペルソナ系に近い雰囲気です。

### パターン3: ダークファンタジー

Phase2:

```text
Em
C
Am
B7

Em
D
C
B7
```

特徴:

```text
下降進行
重苦しい
終わらない戦い
```

### パターン4: 神・古代兵器

Phase2:

```text
F#m
D
A
E

F#m
E
D
C#
```

特徴:

```text
壮大
神秘的
英雄譚
```

モンハン後半戦向きの雰囲気です。

### Phase2専用コード型

```typescript
export type BossPhaseStyle =
  | "Awakening"
  | "Despair"
  | "Divine"
  | "Berserk"
  | "FinalForm";
```

```typescript
export interface Phase2Progression {
  style: BossPhaseStyle;
  progression: string[];
  energyBonus: number;
}
```

```typescript
export const Phase2Templates = {
  Awakening: {
    style: "Awakening",
    progression: [
      "Dm",
      "Bb",
      "F",
      "C",
      "Dm",
      "Bb",
      "Gm",
      "A7"
    ],
    energyBonus: 15
  },
  Despair: {
    style: "Despair",
    progression: [
      "Dm",
      "Eb",
      "Bb",
      "A",
      "Dm",
      "Bb",
      "Gm",
      "A7"
    ],
    energyBonus: 20
  }
} as const;
```

### Phase2で追加する楽器

Phase1:

```text
Strings
Horn
Percussion
```

Phase2:

```text
Strings
Horn
Choir
Brass
Timpani
Taiko
```

Energy:

```text
Phase1 = 80
Phase2 = 95
```

### K-Music-Graph向け完成例

```text
BossHP <= 50%
      ↓
PhaseTransition
      ↓
EnergyCurve: 80 → 95
      ↓
TempoCurve: 140 → 160
      ↓
Chord Progression:
  Dm Bb F C
  Dm Bb Gm A7
      ↓
Counter Melody追加
      ↓
Choir Layer追加
      ↓
Brass Layer追加
```

自然言語入力:

```text
氷竜が第二形態で覚醒するボス戦
```

理想生成結果:

```text
Phase2 Style = Awakening
Energy +15
Tempo +20
Progression:
  Dm Bb F C
  Dm Bb Gm A7
Choir ON
Brass ON
```

Phase2では、コード進行だけでなく、アレンジとエネルギー変化まで一体で生成する設計が重要です。

## この進行にメロディを付ける

Phase2用の進行

```text
Dm | Bb | F | C
Dm | Bb | Gm | A7
```

に対して、ボス覚醒後をイメージしたメロディ例です。  
キーは D Minor、4/4、150 BPM 前後を想定します。

### メインメロディ

#### 1周目

```text
Dm
A4  C5  D5  F5

Bb
F5  D5  C5  Bb4

F
A4  C5  F5  E5

C
G4  E5  D5  C5
```

#### 2周目

```text
Dm
D5  F5  A5  F5

Bb
Bb5 A5  F5  D5

Gm
G5  Bb5 D6  Bb5

A7
A5  G5  F5  E5
```

最後の `A5 G5 F5 E5` は、次の `Dm` への解決感を作ります。

### K-Music-Graph向けMotif化

まず4音だけを定義します。

```text
A4
C5
D5
F5
```

これを

```text
Motif
  ↓
Phrase
  ↓
Variation
```

で展開します。

#### Motif

```text
A C D F
```

#### Variation1（上昇）

```text
A C D F
C D F A
```

#### Variation2（反転）

```text
F D C A
```

#### Variation3（オクターブ追加）

```text
A C D F
A' C' D' F'
```

### Counter Melody

ストリングス用の対旋律は、主旋律の上昇に対して下降傾向で設計します。

```text
F5 E5 D5 C5
↓
D5 C5 Bb4 A4
↓
C5 Bb4 A4 G4
↓
G4 A4 B4 C5
```

### Ostinato

低弦向けの反復パターン例です。

```text
D A D F
D A D F

Bb F Bb D
Bb F Bb D
```

16分音符主体で構成します。

### Phase2らしい覚醒演出

Phase1で

```text
A C E G
```

だったモチーフを、Phase2で

```text
A C D F
```

へ変化させます。さらに、

```text
Strings
↓
Horn追加
↓
Choir追加
↓
Brass追加
```

の順にレイヤーを追加します。

### ノード構成例

```text
Boss Motif
    ↓
Phrase
    ↓
Variation(+Octave)
    ↓
Counter Melody
    ↓
Ostinato
    ↓
Strings / Horn / Choir / Brass
    ↓
Mixer
```

この構造にすると、AIは音符列そのものではなく

```text
Motif = A C D F
Style = Awakening
Energy = 95
```

を生成し、実際のメロディ展開はK-Music-GraphのCompositionノードに任せられます。再利用性の高い設計です。

## 主旋律を4小節単位で展開

先ほどのオリジナルのボス戦用モチーフ（A-C-D-F）を発展させる例です。  
Phase2用コード進行

```text
| Dm | Bb | F | C |
```

に対して、4小節を1フレーズとして展開します。

### Aフレーズ（1～4小節）

テーマ提示:

```text
Dm
A4  C5  D5  F5

Bb
F5  D5  C5  Bb4

F
A4  C5  F5  E5

C
G4  E5  D5  C5
```

特徴:

```text
モチーフ提示
音域狭め
覚えやすい
```

### A'フレーズ（5～8小節）

オクターブ拡張:

```text
Dm
A4  C5  D5  A5

Bb
F5  D5  Bb5 F5

Gm
Bb4 D5 G5 D6

A7
A5 G5 F5 E5
```

特徴:

```text
モチーフ維持
音域拡大
エネルギー上昇
```

### Bフレーズ（9～12小節）

対比セクション:

```text
Dm
F5 E5 D5 C5

Bb
D5 F5 Bb5 A5

F
C6 A5 G5 F5

C
G5 E5 D5 C5
```

特徴:

```text
下降主体
緊張感
一時的な解放
```

### Cフレーズ（13～16小節）

クライマックス接続:

```text
Dm
A5 C6 D6 F6

Bb
F6 D6 C6 Bb5

Gm
Bb5 D6 G6 Bb6

A7
G6 F6 E6 C#6
```

特徴:

```text
高音域
跳躍増加
覚醒感
```

### AABA構成

実際のボス曲では次の構成が定番です。

```text
A
A'
B
A''
```

16小節構造:

```text
1-4   A
5-8   A'
9-12  B
13-16 A''
```

A''例:

```text
Dm
A5 C6 D6 F6

Bb
F6 D6 C6 Bb5

Gm
Bb5 D6 G6 D7

A7
G6 F6 E6 A6
```

最後を `A` で終わらせると、`Dm` へ自然に戻れます。

### K-Music-Graphノード化

```text
Motif (A C D F)
      ↓
Phrase (A)
      ↓
Variation (Octave)
      ↓
Phrase (A')
      ↓
Contrast (Descending)
      ↓
Phrase (B)
      ↓
Climax (Wide Leap)
      ↓
Phrase (A'')
```

### Composition層の理想形

```text
BossMotif
      ↓
ThemePhrase
      ├─ Variation
      ├─ Contrast
      └─ Climax
      ↓
FullPhrase(16 Bars)
```

この構造なら、AIは「ボス覚醒」という意図を生成し、  
`Motif → A → A' → B → A''` の展開はK-Music-Graphが規則的に構築できます。  
特に **4小節単位 → 16小節フレーズ → 64小節セクション** の階層構造は、ノードグラフとの相性が高い設計です。

## 64小節に拡張

K-Music-Graphでは、64小節を **16小節 × 4ブロック** として扱うと管理しやすくなります。

```text
A = Theme
B = BuildUp
C = Climax
D = Phase2
```

```text
1-16   Theme
17-32  BuildUp
33-48  Climax
49-64  Phase2
```

### Block A（1-16）Theme

ボスのテーマ提示。

コード:

```text
| Dm | Bb | F  | C  |
| Dm | Bb | Gm | A7 |
| Dm | Bb | F  | C  |
| Dm | Bb | Gm | A7 |
```

モチーフ:

```text
A C D F
```

メロディ:

```text
A A' B A''
```

特徴:

```text
音域狭い
覚えやすい
敵テーマ提示
```

Energy:

```text
60
```

### Block B（17-32）BuildUp

コード:

```text
| Dm | Bb | F  | C  |
| Gm | Bb | F  | A7 |
| Dm | F  | Gm | Bb |
| A7 | A7 | A7 | A7 |
```

メロディ:

```text
A''' C D C'
```

例:

```text
D5 F5 A5 F5
F5 A5 D6 C6
G5 Bb5 D6 Bb5
A5 G5 F5 E5
```

特徴:

```text
跳躍増加
リズム密度増加
対旋律登場
```

Energy:

```text
80
```

### Block C（33-48）Climax

コード:

```text
| Dm | Eb | Bb | A  |
| Dm | Bb | Gm | A7 |
| Dm | Eb | Bb | A  |
| Dm | Bb | Gm | A7 |
```

`♭II` を導入してボス戦らしさを強化。

メロディ:

```text
C' E C'' E'
```

例:

```text
A5 C6 D6 F6
F6 Eb6 D6 Bb5
D6 F6 A6 G6
Bb6 A6 G6 E6
```

特徴:

```text
最大音域
細かいリズム
クワイア追加
```

Energy:

```text
100
```

### Block D（49-64）Phase2

HP50%以下を想定した覚醒演出。

コード:

```text
| Dm | Bb | F  | C  |
| Dm | Bb | Gm | A7 |
| Dm | Eb | Bb | A  |
| Dm | Bb | A7 | Dm |
```

メロディ（既存モチーフ統合）:

```text
F F' G Final
```

例:

```text
D6 F6 A6 F6
Bb6 F6 D6 Bb5
G6 Bb6 D7 Bb6
A6 G6 F6 D6
```

最後は `A7 → Dm` 解決を作り、ループ接続へ使います。

### ループポイント

64小節終端で終止感を避けるために、末尾を `A7` 系テンションで保持し、65小節頭の `Dm` へ自然接続します。

### EnergyCurve

```text
bar 0   : 60
bar 16  : 70
bar 32  : 85
bar 48  : 100
bar 64  : 90
```

```mermaid
graph LR
  A[0:60] --> B[16:70] --> C[32:85] --> D[48:100] --> E[64:90]
```

### TempoCurve

ボス戦テンポ:

```text
130 ↓ 140 ↓ 150 ↓ 160 ↓ 145
```

Catmull-Rom補間後イメージ:

```text
130 132 135 139 144 150 155 160 158 154 150 145
```

### K-Music-Graph ノード構造

```text
BossThemeMotif (A C D F)
      ↓
ThemePhrase
      ↓
BuildUpVariation
      ↓
ClimaxVariation
      ↓
Phase2Variation
      ├─ Main Melody
      ├─ Counter Melody
      ├─ Ostinato
      └─ Choir Line
              ↓
Strings / Brass / Choir / Timpani
              ↓
Mixer
```

さらに実装を安定化するには、固定64小節生成ではなく、次の階層型生成が有効です。

```text
4小節 (Motif)
  ↓
16小節 (Phrase)
  ↓
64小節 (Section)
  ↓
128小節 (BossSong)
```

この方式なら、AIは4音モチーフ生成に集中し、Phrase/Sectionノードが64小節へ規則展開できるため、自然言語からのボス曲生成品質を高めやすくなります。

## 各ブロックの旋律を詳しく説明

K-Music-Graphでは次の階層で展開すると再利用しやすくなります。

```text
4小節 = Motif Block
16小節 = Phrase Block
64小節 = Boss Section
```

以下は D Minor / 4/4 / 150 BPM のボス戦 Phase2 想定例です。

### Block A（1-16小節）Theme

コード:

```text
| Dm | Bb | F  | C  |
| Dm | Bb | Gm | A7 |
```

#### 1-4小節

```text
Dm
A4 C5 D5 F5

Bb
F5 D5 C5 Bb4

F
A4 C5 F5 E5

C
G4 E5 D5 C5
```

#### 5-8小節

```text
Dm
A4 C5 D5 A5

Bb
F5 D5 Bb5 F5

Gm
Bb4 D5 G5 D6

A7
A5 G5 F5 E5
```

#### 9-12小節

```text
Dm
F5 E5 D5 C5

Bb
D5 F5 Bb5 A5

F
C6 A5 G5 F5

C
G5 E5 D5 C5
```

#### 13-16小節

```text
Dm
A5 C6 D6 F6

Bb
F6 D6 C6 Bb5

Gm
Bb5 D6 G6 D7

A7
G6 F6 E6 A6
```

### Block B（17-32小節）BuildUp

音数を増やし、密度を上げます。

#### 17-20小節

```text
Dm
D5 F5 A5 F5 E5 D5

Bb
F5 Bb5 D6 Bb5 A5

F
C5 F5 A5 C6 A5

C
E5 G5 C6 G5 E5
```

#### 21-24小節

```text
Gm
G5 Bb5 D6 F6

Bb
F6 D6 Bb5 D6

F
A5 C6 F6 E6

A7
G6 F6 E6 C#6
```

#### 25-28小節

```text
Dm
A5 C6 D6 F6 A6

F
A6 G6 F6 E6 D6

Gm
G5 Bb5 D6 G6

Bb
D6 F6 Bb6 F6
```

#### 29-32小節

```text
A7
A5 C#6 E6 G6

A7
A6 G6 F6 E6

A7
E6 G6 C#7

A7
E7 C#7 A6
```

### Block C（33-48小節）Climax

最高エネルギー帯。  
コード:

```text
| Dm | Eb | Bb | A |
```

#### 33-36小節

```text
Dm
D6 F6 A6 D7

Eb
Eb6 G6 Bb6 Eb7

Bb
Bb6 D7 F7 D7

A
A6 C#7 E7 A7
```

#### 37-40小節

```text
Dm
A6 D7 F7 E7

Eb
Bb6 Eb7 G7 F7

Bb
D7 F7 Bb7 F7

A
C#7 E7 A7 E7
```

#### 41-44小節

```text
Dm
D7 F7 A7 F7

Eb
G7 F7 Eb7 D7

Bb
Bb6 D7 F7 Bb7

A
A6 E7 C#7 A6
```

#### 45-48小節

```text
Dm
A6 C7 D7 F7

Bb
Bb6 D7 F7 Bb7

Gm
D7 G7 Bb7 D8

A7
C#7 E7 G7 A7
```

### Block D（49-64小節）Phase2

覚醒後のテーマ再提示。

#### 49-52小節

```text
Dm
D6 F6 A6 F6

Bb
Bb6 F6 D6 Bb5

F
A5 C6 F6 A6

C
G5 E6 D6 C6
```

#### 53-56小節

```text
Dm
A5 D6 F6 A6

Bb
F6 Bb6 D7 Bb6

Gm
G6 Bb6 D7 G7

A7
A6 G6 F6 E6
```

#### 57-60小節

```text
Dm
D7 A6 F6 D6

Eb
Eb7 Bb6 G6 Eb6

Bb
F7 D7 Bb6 D7

A
E7 C#7 A6 E7
```

#### 61-64小節（ループ接続）

```text
Dm
D6 F6 A6 F6

Bb
Bb6 F6 D6 Bb5

A7
A5 C#6 E6 G6

A7
E6 C#6 A5 A5
```

最後を `A7` で止めることで、65小節目の `Dm` へ自然に戻せます。

### K-Music-Graph向け生成構成

64小節を直接生成するのではなく、次の生成鎖に分割します。

```text
Motif (A C D F)
      ↓
ThemeGenerator
      ↓
BuildUpGenerator
      ↓
ClimaxGenerator
      ↓
Phase2Generator
      ↓
64Bar Melody
```

この構成にすると、同じモチーフから複数のボス曲を自動生成しやすく、AI作曲との相性が高くなります。

## 伴奏パターンも追加

現在の `Motif → Melody` だけでは、ゲームBGMの厚みを作りきれません。  
実際は **主旋律より伴奏の比重が大きい** ため、Compositionに伴奏生成を追加します。

### Compositionへの追加

```text
Accompaniment Generator
```

### 型定義

```typescript
export type AccompanimentStyle =
  | "BlockChord"
  | "Arpeggio"
  | "Ostinato"
  | "PowerChord"
  | "PedalTone"
  | "BrokenChord"
  | "Syncopated"
  | "ChoirPad";
```

```typescript
export interface AccompanimentData {
  style: AccompanimentStyle;
  notes: NoteSequence;
}
```

### Block A（Theme）

伴奏はシンプルに保ちます。  
コード:

```text
Dm | Bb | F | C
```

Strings Pad:

```text
Dm: D3 A3 D4 F4
Bb: Bb2 F3 Bb3 D4
F:  F2 C3 F3 A3
C:  C3 G3 C4 E4
```

パターン:

```text
全音符保持
```

### Block B（BuildUp）

アルペジオを追加します。

```text
Dm: D3 A3 D4 F4
Bb: Bb2 F3 Bb3 D4
```

16分音符例:

```text
D A D F
D A D F
```

スタイル:

```text
Arpeggio
```

### Block C（Climax）

オスティナート中心へ移行します。

Dm:

```text
D3 A3 D4 A3
D A D A
D A D A
```

Bb:

```text
Bb F Bb F
```

F:

```text
F C F C
```

A7:

```text
A E G C#
```

スタイル:

```text
Ostinato
```

### Block D（Phase2）

複数伴奏レイヤーを重ねます。

Layer1（低弦）:

```text
D A D A
```

Layer2（ブラス）:

```text
Dm -> D F A
```

Layer3（クワイア）:

```text
A C# E G
```

Layer4（ティンパニ）:

```text
D D D D
```

### K-Music-Graphノード

```text
Chord Progression
        ↓
Accompaniment Generator
        ├─ Pad
        ├─ Arpeggio
        ├─ Ostinato
        └─ PowerChord
             ↓
Arrangement
```

### Energy連動

```text
Energy 20  -> Pad
Energy 50  -> Pad + Arpeggio
Energy 80  -> Pad + Arpeggio + Ostinato
Energy 100 -> Pad + Arpeggio + Ostinato + ChoirPad + PowerChord
```

### ボス戦向け伴奏テンプレート

```text
Theme   : Pad
BuildUp : Pad + Arpeggio
Climax  : Ostinato + PowerChord
Phase2  : Ostinato + ChoirPad + PowerChord
```

### K-Music-Graph向け最終構造

```text
Motif
  ↓
Phrase
  ↓
Variation
  ↓
Main Melody
  ↓
Accompaniment Generator
  ├─ Pad
  ├─ Arpeggio
  ├─ Ostinato
  └─ ChoirPad
  ↓
Arrangement
  ↓
Instrument
```

さらに発展させる場合、伴奏専用ノード `BossBackingPattern` を追加し、次を自動生成する構成が有効です。

```typescript
Theme = Pad
BuildUp = Arpeggio
Climax = Ostinato
Phase2 = Ostinato + ChoirPad
```

これにより、自然言語からのボス戦BGM生成で伴奏の一貫性と完成度を上げやすくなります。

## 伴奏のリズムと音価も指定

`AccompanimentStyle` だけでは、`Ostinato` が4分/8分/16分のどれか判別できません。  
K-Music-Graphでは、伴奏を **リズムイベント付きパターン** として型で持つ設計が有効です。

### 音価型

```typescript
export type NoteValue =
  | "1n"   // 全音符
  | "2n"   // 2分
  | "4n"   // 4分
  | "8n"   // 8分
  | "16n"  // 16分
  | "32n";
```

### リズムイベント

```typescript
export interface RhythmEvent {
  startBeat: number;
  noteValue: NoteValue;
  velocity: number;
  accent?: boolean;
}
```

### 伴奏パターン

```typescript
export interface AccompanimentPattern {
  style: AccompanimentStyle;
  rhythm: RhythmEvent[];
}
```

### Theme（Pad）

町や序盤ボス向けの保持型パターンです。  
Dm:

```text
| Dm |
D3-A3-D4-F4（全音符保持）
```

```typescript
{
  style: "Pad",
  rhythm: [
    {
      startBeat: 0,
      noteValue: "1n",
      velocity: 70
    }
  ]
}
```

### BuildUp（Arpeggio）

Dm:

```text
D3 A3 D4 F4
```

リズム:

```text
1&2&3&4&（8分）
```

```typescript
{
  style: "Arpeggio",
  rhythm: [
    { startBeat: 0.0, noteValue: "8n", velocity: 80 },
    { startBeat: 0.5, noteValue: "8n", velocity: 70 },
    { startBeat: 1.0, noteValue: "8n", velocity: 75 },
    { startBeat: 1.5, noteValue: "8n", velocity: 70 },
    { startBeat: 2.0, noteValue: "8n", velocity: 80 },
    { startBeat: 2.5, noteValue: "8n", velocity: 70 },
    { startBeat: 3.0, noteValue: "8n", velocity: 85 },
    { startBeat: 3.5, noteValue: "8n", velocity: 70 }
  ]
}
```

### Climax（Ostinato）

Dm:

```text
D A D A
D A D A
```

16分主体:

```typescript
{
  style: "Ostinato",
  rhythm: [
    { startBeat: 0.00, noteValue: "16n", velocity: 95 },
    { startBeat: 0.25, noteValue: "16n", velocity: 80 },
    { startBeat: 0.50, noteValue: "16n", velocity: 90 },
    { startBeat: 0.75, noteValue: "16n", velocity: 80 }
  ]
}
```

### ChoirPad

Dm:

```text
D-F-A
```

リズム:

```text
2分 + 2分
```

```typescript
{
  style: "ChoirPad",
  rhythm: [
    { startBeat: 0, noteValue: "2n", velocity: 90 },
    { startBeat: 2, noteValue: "2n", velocity: 95 }
  ]
}
```

### PowerChord（ボス戦向け）

```text
D + A
♩ ♩ ♩ ♩
```

```typescript
{
  style: "PowerChord",
  rhythm: [
    { startBeat: 0, noteValue: "4n", velocity: 120, accent: true },
    { startBeat: 1, noteValue: "4n", velocity: 95 },
    { startBeat: 2, noteValue: "4n", velocity: 110 },
    { startBeat: 3, noteValue: "4n", velocity: 95 }
  ]
}
```

### Phase2向け推奨伴奏

Layer1（Low Strings）:

```text
Style: Ostinato
音価: 16分
```

Layer2（Brass）:

```text
Style: PowerChord
音価: 4分
```

Layer3（Choir）:

```text
Style: ChoirPad
音価: 2分
```

Layer4（Timpani）:

```text
Style: Hit
1小節頭
```

### K-Music-Graphの最終型

```typescript
export interface AccompanimentPattern {
  style: AccompanimentStyle;
  subdivision:
    | "Quarter"
    | "Eighth"
    | "Sixteenth";
  rhythm: RhythmEvent[];
  accentPattern: number[];
  swing?: number;
}
```

ボス戦の典型例:

```text
Theme   : Pad(全音符)
BuildUp : Arpeggio(8分)
Climax  : Ostinato(16分)
Phase2  : Ostinato(16分) + PowerChord(4分) + ChoirPad(2分)
```

これにより `EnergyCurve` と連動した伴奏自動生成が可能になります。

```text
Energy 30  -> Pad
Energy 60  -> Arpeggio
Energy 80  -> Ostinato
Energy 100 -> Ostinato + ChoirPad + PowerChord
```

## ベースラインとドラムも追加

Composition層を強化するには、既存の

```text
Main Melody
Counter Melody
Accompaniment
```

に加えて、次を独立ノード化する構成が有効です。

```text
Bass Line
Drum Pattern
```

### Composition層完成版

```text
Chord Progression
      │
      ├─ Main Melody
      ├─ Counter Melody
      ├─ Accompaniment
      ├─ Bass Generator
      └─ Drum Generator
```

### Bass Generator

型定義:

```typescript
export type BassStyle =
  | "Root"
  | "Octave"
  | "Walking"
  | "Pedal"
  | "Ostinato"
  | "Cinematic";
```

```typescript
export interface BassPattern {
  style: BassStyle;
  notes: NoteSequence;
  rhythm: RhythmEvent[];
}
```

#### Theme用ベース

```text
Dm -> D2
Bb -> Bb1
F  -> F1
C  -> C2
```

リズム:

```text
♩ ♩ ♩ ♩（4分音符）
```

例:

```text
Root Bass: D2 D2 D2 D2
```

#### BuildUp用

オクターブ型:

```text
D2 D3 D2 D3
```

リズム:

```text
8分
```

スタイル:

```text
Octave
```

#### Climax用

オスティナート型:

```text
Dm: D2 A2 D3 A2
Bb: Bb1 F2 Bb2 F2
F:  F1 C2 F2 C2
A7: A1 E2 G2 C#3
```

リズム:

```text
16分主体
```

スタイル:

```text
Ostinato
```

#### Phase2用

シネマティック型:

```text
D1 A1 D2 F2
```

リズム:

```text
付点8分 + 16分
```

強弱を大きく付けます。

### Drum Generator

型定義:

```typescript
export type DrumStyle =
  | "Rock"
  | "Orchestral"
  | "Hybrid"
  | "Epic"
  | "Taiko";
```

```typescript
export interface DrumPattern {
  kick: RhythmEvent[];
  snare: RhythmEvent[];
  hihat: RhythmEvent[];
  cymbal: RhythmEvent[];
}
```

#### Theme

シンプルパターン:

```text
Kick:  1, 3
Snare: 2, 4
HiHat: 8分
```

表記:

```text
K - S - K - S
```

#### BuildUp

```text
Kick:  1,2&,3,4&
Snare: 2,4
HiHat: 16分
```

#### Climax

オーケストラ型:

```text
Kick:    1,1&,2,2&,3,3&,4,4&
Snare:   2,4
Crash:   各小節頭
Timpani: D D D D
```

#### Phase2

Epic Drum:

```text
Kick:   16分
Taiko:  ドンドドンドン
Crash:  毎小節
Ride:   8分
```

### Energy連動

```text
Energy 30  -> Bass: Root      / Drum: Rock
Energy 60  -> Bass: Octave    / Drum: Hybrid
Energy 80  -> Bass: Ostinato  / Drum: Orchestral
Energy 100 -> Bass: Cinematic / Drum: Epic
```

### Phase2ボス戦完成形

```text
Main Melody
      ↓
Counter Melody
Chord
      ↓
Accompaniment
      ↓
Bass Pattern
      ↓
Drum Pattern
        ↓
Strings / Brass / Choir / Bass / Timpani / Taiko
        ↓
Mixer
```

各レイヤーの役割:

```text
Main Melody    -> ボスのテーマ
Counter Melody -> 緊張感
Accompaniment  -> 和声
Bass           -> 重量感
Drums          -> 推進力
```

K-Music-Graphでは最終的に、次の4系統生成が拡張性の高い構成です。

```text
Motif
  ↓
Melody

Chord
  ↓
Accompaniment

Chord
  ↓
Bass

Energy
  ↓
Drums
```

これにより、自然言語から得た「ボス戦」「覚醒」「絶望感」などの意図を、独立した音楽パターンへ分解して生成しやすくなります。

## ベースとドラムの全小節を展開

64小節を1小節ずつ固定記述するより、K-Music-Graphでは **4小節パターン × 16ブロック** として管理する方が再利用しやすくなります。

### ベースライン

キー:

```text
D Minor
```

コード:

```text
Dm | Bb | F | C
Dm | Bb | Gm | A7
```

### Block A（1-16小節）

#### 1-4小節

```text
Bar01 Dm: D2(4分) D2(4分) A2(4分) D3(4分)
Bar02 Bb: Bb1 Bb1 F2 Bb2
Bar03 F : F1 F1 C2 F2
Bar04 C : C2 C2 G2 C3
```

#### 5-8小節（オクターブ追加）

```text
Bar05 Dm: D2 D3 D2 A2
Bar06 Bb: Bb1 Bb2 Bb1 F2
Bar07 Gm: G1 G2 Bb2 D3
Bar08 A7: A1 E2 G2 C#3
```

#### 9-12小節（動き追加）

```text
Bar09 Dm: D2 A2 D3 F3
Bar10 Bb: Bb1 F2 Bb2 D3
Bar11 F : F1 C2 F2 A2
Bar12 C : C2 G2 C3 E3
```

#### 13-16小節（BuildUp準備）

```text
Bar13 Dm: D2 A2 D3 A2
Bar14 Bb: Bb1 F2 Bb2 F2
Bar15 Gm: G1 D2 G2 D3
Bar16 A7: A1 E2 G2 A2
```

### Block B（17-32小節）

16分オスティナート開始。

#### 17-20小節

```text
Bar17 Dm: D2 A2 D3 A2 ×4
Bar18 Bb: Bb1 F2 Bb2 F2 ×4
Bar19 F : F1 C2 F2 C2 ×4
Bar20 C : C2 G2 C3 G2 ×4
```

#### 21-24小節

```text
Bar21 Gm: G1 D2 G2 D2 ×4
Bar22 Bb: Bb1 F2 Bb2 F2 ×4
Bar23 F : F1 C2 F2 A2 ×4
Bar24 A7: A1 E2 G2 C#3 ×4
```

#### 25-32小節

```text
Bar25-32:
Root - Fifth - Root - Upper を16分で反復
```

### Block C（33-48小節）

クライマックス。低音域を拡大します。

```text
Bar33 Dm: D1 A1 D2 F2
Bar34 Eb: Eb1 Bb1 Eb2 G2
Bar35 Bb: Bb1 F2 Bb2 D3
Bar36 A : A1 E2 A2 C#3
```

```text
Bar37-40:
同型反復
```

```text
Bar41-44:
D1 A1 D2 A2
Eb1 Bb1 Eb2 Bb2
Bb1 F2 Bb2 F2
A1 E2 A2 E2
```

```text
Bar45-48:
16分連続、音域上昇
```

### Block D（49-64小節）

Phase2（シネマティック）。

#### 49-52小節

```text
Bar49 Dm: D1 A1 D2 F2
Bar50 Bb: Bb1 F2 Bb2 D3
Bar51 F : F1 C2 F2 A2
Bar52 C : C2 G2 C3 E3
```

#### 53-56小節

```text
Bar53 Dm: D1 D2 A2 D3
Bar54 Bb: Bb1 Bb2 F2 Bb2
Bar55 Gm: G1 D2 G2 D3
Bar56 A7: A1 E2 G2 C#3
```

#### 57-60小節（上昇）

```text
Bar57 Dm: D1 A1 D2 A2
Bar58 Eb: Eb1 Bb1 Eb2 Bb2
Bar59 Bb: Bb1 F2 Bb2 F3
Bar60 A : A1 E2 A2 C#3
```

#### 61-64小節（ループ接続）

```text
Bar61 Dm: D2 A2 D3 F3
Bar62 Bb: Bb1 F2 Bb2 D3
Bar63 A7: A1 E2 G2 C#3
Bar64 A7: A1 A2 E2 A2
```

### ドラム

#### Theme（1-16）

```text
Kick: 1,3
Snare: 2,4
HiHat: 8分

K H S H K H S H
```

全16小節共通。

#### BuildUp（17-32）

```text
Kick: 1,2&,3,4&
Snare: 2,4
HiHat: 16分
```

例（Bar17）:

```text
Kick:  X--- --X- X--- --X-
Snare: ---- X--- ---- X---
HH:    XXXXXXXXXXXXXXXX
```

このパターンを16小節継続。

#### Climax（33-48）

Epic Drum:

```text
Kick: 8分連打
Snare: 2,4
Crash: 各小節頭
Timpani: 1拍目
```

例:

```text
Crash: X
Kick:  X-X-X-X-
Snare: ----X--- ----X---
Ride:  XXXXXXXX
```

16小節継続。

#### Phase2（49-64）

最大エネルギー帯:

```text
Kick: 16分主体
Taiko: 1拍目, 3拍目
Snare: 2拍目, 4拍目
Crash: 各小節頭
```

例:

```text
Crash: X
Kick:  XXXXXXXXXXXXXXXX
Taiko: X-------X-------
Snare: ----X-------X---
```

### K-Music-Graphノード化

```text
Bass Generator
  Style:
  Theme   = Root
  BuildUp = Octave
  Climax  = Ostinato
  Phase2  = Cinematic

Drum Generator
  Theme   = Rock
  BuildUp = Hybrid
  Climax  = Epic
  Phase2  = Epic + Taiko
```

この方式なら、AIは「ボス覚醒戦」という意図だけを出力し、主旋律・対旋律・伴奏・ベース・ドラムの5レイヤーを64小節全体へ自動展開しやすくなります。

## 各楽器の音域と音色も指定

K-Music-Graphでは、ArrangementDataとInstrument Profileに落とし込むことで、ボス戦Phase2の生成品質を安定化できます。  
音符列だけでなく、**音域 / 音色 / 帯域担当** を明示して生成する設計が有効です。

### Main Melody（Strings Lead）

役割:

```text
ボスのテーマ
```

音域:

```text
A4 ～ D7
```

推奨:

```text
D5 ～ A6
```

音色:

```text
Aggressive Strings
Attack 20ms
Vibrato Medium
Brightness 80
Expression 90
```

周波数帯:

```text
500Hz ～ 4kHz
```

Phase2では `D6～D7` を拡張し、クライマックスで最高 `D7` を想定します。

### Counter Melody（French Horn）

役割:

```text
英雄感のある対旋律
```

音域:

```text
F3 ～ C5
```

推奨:

```text
A3 ～ G4
```

音色:

```text
Warm Horn
Attack 50ms
Brightness 50
```

### Harmony（Strings Pad）

役割:

```text
和声空間
```

音域:

```text
D3 ～ D5
```

構成:

```text
Violin II
Viola
Cello
```

音色:

```text
Legato Strings
Attack 200ms
Release 500ms
```

### Choir（Mixed Choir）

役割:

```text
Phase2の覚醒感
```

音域:

```text
G3 ～ G5
```

声部:

```text
Soprano: C4～G5
Alto:    G3～D5
Tenor:   C3～G4
Bass:    E2～C4
```

音色:

```text
Epic Choir
Attack 300ms
Hall Reverb
```

### Ostinato（Low Strings）

役割:

```text
推進力
```

音域:

```text
D2 ～ D4
```

パート:

```text
Cello: D2～G3
Bass:  D1～D2
```

音色:

```text
Spiccato
Attack 5ms
Release 30ms
```

### Bass（Cinematic Bass）

役割:

```text
重量感
```

音域:

```text
D1 ～ D3
```

推奨:

```text
D1 A1 D2
```

Phase2では `D1 Bb1 G1 A1` を主体にします。

音色:

```text
Hybrid Bass
Low Boost
Sub Layer
```

帯域:

```text
30Hz ～ 200Hz
```

### Brass

音域:

```text
French Horn: A3～C5
Trombone:    E2～Bb4
Trumpet:     C4～D6
```

Phase2構成:

```text
Horn
Trombone
Trumpet
```

音色:

```text
Epic Brass
Attack 10ms
Brightness 90
```

### Timpani

役割:

```text
重心
```

音域:

```text
D2 A2 Bb1
```

音色:

```text
Large Concert
```

### Taiko

役割:

```text
Phase2覚醒
```

音域:

```text
Fixed Percussion
```

帯域:

```text
60Hz ～ 400Hz
```

### Cymbal

役割:

```text
区切り
```

運用:

```text
Crash: Section頭
Ride:  Climax中
```

帯域:

```text
5kHz ～ 15kHz
```

### Arrangement Layer 型

```typescript
export interface InstrumentProfile {
  instrument: string;
  minNote: string;
  maxNote: string;
  preferredMin: string;
  preferredMax: string;
  role:
    | "Melody"
    | "Counter"
    | "Harmony"
    | "Bass"
    | "Percussion";
  attack: number;
  release: number;
  brightness: number;
}
```

### K-Music-Graph向けLayer構成

```text
Main Melody   : Strings Lead   (D5-A6)
Counter Melody: French Horn    (A3-G4)
Harmony       : Strings Pad    (D3-D5)
Choir         : Mixed Choir    (G3-G5)
Ostinato      : Cello          (D2-D4)
Bass          : Cinematic Bass (D1-D3)
Brass         : Horn/Trombone/Trumpet (A3-D6)
Timpani       : D2-A2
Taiko         : 60Hz-400Hz
Cymbal        : 5kHz-15kHz
```

このプロファイルを持つことで、「絶望感のあるラスボス第二形態」のような自然言語入力に対しても、

```text
EnergyCurve
  ↓
Arrangement
  ↓
InstrumentProfile
  ↓
自動オーケストレーション
```

まで一貫して生成しやすくなります。

## 各楽器のMIDI音域に変換

K-Music-Graphでは、各楽器に対して次を持たせる設計が有効です。

```typescript
minMidi
maxMidi
preferredMinMidi
preferredMaxMidi
```

### MIDIノート番号の基準

```text
C1 = 24
C2 = 36
C3 = 48
C4 = 60
C5 = 72
C6 = 84
C7 = 96
```

### Main Melody

Strings Lead:

```typescript
{
  instrument: "StringsLead",
  minMidi: 69,  // A4
  maxMidi: 98,  // D7
  preferredMinMidi: 74, // D5
  preferredMaxMidi: 93  // A6
}
```

```text
A4 = 69
D5 = 74
A6 = 93
D7 = 98
```

### Counter Melody

French Horn:

```typescript
{
  instrument: "FrenchHorn",
  minMidi: 53, // F3
  maxMidi: 72, // C5
  preferredMinMidi: 57, // A3
  preferredMaxMidi: 67  // G4
}
```

### Harmony

Strings Pad:

```typescript
{
  instrument: "StringsPad",
  minMidi: 50, // D3
  maxMidi: 74, // D5
  preferredMinMidi: 50,
  preferredMaxMidi: 69
}
```

### Choir（Mixed Choir）

```typescript
{
  instrument: "Choir",
  minMidi: 55, // G3
  maxMidi: 79, // G5
  preferredMinMidi: 60, // C4
  preferredMaxMidi: 76  // E5
}
```

Soprano:

```typescript
{
  minMidi: 60, // C4
  maxMidi: 79  // G5
}
```

Alto:

```typescript
{
  minMidi: 55, // G3
  maxMidi: 74  // D5
}
```

Tenor:

```typescript
{
  minMidi: 48, // C3
  maxMidi: 67  // G4
}
```

Bass Choir:

```typescript
{
  minMidi: 40, // E2
  maxMidi: 60  // C4
}
```

### Ostinato

Cello:

```typescript
{
  instrument: "Cello",
  minMidi: 38, // D2
  maxMidi: 62, // D4
  preferredMinMidi: 38,
  preferredMaxMidi: 55
}
```

### Bass

Cinematic Bass:

```typescript
{
  instrument: "CinematicBass",
  minMidi: 26, // D1
  maxMidi: 50, // D3
  preferredMinMidi: 26,
  preferredMaxMidi: 38
}
```

利用例:

```text
D1 = 26
A1 = 33
Bb1 = 34
G1 = 31
```

### Brass

Trumpet:

```typescript
{
  instrument: "Trumpet",
  minMidi: 60, // C4
  maxMidi: 98, // D7
  preferredMinMidi: 65,
  preferredMaxMidi: 89
}
```

Trombone:

```typescript
{
  instrument: "Trombone",
  minMidi: 40, // E2
  maxMidi: 70, // Bb4
  preferredMinMidi: 45,
  preferredMaxMidi: 62
}
```

French Horn:

```typescript
{
  instrument: "Horn",
  minMidi: 53, // F3
  maxMidi: 72, // C5
  preferredMinMidi: 57,
  preferredMaxMidi: 67
}
```

### Timpani

```typescript
{
  instrument: "Timpani",
  minMidi: 38, // D2
  maxMidi: 45, // A2
  preferredMinMidi: 38,
  preferredMaxMidi: 45
}
```

利用:

```text
D2 = 38
E2 = 40
F2 = 41
G2 = 43
A2 = 45
```

### Taiko

```typescript
{
  instrument: "Taiko",
  minMidi: 36,
  maxMidi: 43,
  preferredMinMidi: 36,
  preferredMaxMidi: 40
}
```

### Cymbal（GM）

```typescript
{
  instrument: "Crash",
  midiNote: 49
}
```

```typescript
{
  instrument: "Ride",
  midiNote: 51
}
```

### K-Music-Graph共通型

```typescript
export interface InstrumentRange {
  instrument: string;
  minMidi: number;
  maxMidi: number;
  preferredMinMidi: number;
  preferredMaxMidi: number;
}
```

### ボス戦Phase2完成構成

```text
Strings Lead   : 74 - 93
Horn           : 57 - 67
Strings Pad    : 50 - 69
Choir          : 60 - 76
Cello Ostinato : 38 - 55
Cinematic Bass : 26 - 38
Trumpet        : 65 - 89
Trombone       : 45 - 62
Timpani        : 38 - 45
Taiko          : 36 - 40
```

このMIDI音域情報を使って、次の流れで自動補正を行います。

```text
Motif
  ↓
Phrase
  ↓
InstrumentRange
  ↓
Auto Orchestration
```

これにより、AIが高すぎる/低すぎる音域を出力した場合でも、自然なオーケストレーションへ補正しやすくなります。

## GMドラム音色も追加

GM（General MIDI Level 1）対応を考える場合、ドラムは **MIDI Channel 10 固定** として扱い、K-Music-Graphに専用型を持たせる構成が有効です。

### GM Drum Note 定義

```typescript
export enum GMDrumNote {
  AcousticBassDrum = 35,
  BassDrum1 = 36,
  SideStick = 37,
  AcousticSnare = 38,
  HandClap = 39,
  ElectricSnare = 40,
  LowFloorTom = 41,
  ClosedHiHat = 42,
  HighFloorTom = 43,
  PedalHiHat = 44,
  LowTom = 45,
  OpenHiHat = 46,
  LowMidTom = 47,
  HiMidTom = 48,
  CrashCymbal1 = 49,
  HighTom = 50,
  RideCymbal1 = 51,
  ChineseCymbal = 52,
  RideBell = 53,
  Tambourine = 54,
  SplashCymbal = 55,
  Cowbell = 56,
  CrashCymbal2 = 57,
  Vibraslap = 58,
  RideCymbal2 = 59
}
```

### K-Music-Graph用ドラム型

```typescript
export interface DrumHit {
  note: GMDrumNote;
  velocity: number;
  startBeat: number;
  duration: number;
}
```

```typescript
export interface DrumPattern {
  hits: DrumHit[];
}
```

### Themeパターン（Rock Battle）

```text
1拍目 Kick
2拍目 Snare
3拍目 Kick
4拍目 Snare
```

対応GM:

```typescript
BassDrum1 = 36
AcousticSnare = 38
ClosedHiHat = 42
```

1小節例:

```typescript
[
  { note: 36, startBeat: 0.0, velocity: 110, duration: 0.25 },
  { note: 42, startBeat: 0.5, velocity: 80, duration: 0.25 },
  { note: 38, startBeat: 1.0, velocity: 100, duration: 0.25 },
  { note: 42, startBeat: 1.5, velocity: 80, duration: 0.25 },
  { note: 36, startBeat: 2.0, velocity: 110, duration: 0.25 },
  { note: 42, startBeat: 2.5, velocity: 80, duration: 0.25 },
  { note: 38, startBeat: 3.0, velocity: 100, duration: 0.25 },
  { note: 42, startBeat: 3.5, velocity: 80, duration: 0.25 }
]
```

### BuildUp

```text
Kick: 1, 2&, 3, 4&
Snare: 2, 4
HiHat: 16分
```

GM:

```typescript
Kick = 36
Snare = 38
HiHat = 42
OpenHiHat = 46
```

小節終端（4&）に OpenHiHat を追加します。

### Climax

シンフォニック構成:

```typescript
Kick = 36
Snare = 38
Crash = 49
Ride = 51
```

```text
Crash + Kick + HiHat(16) + Snare
```

### Phase2

GM標準にTaikoがないため、Tomで代替します。

```text
LowFloorTom
HighFloorTom
```

対応:

```typescript
LowFloorTom = 41
HighFloorTom = 50
```

利用例:

```text
41 41 50 41
```

### Epic Drum Layer

```typescript
export interface EpicDrumKit {
  kick: GMDrumNote.BassDrum1;
  snare: GMDrumNote.AcousticSnare;
  crash: GMDrumNote.CrashCymbal1;
  ride: GMDrumNote.RideCymbal1;
  taikoLow: GMDrumNote.LowFloorTom;
  taikoHigh: GMDrumNote.HighTom;
}
```

### K-Music-Graph向け拡張

```typescript
export type DrumKitType =
  | "Rock"
  | "Orchestral"
  | "Epic"
  | "Hybrid";
```

```typescript
export interface DrumKitProfile {
  kit: DrumKitType;
  kick: number;
  snare: number;
  hihat: number;
  crash: number;
  ride: number;
}
```

### Boss Battle推奨マッピング

Theme:

```text
Kick 36
Snare 38
HiHat 42
```

BuildUp:

```text
Kick 36
Snare 38
OpenHat 46
```

Climax:

```text
Kick 36
Snare 38
Crash 49
Ride 51
```

Phase2:

```text
Kick 36
Snare 38
Crash 49
Ride 51
FloorTom 41
HighTom 50
```

最終的にはK-Music-Graphに次を追加し、

```text
GMDrumNote
DrumPattern
DrumKitProfile
EpicDrumKit
```

次の生成経路を標準化します。

```text
EnergyCurve
  ↓
Drum Generator
  ↓
GM Drum Mapping
  ↓
MIDI Export
```

これにより、GM対応音源で再生可能なボス戦BGMを安定して生成しやすくなります。

## ベロシティの強弱も自動生成

K-Music-Graphでは、Humanizerの前段に **Velocity Generator** を置く設計が有効です。  
実運用の順序は次のとおりです。

```text
音符生成
  ↓
Velocity生成
  ↓
Humanize
  ↓
MIDI
```

### VelocityProfile型

```typescript
export interface VelocityProfile {
  min: number;
  max: number;
  accent: number;
  randomness: number;
}
```

### 楽器別プリセット

Strings Lead:

```typescript
{
  min: 85,
  max: 120,
  accent: 12,
  randomness: 4
}
```

Strings Pad:

```typescript
{
  min: 65,
  max: 90,
  accent: 4,
  randomness: 2
}
```

Choir:

```typescript
{
  min: 80,
  max: 110,
  accent: 6,
  randomness: 3
}
```

Bass:

```typescript
{
  min: 90,
  max: 120,
  accent: 10,
  randomness: 4
}
```

Drums:

```typescript
{
  min: 70,
  max: 127,
  accent: 20,
  randomness: 8
}
```

### 拍位置による強弱

4/4の基本:

```text
1拍目: 強
2拍目: 弱
3拍目: 中
4拍目: 弱
```

係数:

```typescript
const BeatAccent = {
  0: 1.00,
  1: 0.80,
  2: 0.90,
  3: 0.80
} as const;
```

基準100の場合:

```text
100
80
90
80
```

8分音符係数例:

```typescript
[1.00, 0.75, 0.85, 0.75, 0.95, 0.75, 0.85, 0.75]
```

16分オスティナート（ベース）例:

```text
D A D A
Velocity: 110 80 95 75
```

これを反復するだけでも機械感を減らせます。

### GMドラムの自動強弱

Kick:

```text
1拍目 120
3拍目 105
```

Snare:

```text
2拍目 115
4拍目 110
```

HiHat:

```text
85 75 80 70
```

Crash:

```text
127（固定）
```

Ride:

```text
90 85 88 84
```

### Energy連動

```text
Energy 20  -> Velocity倍率 0.8
Energy 50  -> 1.0
Energy 100 -> 1.2
```

```typescript
function applyEnergyToVelocity(
  baseVelocity: number,
  energy: number
) {
  return Math.round(baseVelocity * (0.8 + energy / 250));
}
```

例:

```text
Base 100
Energy 20  -> 88
Energy 80  -> 112
Energy 100 -> 120
```

### Phase別レンジ

```text
Theme   : 60-95
BuildUp : 80-110
Climax  : 100-127
Phase2  : 110-127
```

### VelocityCurve

EnergyCurveと同様に時間軸で管理します。

```typescript
export interface VelocityPoint {
  bar: number;
  multiplier: number;
}

export interface VelocityCurve {
  points: VelocityPoint[];
}
```

ボス戦例:

```text
1-16   0.9
17-32  1.0
33-48  1.15
49-64  1.25
```

### K-Music-Graph完成形

```text
EnergyCurve
      ↓
VelocityCurve
      ↓
Main Melody
      ↓
Velocity Generator
      ↓
Humanize
      ↓
MIDI
```

さらに自然にする場合は、楽器別アクセントパターンを適用します。

```typescript
StringsLead: [100, 85, 95, 85]
Bass: [110, 80, 95, 75]
Kick: [120, 90, 105, 90]
Snare: [115, 100]
HiHat: [85, 75, 80, 70]
```

`EnergyCurve → VelocityCurve → Humanize` の3段階を持つことで、ベタ打ちではない抑揚あるゲーム音楽MIDIを生成しやすくなります。

## Humanize処理も追加

HumanizeはK-Music-Graphの最終品質を決める重要処理です。  
推奨順序:

```text
Composition
  ↓
Velocity Generator
  ↓
Humanize
  ↓
MIDI Export
```

Humanizeは単純なランダムではなく、次の6要素へ分解して扱います。

```text
Timing
Velocity
Duration
Articulation
Swing
Phrase
```

### 型定義

```typescript
export interface HumanizeSettings {
  timingMs: number;
  velocityRange: number;
  durationPercent: number;
  pitchCent: number;
  swing: number;
  phraseStrength: number;
}
```

### Timing Humanize

ベタ打ち:

```text
0.000
1.000
2.000
3.000
```

Humanize後:

```text
0.007
0.993
2.014
2.991
```

設定例:

```typescript
{
  timingMs: 12
}
```

```typescript
function randomTiming(
  beat: number,
  maxOffsetMs: number,
  bpm: number
): number {
  const msPerBeat = 60000 / bpm;
  const offsetBeat =
    ((Math.random() * 2 - 1) * maxOffsetMs) / msPerBeat;
  return beat + offsetBeat;
}
```

### Velocity Humanize

生成前:

```text
100
100
100
100
```

生成後:

```text
103
96
101
98
```

設定例:

```typescript
{
  velocityRange: 6
}
```

### Duration Humanize

生成前:

```text
1.000 beat
1.000 beat
1.000 beat
1.000 beat
```

生成後:

```text
0.97
1.02
0.99
1.01
```

設定例:

```typescript
{
  durationPercent: 5
}
```

### Phrase Dynamics

最重要要素です。  
機械的:

```text
100
100
100
100
```

人間的:

```text
90
100
110
120
```

フレーズ形状:

```typescript
export type PhraseShape =
  | "Crescendo"
  | "Diminuendo"
  | "Arch"
  | "Wave";
```

Arch例:

```text
90
100
110
100
```

### Swing

8分均等（50%）:

```text
長さが均等
```

Swing 60%:

```text
長 / 短 / 長 / 短
```

設定例:

```typescript
{
  swing: 0.6
}
```

### Articulation

弦楽器などで重要です。

```text
Legato
Staccato
Marcato
Accent
```

```typescript
export type Articulation =
  | "Legato"
  | "Staccato"
  | "Marcato"
  | "Accent";
```

```typescript
function applyArticulation(
  note: NoteData,
  art: Articulation
) {
  switch (art) {
    case "Legato":
      note.duration *= 1.05;
      break;
    case "Staccato":
      note.duration *= 0.6;
      break;
    case "Marcato":
      note.velocity += 15;
      break;
    case "Accent":
      note.velocity += 10;
      note.duration *= 0.95;
      break;
  }
  return note;
}
```

### 楽器別プリセット

Strings Lead:

```typescript
{
  timingMs: 8,
  velocityRange: 4,
  durationPercent: 3,
  swing: 0,
  phraseStrength: 40
}
```

Choir:

```typescript
{
  timingMs: 20,
  velocityRange: 3,
  durationPercent: 2,
  swing: 0,
  phraseStrength: 60
}
```

Bass:

```typescript
{
  timingMs: 10,
  velocityRange: 5,
  durationPercent: 4,
  swing: 0,
  phraseStrength: 30
}
```

Drums:

```typescript
{
  timingMs: 15,
  velocityRange: 10,
  durationPercent: 0,
  swing: 0.5,
  phraseStrength: 20
}
```

### Energy連動

Energy 30:

```text
Humanize強め（余裕ある演奏）
```

Energy 100:

```text
Variation抑制（タイト演奏）
```

```typescript
function humanizeAmount(
  energy: number
) {
  return Math.max(0.25, 1 - energy / 150);
}
```

### K-Music-Graph専用ノード

```text
Velocity Curve
       ↓
Phrase Dynamics
       ↓
Humanize Timing
       ↓
Humanize Velocity
       ↓
Humanize Duration
       ↓
Articulation
       ↓
MIDI Export
```

### 最終形

```text
EnergyCurve
      ↓
VelocityCurve
      ↓
PhraseDynamics
      ↓
Main Melody / Counter Melody / Bass / Drums
      ↓
Humanize
  ├─ Timing
  ├─ Velocity
  ├─ Duration
  ├─ Swing
  └─ Articulation
      ↓
MIDI
```

この構成により、ベタ打ちではない人間らしい演奏表現を自動生成しやすくなります。  
特に **Phrase Dynamics ノード** は、K-Music-Graphの独自性として有効です。

## プリセットを実装

K-Music-Graphでは、Humanizeを毎回手動調整するより **プリセット化** する方が運用しやすくなります。

### HumanizePreset

```typescript
export type HumanizePreset =
  | "Quantized"
  | "Natural"
  | "Live"
  | "Orchestra"
  | "Epic"
  | "BossBattle"
  | "FinalBoss"
  | "Jazz"
  | "LoFi";
```

### 型定義

```typescript
export interface HumanizeSettings {
  timingMs: number;
  velocityRange: number;
  durationPercent: number;
  swing: number;
  phraseStrength: number;
  articulationBias:
    | "Legato"
    | "Staccato"
    | "Marcato"
    | "Mixed";
}
```

### プリセット定義

```typescript
export const HumanizePresets:
Record<HumanizePreset, HumanizeSettings> = {
  Quantized: {
    timingMs: 0,
    velocityRange: 0,
    durationPercent: 0,
    swing: 0.5,
    phraseStrength: 0,
    articulationBias: "Mixed"
  },
  Natural: {
    timingMs: 8,
    velocityRange: 4,
    durationPercent: 3,
    swing: 0.5,
    phraseStrength: 20,
    articulationBias: "Mixed"
  },
  Live: {
    timingMs: 15,
    velocityRange: 8,
    durationPercent: 5,
    swing: 0.52,
    phraseStrength: 40,
    articulationBias: "Mixed"
  },
  Orchestra: {
    timingMs: 10,
    velocityRange: 5,
    durationPercent: 4,
    swing: 0.5,
    phraseStrength: 50,
    articulationBias: "Legato"
  },
  Epic: {
    timingMs: 6,
    velocityRange: 6,
    durationPercent: 3,
    swing: 0.5,
    phraseStrength: 60,
    articulationBias: "Marcato"
  },
  BossBattle: {
    timingMs: 5,
    velocityRange: 8,
    durationPercent: 2,
    swing: 0.5,
    phraseStrength: 70,
    articulationBias: "Marcato"
  },
  FinalBoss: {
    timingMs: 3,
    velocityRange: 10,
    durationPercent: 2,
    swing: 0.5,
    phraseStrength: 90,
    articulationBias: "Marcato"
  },
  Jazz: {
    timingMs: 18,
    velocityRange: 12,
    durationPercent: 6,
    swing: 0.65,
    phraseStrength: 50,
    articulationBias: "Mixed"
  },
  LoFi: {
    timingMs: 20,
    velocityRange: 15,
    durationPercent: 8,
    swing: 0.56,
    phraseStrength: 25,
    articulationBias: "Legato"
  }
};
```

### シーン連動

```typescript
export const SceneHumanizePreset = {
  Town: "Natural",
  Field: "Natural",
  Dungeon: "Orchestra",
  Battle: "BossBattle",
  Boss: "BossBattle",
  FinalBoss: "FinalBoss",
  Victory: "Epic",
  Defeat: "Orchestra",
  Menu: "Natural",
  Title: "Epic",
  Ending: "Orchestra"
} satisfies Record<SceneType, HumanizePreset>;
```

### 楽器別補正

```typescript
export interface InstrumentHumanizeModifier {
  timingScale: number;
  velocityScale: number;
}
```

Strings:

```typescript
{
  timingScale: 1.0,
  velocityScale: 0.8
}
```

Choir:

```typescript
{
  timingScale: 1.5,
  velocityScale: 0.5
}
```

Bass:

```typescript
{
  timingScale: 0.7,
  velocityScale: 1.0
}
```

Drums:

```typescript
{
  timingScale: 0.4,
  velocityScale: 1.3
}
```

### ボス戦Phase2推奨

```text
Main Melody    : BossBattle
Counter Melody : Orchestra
Strings Pad    : Orchestra
Choir          : Epic
Bass           : BossBattle
Drums          : FinalBoss
```

### ノード化

```text
Scene
  ↓
Humanize Preset
  ↓
Instrument Modifier
  ↓
Timing / Velocity / Duration / Phrase Dynamics
  ↓
MIDI Output
```

### AI向け出力例

```text
絶望感のあるラスボス第二形態
```

```json
{
  "scene": "FinalBoss",
  "humanizePreset": "FinalBoss",
  "instruments": {
    "strings": "BossBattle",
    "choir": "Epic",
    "bass": "BossBattle",
    "drums": "FinalBoss"
  }
}
```

この方式なら、AIは細かい数値ではなくプリセット名を返すだけでよく、K-Music-Graph側がScene/Tempo/Velocity/Humanize/Arrangementを自動設定できます。

## プリセット選択UIを追加

ComfyUI風のK-Music-Graphでは、ノードごとの詳細設定に加えて、上部にスタイルプリセットを置く構成が有効です。

```text
┌─────────────────────────┐
│ Preset                  │
├─────────────────────────┤
│ Scene      [Boss ▼]     │
│ Style      [JRPG ▼]     │
│ Preset     [FinalBoss]  │
│ Apply              [▶] │
└─────────────────────────┘
```

適用時に次を一括設定します。

```text
Tempo
Energy
Humanize
Arrangement
Drums
Bass
```

### 型定義

```typescript
export type MusicPreset =
  | "Town"
  | "Field"
  | "Dungeon"
  | "Battle"
  | "Boss"
  | "FinalBoss"
  | "JRPG_Boss"
  | "DarkFantasyBoss"
  | "EpicFinalBoss";
```

```typescript
export interface PresetDefinition {
  id: MusicPreset;
  name: string;
  bpmProfile: SceneTempoProfile;
  humanizePreset: HumanizePreset;
  bassStyle: BassStyle;
  drumStyle: DrumStyle;
  energyTemplate: number[];
  instruments: string[];
}
```

### プリセットセレクタ（React想定）

```tsx
interface PresetSelectorProps {
  value: MusicPreset;
  onChange(preset: MusicPreset): void;
}
```

選択肢:

```text
🏘 Town
🌲 Field
🏰 Dungeon
⚔ Battle
👹 Boss
🐉 Final Boss
```

### ボス戦プリセット

JRPG Boss:

```text
BPM       140-160
Humanize  BossBattle
Bass      Ostinato
Drums     Epic
Energy    20, 60, 80, 100, 90
```

Dark Fantasy Boss:

```text
BPM       120-145
Code      i, ♭II, VI, V7
Instruments Strings, Choir, Low Brass
```

Epic Final Boss:

```text
BPM       150-180
Instruments Strings, Choir, Brass, Timpani, Taiko
```

### ノード内UI

Humanizeノード:

```text
Humanize
────────────────
Preset    [BossBattle ▼]
Timing    [ 5 ms ]
Velocity  [ 8 ]
Duration  [ 2 % ]
```

ドラムノード:

```text
Drum Generator
────────────────
Preset    [ Epic ▼ ]
Kick      [36]
Snare     [38]
Crash     [49]
```

ベースノード:

```text
Bass Generator
────────────────
Preset    [ Ostinato ▼ ]
Pattern   [ D A D A ]
```

### AI連携UI

入力:

```text
雪山のラスボス
第二形態で覚醒
```

AI結果:

```text
Recommended Preset: [EpicFinalBoss]
```

表示例:

```text
┌────────────────────┐
│ AI Recommendation  │
├────────────────────┤
│ Epic Final Boss    │
│ BPM 160            │
│ Epic Drum Kit      │
│ Choir Enabled      │
└────────────────────┘
[Apply Preset]
```

### K-Music-Graph向け完成UI

```text
Preset Browser
│
├─ Town
├─ Field
├─ Dungeon
├─ Battle
├─ Boss
└─ FinalBoss
      ↓
Preset Inspector
  Tempo / Energy / Harmony / Bass / Drums / Humanize
      ↓
Apply
      ↓
Node Graph 自動生成
```

さらに発展させる場合、次の2軸フィルタを追加します。

```text
Game: JRPG / ARPG / SRPG
Style: Epic / Dark / Fantasy / Oriental
```

これにより `JRPG × Epic × Boss` から `EpicFinalBoss` を自動選択でき、自然言語→プリセット→ノードグラフ生成が扱いやすくなります。

## 関連ドキュメント

- [MusicGraph](../index.md)
- [ゲームBGMの作成](./ゲームBGMの作成.md)
