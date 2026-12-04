# ゲームBGMの作成

<style>
a {
    text-decoration: none;
    color: #90CAF9;
}
a:hover {
    text-decoration: underline;
    color: #FFFFFF;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style>

ゲームBGMでは、必ずしも **「Aメロ → Bメロ → サビ」** のJ-POP構成にする必要はありません。  
RPGやアクションゲームでは、短時間で聴き終わる完結型ではなく、自然に繰り返せるループ前提の構成が一般的です。

```text
イントロ
  ↓
メインループ(A)
  ↓
展開(B)
  ↓
メインループ(A')
  ↓
ループ
```

## J-POP構成

```text
Aメロ
  ↓
Bメロ
  ↓
サビ
```

プレイヤーが3～4分で聴き終わる前提のポップスには適していますが、長時間プレイのBGMにはそのまま適用しにくい構成です。

## ゲームBGM構成

### 町BGM

```text
Intro
  ↓
A
  ↓
A'
  ↓
B
  ↓
A
  ↓
Loop
```

### 戦闘曲

```text
Intro
  ↓
A
  ↓
B
  ↓
C
  ↓
A
  ↓
Loop
```

### 探索曲

```text
Intro
  ↓
A
  ↓
A'
  ↓
Loop
```

探索曲は特にシンプルな反復構造が有効です。

## K-Music-GraphでおすすめのSection

現在のSection:

```text
Intro
A
B
C
Loop
Outro
```

ゲーム向け推奨Section:

```text
Intro
Theme
Variation
Climax
Loop
Outro
```

### Theme

テーマ旋律を定義します。

```text
町の主旋律
```

### Variation

Themeを発展させた変奏を作ります。

```text
Themeの発展形
```

### Climax

盛り上がり区間を作ります。

```text
音数増加
Counter Melody追加
```

### Loop

ループ区間では、ThemeとVariationの往復を基本にします。

```text
Theme
  ↓
Variation
  ↓
Loop
```

## Compositionノードとの相性

Themeでは主旋律の骨格を作ります。

```text
Theme
  ↓
Motif
  ↓
Phrase
```

Variationでは、Themeとの差分を明確にします。

```text
Theme
  ↓
Variation
```

Climaxでは、レイヤーを段階的に追加します。

```text
Theme
  ↓
Counter Melody
  ↓
Harmony
  ↓
Ostinato
```

## JRPG向け推奨構成

### 町

```text
Intro
  ↓
Theme
  ↓
Variation
  ↓
Loop
```

### ダンジョン

```text
Intro
  ↓
Theme
  ↓
Variation
  ↓
Tension
  ↓
Loop
```

### ボス

```text
Intro
  ↓
Theme
  ↓
BuildUp
  ↓
Climax
  ↓
Loop
```

### ラスボス

```text
Intro
  ↓
Theme
  ↓
Variation
  ↓
BuildUp
  ↓
Climax
  ↓
Phase2
  ↓
Loop
```

## 自然言語との相性

「静かな森の探索曲」と指示した場合:

```text
Section
├ Intro
├ Theme
├ Variation
└ Loop
```

「ドラゴンとの最終決戦」と指示した場合:

```text
Section
├ Intro
├ Theme
├ BuildUp
├ Climax
├ Phase2
└ Loop
```

このように、K-Music-Graphでは **「Aメロ・Bメロ・サビ」よりも、「Theme・Variation・BuildUp・Climax・Loop」構成を標準化する方がゲームBGMとの相性が良い** と考えられます。  
AIが自然言語からSection構造を自動生成しやすく、Adaptive Musicにも発展しやすくなります。

## ゲーム用セクションの型を設計

これはK-Music-Graphの独自性が出る部分です。  
一般的な音楽ソフトのSectionが `Verse / Chorus / Bridge` を中心にするのに対して、ゲーム音楽では次の構造が重要です。

```text
状況(State)
  ↓
セクション(Section)
  ↓
遷移(Transition)
```

### 基本設計

```typescript
export type GameSectionType =
  | "Intro"
  | "Theme"
  | "Variation"
  | "BuildUp"
  | "Climax"
  | "Loop"
  | "Transition"
  | "Outro";
```

### SectionData

```typescript
export interface SectionData {
  id: string;
  name: string;
  type: GameSectionType;
  startBar: number;
  endBar: number;
  loopable: boolean;
  energy: number;
  complexity: number;
}
```

### Energy

ゲーム向けでは必須パラメータです。

```text
energy: 0-100

Intro      10
Theme      30
Variation  40
BuildUp    70
Climax     100
Outro      20
```

### Complexity

作曲密度を表す値として扱います。

```text
complexity: 0-100

Theme      20
Variation  50
Climax     90
```

### ゲーム状態

```typescript
export type GameState =
  | "Explore"
  | "Town"
  | "Battle"
  | "Boss"
  | "Victory"
  | "GameOver";
```

### AdaptiveSection

```typescript
export interface AdaptiveSection {
  state: GameState;
  sectionId: string;
  weight: number;
}
```

### Battle用

`Battle` 状態では、`Theme / Variation / BuildUp / Climax` のセットを持つ設計が扱いやすくなります。

```typescript
export interface BattleMusicSet {
  theme: string;
  variation: string;
  buildup: string;
  climax: string;
}
```

### Transition

ゲーム音楽の核となる設計です。

#### TransitionType

```typescript
export type TransitionType =
  | "Immediate"
  | "NextBar"
  | "NextMeasure"
  | "CrossFade"
  | "Stinger";
```

#### SectionTransition

```typescript
export interface SectionTransition {
  fromSection: string;
  toSection: string;
  transitionType: TransitionType;
  durationBars: number;
}
```

例:

```typescript
{
  fromSection: "Town",
  toSection: "Battle",
  transitionType: "Stinger",
  durationBars: 2
}
```

### Layer構成（FMOD/Wwise風）

#### MusicLayer

```typescript
export interface MusicLayer {
  id: string;
  name: string;
  enabled: boolean;
  volume: number;
}
```

例:

```text
Pad
Strings
Percussion
Choir
```

### Adaptive Layer

```typescript
export interface LayerCondition {
  parameter: string;
  min: number;
  max: number;
}
```

例:

```typescript
{
  parameter: "Danger",
  min: 50,
  max: 100
}
```

### 状況別の推奨セクション

#### Town

```text
Intro
Theme
Variation
Loop
Outro
```

#### Field

```text
Intro
Theme
Variation
Exploration
Loop
Outro
```

#### Dungeon

```text
Intro
Theme
Variation
Tension
Loop
Outro
```

#### Battle

```text
Intro
Theme
BuildUp
Climax
Loop
Victory
```

#### Boss

```text
Intro
Theme
BuildUp
Climax
Phase2
Loop
Victory
```

### Phaseセクション

ボス戦向けに段階管理できます。

```typescript
export interface PhaseSection {
  phase: number;
  sectionId: string;
  hpThreshold: number;
}
```

例:

```text
HP 100%-70%: Theme
HP 70%-30%: BuildUp
HP 30%-0%: Climax
```

### 最終版

K-Music-GraphのSection系は、次の7型を基準にする構成が有効です。

```typescript
SectionData
AdaptiveSection
SectionTransition
BattleMusicSet
MusicLayer
LayerCondition
PhaseSection
```

さらにゲーム音楽特化として、`GameSectionType` を次まで拡張すると、RPG・アクション・ADVの多くを自然言語からノードグラフへ変換しやすくなります。

```typescript
export type GameSectionType =
  | "Intro"
  | "Theme"
  | "Variation"
  | "Exploration"
  | "Tension"
  | "BuildUp"
  | "Climax"
  | "Phase2"
  | "Victory"
  | "Defeat"
  | "Loop"
  | "Transition"
  | "Outro";
```

## 自然言語からSection構成を生成

これはK-Music-GraphのAI Composerの中核です。  
おすすめは **自然言語 → MusicIntent → SectionPlan → NodeGraph** の3段階変換です。

### Step1: 自然言語解析

入力:

```text
静かな森を探索するRPGのフィールド曲。
敵が近づくと緊張感が高まる。
ループ主体。
```

AIが抽出:

```typescript
interface MusicIntent {
  genre: "RPG";
  scene: "Forest";
  mood: "Calm";
  energyMin: 20;
  energyMax: 80;
  adaptive: true;
  loop: true;
}
```

### Step2: SectionPlan生成

MusicIntentから構造を決定します。

```typescript
interface SectionPlan {
  sections: PlannedSection[];
}

interface PlannedSection {
  type: GameSectionType;
  energy: number;
  bars: number;
}
```

生成結果:

```json
{
  "sections": [
    {
      "type": "Intro",
      "energy": 10,
      "bars": 4
    },
    {
      "type": "Theme",
      "energy": 20,
      "bars": 16
    },
    {
      "type": "Variation",
      "energy": 35,
      "bars": 16
    },
    {
      "type": "Tension",
      "energy": 70,
      "bars": 8
    },
    {
      "type": "Loop",
      "energy": 30,
      "bars": 16
    }
  ]
}
```

### Section生成ルール

#### 町

入力:

```text
和風の町
```

出力:

```text
Intro
Theme
Variation
Loop
Outro
```

#### フィールド

入力:

```text
草原探索
```

出力:

```text
Intro
Theme
Variation
Exploration
Loop
```

#### ダンジョン

入力:

```text
不気味な地下遺跡
```

出力:

```text
Intro
Theme
Tension
Variation
Loop
```

#### 戦闘

入力:

```text
通常戦闘
```

出力:

```text
Intro
Theme
BuildUp
Climax
Loop
```

#### ボス

入力:

```text
巨大ドラゴンとの決戦
```

出力:

```text
Intro
Theme
BuildUp
Climax
Phase2
Loop
```

#### ラスボス

入力:

```text
世界の終焉を賭けた最終決戦
```

出力:

```text
Intro
Theme
BuildUp
Climax
Phase2
Phase3
Loop
```

### Rule Engine化

Section生成をAIだけに任せない設計が安定します。

```typescript
enum SceneType {
  Town,
  Field,
  Dungeon,
  Battle,
  Boss,
  FinalBoss
}
```

```typescript
const sectionTemplates = {
  Town: [
    "Intro",
    "Theme",
    "Variation",
    "Loop",
    "Outro"
  ],
  Field: [
    "Intro",
    "Theme",
    "Exploration",
    "Variation",
    "Loop"
  ],
  Dungeon: [
    "Intro",
    "Theme",
    "Tension",
    "Loop"
  ],
  Battle: [
    "Intro",
    "Theme",
    "BuildUp",
    "Climax",
    "Loop"
  ],
  Boss: [
    "Intro",
    "Theme",
    "BuildUp",
    "Climax",
    "Phase2",
    "Loop"
  ]
};
```

### AIが生成するDSL

将来的には自然言語からDSL化して扱う設計が有効です。

```text
雪山のボス戦
```

```yaml
scene: Boss

sections:
  - Intro
  - Theme
  - BuildUp
  - Climax
  - Phase2
  - Loop

energy:
  Intro: 20
  Theme: 50
  BuildUp: 70
  Climax: 100
  Phase2: 95
```

### NodeGraph生成

AIの最終出力:

```text
Section(Intro)
  ↓
Section(Theme)
  ↓
Section(BuildUp)
  ↓
Section(Climax)
  ↓
Section(Phase2)
  ↓
Section(Loop)
```

各Section内部:

```text
Theme
  ↓
Motif
  ↓
Phrase
  ↓
Variation
  ↓
Counter Melody
```

### K-Music-Graph向け完成版

AIには次の4つを生成させる設計が有効です。

```typescript
interface GeneratedMusicPlan {
  intent: MusicIntent;
  sections: SectionPlan;
  arrangement: ArrangementData;
  nodeGraph: KMusicGraph;
}
```

つまり「雪山のボス戦」という自然言語から、次を順に生成します。

```text
1. シーン解析
2. Section構成決定
3. Energyカーブ生成
4. ノードグラフ生成
```

特に **Section生成はAIだけに任せず、Scene → SectionTemplateのルールベースを持つ** ことで、毎回安定したゲーム音楽構成を生成しやすくなります。

## エネルギーカーブの生成ルールを追加

実際のゲームBGMは、`コード進行 → メロディ` よりも、`エネルギー遷移 → セクション構成 → アレンジ → 作曲` の順で決まることが多くあります。  
K-Music-Graphの `Parameter → Adaptive Music` を活かすためにも、Energy Curveは第一級データ型として扱う設計が有効です。

### EnergyCurve型

```typescript
export interface EnergyPoint {
  bar: number;
  energy: number; // 0-100
}

export interface EnergyCurve {
  points: EnergyPoint[];
}
```

例:

```json
{
  "points": [
    { "bar": 0, "energy": 10 },
    { "bar": 8, "energy": 30 },
    { "bar": 16, "energy": 60 },
    { "bar": 24, "energy": 100 },
    { "bar": 32, "energy": 40 }
  ]
}
```

### Sectionから生成するルール

```typescript
export interface SectionEnergyRule {
  sectionType: GameSectionType;
  energyMin: number;
  energyMax: number;
}
```

```typescript
const DefaultSectionEnergy = {
  Intro: [0, 20],
  Theme: [20, 40],
  Variation: [30, 60],
  Exploration: [35, 60],
  Tension: [50, 80],
  BuildUp: [60, 90],
  Climax: [90, 100],
  Phase2: [80, 100],
  Victory: [70, 100],
  Outro: [0, 20]
} as const;
```

### シーン別テンプレート

#### Town

```text
Intro
Theme
Variation
Loop

10 ↓ 25 ↓ 35 ↓ 30
```

```mermaid
graph LR
  I[Intro 10] --> T[Theme 25] --> V[Variation 35] --> L[Loop 30]
```

#### Field

```text
Intro
Theme
Exploration
Variation
Loop

10 ↓ 25 ↓ 45 ↓ 35 ↓ 30
```

#### Dungeon

```text
Intro
Theme
Tension
Loop

15 ↓ 35 ↓ 75 ↓ 50
```

#### Battle

```text
Intro
Theme
BuildUp
Climax
Loop

20 ↓ 50 ↓ 80 ↓ 100 ↓ 85
```

```mermaid
graph LR
  I[Intro 20] --> T[Theme 50] --> B[BuildUp 80] --> C[Climax 100] --> L[Loop 85]
```

#### Boss

```text
Intro
Theme
BuildUp
Climax
Phase2
Loop

30 ↓ 60 ↓ 80 ↓ 100 ↓ 95 ↓ 85
```

### 自然言語から生成

入力:

```text
雪山のボス戦。序盤は静か。後半で一気に盛り上がる。
```

AI解析:

```typescript
{
  scene: "Boss",
  mood: "Cold",
  climaxStyle: "Late"
}
```

生成:

```json
{
  "points": [
    { "bar": 0, "energy": 15 },
    { "bar": 16, "energy": 25 },
    { "bar": 32, "energy": 50 },
    { "bar": 48, "energy": 100 },
    { "bar": 64, "energy": 90 }
  ]
}
```

### EnergyCurveノード

Compositionの前段に置きます。

```text
Natural Language
      ↓
SectionPlan
      ↓
EnergyCurve
      ↓
Motif
      ↓
Phrase
      ↓
CounterMelody
```

### 各ノードへの影響

#### Motif

```text
energy = 20
  ↓
音域狭い / 音数少ない / 跳躍少ない

energy = 90
  ↓
音域広い / 音数多い / 跳躍多い
```

#### Harmony

```text
energy = 20
  ↓
Triad中心

energy = 100
  ↓
Maj7 / 7sus4 / dim / add9
```

#### Arrangement

```text
energy = 20
  ↓
Pad / Piano

energy = 50
  ↓
Strings追加

energy = 80
  ↓
Percussion追加

energy = 100
  ↓
Choir追加 / Brass追加
```

### ゲームパラメータ連携

K-Music-Graphの最大の武器として、`Danger` などのパラメータでEnergyCurveを動的補正します。

```text
Danger
  ↓
EnergyCurve Modifier
  ↓
EnergyCurve
```

```typescript
Energy = BaseEnergy + Danger * 0.5
```

```text
Danger = 0   → Energy = 30
Danger = 100 → Energy = 80
```

### 最終追加型

```typescript
export interface EnergyPoint {
  bar: number;
  energy: number;
}

export interface EnergyCurve {
  points: EnergyPoint[];
}

export interface EnergyProfile {
  minEnergy: number;
  maxEnergy: number;
  averageEnergy: number;
  climaxBar: number;
}
```

この設計をSectionPlanの次の必須ステップにすると、ゲーム音楽向けの生成パイプラインを安定化できます。

```text
自然言語
  ↓
Intent
  ↓
SectionPlan
  ↓
EnergyCurve
  ↓
Composition
  ↓
Arrangement
  ↓
Performance
```

AIは先にEnergyCurveを設計し、その後でメロディやアレンジを作る流れにすることで、単調な曲になりにくくなります。

## 曲の長さからカーブを自動生成

これは重要な設計です。  
通常のAI作曲は `自然言語 → Section → 作曲` になりがちですが、K-Music-Graphでは `自然言語 → SectionPlan → EnergyCurve → 作曲` の順にする方が品質を安定させやすくなります。  
さらに、Section数ではなく **曲長からEnergyCurveを自動生成** できるようにします。

### 基本型

```typescript
export interface EnergyPoint {
  bar: number;
  energy: number;
}

export interface EnergyCurve {
  points: EnergyPoint[];
}
```

### LengthProfile

```typescript
export interface LengthProfile {
  totalBars: number;
  introRatio: number;
  developmentRatio: number;
  climaxRatio: number;
  outroRatio: number;
}
```

### 自動生成ルール

#### 16小節（ショートループ）

```text
1-4    Intro
5-8    Theme
9-12   Variation
13-16  Loop
```

```text
10
  ↓
40
  ↓
60
  ↓
40
```

```json
[
  { "bar": 0, "energy": 10 },
  { "bar": 4, "energy": 40 },
  { "bar": 8, "energy": 60 },
  { "bar": 12, "energy": 40 }
]
```

#### 32小節（一般的RPG）

```text
1-8    Intro
9-16   Theme
17-24  Variation
25-32  Loop
```

```text
10
  ↓
30
  ↓
60
  ↓
40
```

```typescript
function generate32BarCurve(): EnergyCurve {
  return {
    points: [
      { bar: 0, energy: 10 },
      { bar: 8, energy: 30 },
      { bar: 16, energy: 60 },
      { bar: 24, energy: 40 }
    ]
  };
}
```

#### 64小節（ボス曲）

```text
1-8    Intro
9-24   Theme
25-40  BuildUp
41-56  Climax
57-64  LoopStart
```

```text
20
  ↓
45
  ↓
80
  ↓
100
  ↓
85
```

```json
[
  { "bar": 0, "energy": 20 },
  { "bar": 16, "energy": 45 },
  { "bar": 32, "energy": 80 },
  { "bar": 48, "energy": 100 },
  { "bar": 64, "energy": 85 }
]
```

### Length → Section変換

```typescript
export function generateSections(
  totalBars: number
): GameSectionType[] {
  if (totalBars <= 16) {
    return [
      "Intro",
      "Theme",
      "Variation",
      "Loop"
    ];
  }

  if (totalBars <= 32) {
    return [
      "Intro",
      "Theme",
      "Variation",
      "Loop"
    ];
  }

  if (totalBars <= 64) {
    return [
      "Intro",
      "Theme",
      "BuildUp",
      "Climax",
      "Loop"
    ];
  }

  return [
    "Intro",
    "Theme",
    "Variation",
    "BuildUp",
    "Climax",
    "Phase2",
    "Loop"
  ];
}
```

### シーン補正

#### Town

```typescript
maxEnergy = 50;
```

```text
10
  ↓
25
  ↓
40
  ↓
30
```

#### Exploration

```typescript
maxEnergy = 70;
```

#### Battle

```typescript
maxEnergy = 100;
```

#### Boss

```typescript
maxEnergy = 100; // クライマックス必須
```

### ループ用補正

ゲームBGMでは終端の扱いが重要です。

NG:

```text
10
  ↓
30
  ↓
70
  ↓
100
```

OK:

```text
10
  ↓
30
  ↓
70
  ↓
100
  ↓
40
  ↓
次周回: 10
```

最後を少し下げておくことで、次ループ頭へ自然に接続できます。

### Parameter対応

```typescript
export interface EnergyModifier {
  parameter: string;
  scale: number;
}
```

例:

```text
Danger = 0   → Energy = 30
Danger = 100 → Energy = 80
```

### AI Composer最終フロー

```text
自然言語
  ↓
MusicIntent
  ↓
曲長決定（32 Bars）
  ↓
Section Generator
  ↓
Energy Curve Generator
  ↓
Motif Generator
  ↓
Phrase Generator
  ↓
Counter Melody
  ↓
Arrangement
  ↓
Performance
```

**曲長 → Section → EnergyCurve** をルールエンジンとして自動生成し、AIは「森の探索曲」「ボス戦」「和風の町」といった意図決定に集中させる設計が、最も安定して再利用しやすいアーキテクチャです。

## シーン別の曲長プリセット

実際のゲーム音楽は、シーンごとに定番の曲長があります。  
たとえば「和風の町」は32小節より64小節の方が自然になることが多いため、K-Music-GraphにScenePresetを持たせます。

### SceneType

```typescript
export type SceneType =
  | "Town"
  | "Field"
  | "Dungeon"
  | "Battle"
  | "Boss"
  | "FinalBoss"
  | "Event"
  | "Victory"
  | "Defeat"
  | "Menu"
  | "Title"
  | "Ending";
```

### LengthPreset

```typescript
export interface LengthPreset {
  minBars: number;
  defaultBars: number;
  maxBars: number;
}
```

### SceneLengthPreset

```typescript
export const SceneLengthPreset: Record<SceneType, LengthPreset> = {
  Town: {
    minBars: 32,
    defaultBars: 64,
    maxBars: 96
  },
  Field: {
    minBars: 48,
    defaultBars: 64,
    maxBars: 128
  },
  Dungeon: {
    minBars: 48,
    defaultBars: 64,
    maxBars: 128
  },
  Battle: {
    minBars: 32,
    defaultBars: 48,
    maxBars: 64
  },
  Boss: {
    minBars: 64,
    defaultBars: 96,
    maxBars: 128
  },
  FinalBoss: {
    minBars: 96,
    defaultBars: 128,
    maxBars: 256
  },
  Event: {
    minBars: 16,
    defaultBars: 32,
    maxBars: 64
  },
  Victory: {
    minBars: 8,
    defaultBars: 16,
    maxBars: 32
  },
  Defeat: {
    minBars: 8,
    defaultBars: 16,
    maxBars: 32
  },
  Menu: {
    minBars: 16,
    defaultBars: 32,
    maxBars: 64
  },
  Title: {
    minBars: 32,
    defaultBars: 64,
    maxBars: 128
  },
  Ending: {
    minBars: 128,
    defaultBars: 256,
    maxBars: 512
  }
};
```

### セクションテンプレート

```typescript
export interface SceneTemplate {
  sections: GameSectionType[];
}
```

#### Town

```typescript
["Intro", "Theme", "Variation", "Loop", "Outro"]
```

#### Field

```typescript
["Intro", "Theme", "Exploration", "Variation", "Loop"]
```

#### Dungeon

```typescript
["Intro", "Theme", "Tension", "Variation", "Loop"]
```

#### Battle

```typescript
["Intro", "Theme", "BuildUp", "Climax", "Loop"]
```

#### Boss

```typescript
["Intro", "Theme", "BuildUp", "Climax", "Phase2", "Loop"]
```

#### FinalBoss

```typescript
["Intro", "Theme", "BuildUp", "Climax", "Phase2", "Phase3", "Loop"]
```

### Energyテンプレート

```typescript
export interface EnergyTemplate {
  values: number[];
}
```

#### Town

```typescript
[10, 25, 35, 30, 10]
```

#### Field

```typescript
[10, 30, 50, 40, 30]
```

#### Dungeon

```typescript
[15, 35, 75, 60, 50]
```

#### Battle

```typescript
[25, 50, 80, 100, 85]
```

#### Boss

```typescript
[20, 60, 80, 100, 95, 85]
```

#### FinalBoss

```typescript
[20, 50, 75, 100, 95, 100, 90]
```

### 自然言語 → 自動生成

入力:

```text
夕暮れの和風の町
```

Intent:

```typescript
{ scene: "Town" }
```

Length:

```text
64 bars
```

Sections:

```text
Intro
Theme
Variation
Loop
Outro
```

Energy:

```text
10
 ↓
25
 ↓
35
 ↓
30
 ↓
10
```

入力:

```text
雪山のラスボス戦
```

Intent:

```typescript
{ scene: "FinalBoss" }
```

Length:

```text
128 bars
```

Sections:

```text
Intro
Theme
BuildUp
Climax
Phase2
Phase3
Loop
```

Energy:

```text
20
 ↓
50
 ↓
75
 ↓
100
 ↓
95
 ↓
100
 ↓
90
```

### 最終的な生成パイプライン

```text
自然言語
    ↓
MusicIntent
    ↓
SceneType
    ↓
LengthPreset
    ↓
SectionTemplate
    ↓
EnergyTemplate
    ↓
SectionPlan
    ↓
EnergyCurve
    ↓
Composition
    ↓
Arrangement
    ↓
Performance
```

この設計により、AIはシーン決定に集中し、曲長・セクション構成・エネルギーカーブは規則ベースで自動生成できます。K-Music-Graphの自然言語作曲フローを安定して再利用可能な形へ近づけられます。

## 曲長を秒数から換算

K-Music-Graphでは必須の設計です。  
ユーザーは「30秒の戦闘曲」「2分の町BGM」「90秒のボス曲」のように指定するため、内部では `秒数 → 小節数 → Section → EnergyCurve` へ変換します。

### 基本式

1小節の長さ:

```text
BarSeconds = (TimeSignatureNumerator * 60) / BPM
```

4/4拍子の場合:

```text
BarSeconds = (4 * 60) / BPM
```

BPM=120:

```text
240 / 120 = 2秒
1小節 = 2秒
```

BPM=90:

```text
240 / 90 = 2.666...秒
```

### 秒数 → 小節数

```typescript
export function secondsToBars(
  durationSeconds: number,
  bpm: number,
  beatsPerBar = 4
): number {
  const barSeconds = (beatsPerBar * 60) / bpm;
  return Math.ceil(durationSeconds / barSeconds);
}
```

実例（BPM=120）:

```text
30秒  -> 30 / 2 = 15  -> 16 Bars（4小節単位補正）
60秒  -> 60 / 2 = 30  -> 32 Bars
90秒  -> 90 / 2 = 45  -> 48 Bars
120秒 -> 120 / 2 = 60 -> 64 Bars
```

### 小節丸め（量子化）

ゲームBGMでは `13 Bars / 29 Bars / 53 Bars` のような長さは使いにくいため、候補へ丸めます。

```typescript
export function quantizeBars(bars: number): number {
  const candidates = [8, 16, 32, 48, 64, 96, 128, 256];
  return candidates.reduce((prev, curr) =>
    Math.abs(curr - bars) < Math.abs(prev - bars) ? curr : prev
  );
}
```

### DurationPreset型

```typescript
export interface DurationPreset {
  durationSeconds: number;
  bpm: number;
  bars: number;
}
```

### シーン別推奨秒数

```typescript
export const SceneDurationPreset = {
  Town: 120,
  Field: 120,
  Dungeon: 120,
  Battle: 60,
  Boss: 90,
  FinalBoss: 150,
  Event: 45,
  Victory: 15,
  Defeat: 15,
  Title: 60,
  Ending: 180
} as const;
```

### 自動生成例

入力:

```text
和風の町BGM
```

解析:

```text
Scene = Town
```

プリセット:

```text
120秒
```

BPM:

```text
90
```

計算:

```text
120 * 90 / 240 = 45 Bars
```

量子化:

```text
48 Bars
```

生成:

```text
Intro      8
Theme      16
Variation  16
Outro      8
```

### Sectionへの自動配分

```typescript
export interface SectionAllocationRule {
  intro: number;
  theme: number;
  variation: number;
  climax: number;
  outro: number;
}
```

町向けルール:

```typescript
{
  intro: 0.15,
  theme: 0.35,
  variation: 0.35,
  outro: 0.15
}
```

48 Barsへの配分:

```text
Intro      8
Theme      16
Variation  16
Outro      8
```

### 自然言語から最終生成

入力:

```text
90秒の雪山ボス戦
```

Intent:

```text
Scene = Boss
Duration = 90秒
BPM = 140
```

計算:

```text
90 * 140 / 240 = 52.5
```

量子化:

```text
64 Bars
```

Section:

```text
Intro      8
Theme      16
BuildUp    16
Climax     16
Phase2     8
```

EnergyCurve:

```text
20 ↓ 50 ↓ 80 ↓ 100 ↓ 90
```

最終的にK-Music-Graphでは、次の流れを標準化します。

```text
自然言語
  ↓
Scene
  ↓
Duration(sec)
  ↓
BPM
  ↓
Bars
  ↓
Section配分
  ↓
EnergyCurve
  ↓
Composition
```

これにより、ユーザーが「2分の町BGM」「45秒のイベント曲」と入力するだけで、合理的なセクション構成まで自動生成しやすくなります。

## テンポ変更にも対応

K-Music-Graphでは重要な設計です。  
固定BPM前提の `秒数 → BPM → Bars` だけでは、`Intro 90 BPM / Theme 110 BPM / Climax 140 BPM` のようなゲーム音楽のテンポ変化を扱いきれません。  
そのため、単一式 `Bars = Seconds * BPM / 240` ではなく、区間ごとのテンポ計算へ拡張します。

### TempoMap型を追加

```typescript
export interface TempoPoint {
  bar: number;
  bpm: number;
}

export interface TempoMap {
  points: TempoPoint[];
}
```

例:

```typescript
{
  points: [
    { bar: 0, bpm: 90 },
    { bar: 16, bpm: 110 },
    { bar: 32, bpm: 140 }
  ]
}
```

### Timelineを拡張

```typescript
export interface SongData {
  timeSignature: [number, number];
  tempoMap: TempoMap;
  loop: boolean;
}
```

固定BPMではなく `tempoMap` を標準にします。

### Sectionごとにテンポ指定

```typescript
export interface SectionData {
  id: string;
  type: GameSectionType;
  startBar: number;
  endBar: number;
  bpm?: number;
}
```

例:

```text
Intro      90
Theme      110
BuildUp    130
Climax     150
```

### 秒数計算

1小節の秒数:

```typescript
function getBarSeconds(
  bpm: number,
  beatsPerBar = 4
) {
  return (beatsPerBar * 60) / bpm;
}
```

Sectionの長さ:

```typescript
function sectionDuration(
  bars: number,
  bpm: number
) {
  return bars * (240 / bpm);
}
```

計算例:

```text
Intro:   8 Bars  at  90 BPM  =  8 * 240 / 90  = 21.3秒
Theme:   16 Bars at 110 BPM  = 34.9秒
BuildUp: 16 Bars at 130 BPM  = 29.5秒
Climax:  16 Bars at 150 BPM  = 25.6秒

総時間: 111.3秒
```

### TempoCurve

Energyと連動するテンポ曲線として扱います。

```typescript
export interface TempoCurvePoint {
  bar: number;
  bpm: number;
}

export interface TempoCurve {
  points: TempoCurvePoint[];
}
```

最重要ルールは `Energy → Tempo` の写像です。

```text
Energy 10   ->  80 BPM
Energy 50   -> 110 BPM
Energy 100  -> 150 BPM
```

自動生成:

```typescript
function energyToTempo(
  energy: number
): number {
  return Math.round(80 + energy * 0.7);
}
```

例:

```text
Energy: 10  25  50  75  100
Tempo:  87  98 115 133 150
```

### 自然言語対応

入力:

```text
最初は静か、後半で盛り上がるボス戦
```

AI生成:

```text
EnergyCurve: 20 ↓ 40 ↓ 80 ↓ 100
TempoCurve:   90 ↓ 105 ↓ 130 ↓ 150
```

### Adaptive Music

`Danger` などのパラメータ連動で、`Danger → Energy → Tempo` を実行します。

```text
Danger = 0   -> Tempo = 100
Danger = 100 -> Tempo = 150
```

### K-Music-Graph向け完成版

Timelineに次を追加します。

```typescript
export interface SongData {
  timeSignature: [number, number];
  tempoMap: TempoMap;
  energyCurve: EnergyCurve;
  loop: boolean;
}
```

生成順序:

```text
自然言語
  ↓
Scene
  ↓
Duration(sec)
  ↓
SectionPlan
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
Bars再計算
  ↓
Composition
```

これにより「静かな導入 → 徐々に盛り上がる → 激しいクライマックス」のような意図を、テンポ変化込みで自動生成できます。  
さらにK-Music-Graph独自の機能として、`Parameter(Danger) → EnergyCurve Modifier → TempoMap更新` まで実現可能になります。

## テンポカーブを滑らかに補間

K-Music-Graphでは重要な設計です。  
実際のゲーム音楽は `90 → 120 → 150 BPM` のような段差ではなく、`90, 92, 95, 98, 102...` のように連続的に変化する方が自然です。

### TempoCurve改良

現状の点列だけの定義では折れ線になりやすいため、補間方式を持たせます。

```typescript
export type InterpolationType =
  | "Step"
  | "Linear"
  | "Smooth"
  | "Bezier"
  | "EaseIn"
  | "EaseOut"
  | "EaseInOut";

export interface TempoPoint {
  bar: number;
  bpm: number;
}

export interface TempoCurve {
  points: TempoPoint[];
  interpolation: InterpolationType;
}
```

### 線形補間

```text
Bar 0  = 90
Bar 16 = 120
```

補間例:

```text
90
92
94
96
98
100
...
120
```

```typescript
export function lerp(
  a: number,
  b: number,
  t: number
): number {
  return a + (b - a) * t;
}
```

### EaseInOut

ゲームBGM向きの補間で、開始と終端を緩やかにし、中盤で変化量を上げます。

```typescript
function easeInOut(t: number) {
  return t * t * (3 - 2 * t);
}
```

`90 → 120 BPM` の出力例:

```text
90
91
93
97
102
108
113
117
119
120
```

### Catmull-Rom

EnergyCurveとの相性が良く、AI作曲でも自然なS字変化を作りやすい補間です。

制御点:

```text
0   90
16  120
32  140
48  100
```

補間イメージ:

```text
90
92
95
99
104
110
116
120
125
130
135
138
140
...
```

### TempoSegment

実用上は区間ごとに補間方式を持てる設計が扱いやすくなります。

```typescript
export interface TempoSegment {
  startBar: number;
  endBar: number;
  startBpm: number;
  endBpm: number;
  interpolation: InterpolationType;
}

export interface TempoCurve {
  segments: TempoSegment[];
}
```

例:

```typescript
[
  {
    startBar: 0,
    endBar: 16,
    startBpm: 90,
    endBpm: 120,
    interpolation: "EaseInOut"
  },
  {
    startBar: 16,
    endBar: 32,
    startBpm: 120,
    endBpm: 150,
    interpolation: "Linear"
  },
  {
    startBar: 32,
    endBar: 48,
    startBpm: 150,
    endBpm: 100,
    interpolation: "Smooth"
  }
]
```

### EnergyCurveとの統合

TempoCurveを別管理するより、次の順で生成すると一貫性を維持しやすくなります。

```text
EnergyCurve
  ↓
EnergyToTempo
  ↓
TempoCurveInterpolator
  ↓
TempoMap
```

例:

```text
Energy: 20 ↓ 40 ↓ 80 ↓ 100
Tempo:  90 ↓ 105 ↓ 130 ↓ 150
補間後: 90, 91, 92, 94, 96, 100, 105, 110, 116, 123, 130 ... 150
```

### K-Music-Graph向け完成版

追加ノード案:

```text
SectionPlan
     ↓
EnergyCurve
     ↓
EnergyToTempo
     ↓
Tempo Interpolator
     ↓
TempoMap
```

型案:

```typescript
export interface TempoMap {
  bars: number[];
  bpms: number[];
}
```

高解像度版:

```typescript
export interface TempoSample {
  beat: number;
  bpm: number;
}

export interface TempoMap {
  samples: TempoSample[];
}
```

これにより、町BGMの緩やかな変化、ボス戦の加速、ラスボスPhase2での減速→再加速といった演出を自然言語から自動生成しやすくなります。  
標準補間としては **EaseInOut + Catmull-Rom** の組み合わせが有効です。

## Catmull-Rom補間を実装

K-Music-GraphのTempoCurveでは、まず **Uniform Catmull-Rom Spline** を採用すると、実装負荷と実用性のバランスが良くなります。

### 型定義

```typescript
export interface TempoPoint {
  bar: number;
  bpm: number;
}

export interface TempoCurve {
  points: TempoPoint[];
}
```

### Catmull-Rom補間

4点から1区間を補間します。

```typescript
export function catmullRom(
  p0: number,
  p1: number,
  p2: number,
  p3: number,
  t: number
): number {
  const t2 = t * t;
  const t3 = t2 * t;

  return 0.5 * (
    (2 * p1) +
    (-p0 + p2) * t +
    (2 * p0 - 5 * p1 + 4 * p2 - p3) * t2 +
    (-p0 + 3 * p1 - 3 * p2 + p3) * t3
  );
}
```

### TempoCurveサンプリング

制御点例:

```text
Bar  BPM
0    90
16   120
32   140
48   100
```

```typescript
export function sampleTempoCurve(
  points: TempoPoint[],
  bar: number
): number {
  if (points.length < 2) {
    throw new Error("Need at least 2 points");
  }

  let segment = 0;
  for (let i = 0; i < points.length - 1; i++) {
    if (bar >= points[i].bar && bar <= points[i + 1].bar) {
      segment = i;
      break;
    }
  }

  const p0 = points[Math.max(0, segment - 1)];
  const p1 = points[segment];
  const p2 = points[Math.min(points.length - 1, segment + 1)];
  const p3 = points[Math.min(points.length - 1, segment + 2)];

  const localT = (bar - p1.bar) / (p2.bar - p1.bar);

  return catmullRom(
    p0.bpm,
    p1.bpm,
    p2.bpm,
    p3.bpm,
    localT
  );
}
```

### 1小節単位TempoMap生成

```typescript
export function generateTempoMap(
  curve: TempoCurve,
  totalBars: number
): number[] {
  const result: number[] = [];

  for (let bar = 0; bar <= totalBars; bar++) {
    result.push(sampleTempoCurve(curve.points, bar));
  }

  return result;
}
```

### 使用例

```typescript
const curve: TempoCurve = {
  points: [
    { bar: 0, bpm: 90 },
    { bar: 16, bpm: 120 },
    { bar: 32, bpm: 140 },
    { bar: 48, bpm: 100 }
  ]
};

const map = generateTempoMap(curve, 48);
```

出力イメージ:

```text
Bar 0  = 90
Bar 1  = 91
Bar 2  = 92
...
Bar 15 = 119
Bar 16 = 120
Bar 17 = 122
Bar 18 = 124
...
Bar 31 = 139
Bar 32 = 140
Bar 33 = 139
Bar 34 = 137
...
Bar 48 = 100
```

### オーバーシュート対策

Catmull-Romは、`90 → 120 → 140 → 100` のような点列で一時的に 145 などへ飛び出す場合があります。  
ゲームBGMではテンポ暴れを避けるため、区間クランプを適用します。

```typescript
function clamp(
  value: number,
  min: number,
  max: number
) {
  return Math.max(min, Math.min(max, value));
}
```

```typescript
return clamp(
  interpolatedValue,
  Math.min(p1.bpm, p2.bpm),
  Math.max(p1.bpm, p2.bpm)
);
```

### K-Music-Graph向け拡張

テンポ専用で終わらせず、カーブ補間を共通基盤にします。

```typescript
export interface CurvePoint {
  x: number;
  y: number;
}

export interface SplineCurve {
  points: CurvePoint[];
}
```

共通利用対象:

```text
EnergyCurve
TempoCurve
VolumeCurve
FilterCurve
DangerCurve
EmotionCurve
```

### 推奨ノード追加

```text
EnergyCurve
      ↓
SplineInterpolator
      ↓
TempoCurve

EnergyCurve
      ↓
SplineInterpolator
      ↓
ArrangementCurve

EnergyCurve
      ↓
SplineInterpolator
      ↓
ComplexityCurve
```

この構成により、K-Music-Graphは次のようなゲーム向け生成パイプラインを構築できます。

```text
自然言語
  ↓
Section
  ↓
EnergyCurve
  ↓
CatmullRom補間
  ↓
Tempo
  ↓
Arrangement
  ↓
Composition
```

## BPMの範囲制限を設定

Catmull-Rom補間では、制御点 `90 → 120 → 140 → 100` から一時的に `145` や `150` へオーバーシュートする可能性があります。  
また、ゲームBGMでは `20 BPM` や `320 BPM` のような値は再生エンジン上で不安定になりやすいため、明示的な制約が必要です。

### BPM制約型

```typescript
export interface BpmConstraint {
  minBpm: number;
  maxBpm: number;
}
```

### グローバル制約

```typescript
export const DefaultBpmConstraint: BpmConstraint = {
  minBpm: 40,
  maxBpm: 220
};
```

### シーン別制約

```typescript
export const SceneBpmConstraint = {
  Town: {
    minBpm: 60,
    maxBpm: 120
  },
  Field: {
    minBpm: 70,
    maxBpm: 140
  },
  Dungeon: {
    minBpm: 60,
    maxBpm: 130
  },
  Battle: {
    minBpm: 100,
    maxBpm: 180
  },
  Boss: {
    minBpm: 120,
    maxBpm: 200
  },
  FinalBoss: {
    minBpm: 120,
    maxBpm: 220
  },
  Victory: {
    minBpm: 90,
    maxBpm: 180
  },
  Defeat: {
    minBpm: 40,
    maxBpm: 90
  }
} as const;
```

### Clamp関数

```typescript
export function clampBpm(
  bpm: number,
  constraint: BpmConstraint
): number {
  return Math.max(
    constraint.minBpm,
    Math.min(constraint.maxBpm, bpm)
  );
}
```

Catmull-Romの出力に組み込む場合:

```typescript
function interpolateTempo(
  value: number,
  constraint: BpmConstraint
) {
  return clampBpm(value, constraint);
}
```

### BPM変化量制限（Tempo Slew Rate）

実運用では絶対値制約に加えて、**1小節あたりの変化量制限** が重要です。  
`Bar15 = 90` から `Bar16 = 140` のような50 BPMジャンプは不自然になりやすいため、最大変化量を制限します。

```typescript
export interface TempoSlewRate {
  maxDeltaPerBar: number;
}
```

推奨値:

```typescript
{
  maxDeltaPerBar: 4
}
```

この設定なら:

```text
90
↓
94
98
102
106
...
140
```

### TempoCurveSettings

```typescript
export interface TempoCurveSettings {
  interpolation: "Linear"
              | "EaseInOut"
              | "CatmullRom";
  bpmConstraint: BpmConstraint;
  maxDeltaPerBar: number;
}
```

### Natural Language連携

入力:

```text
激しいラスボス戦
```

AI解析:

```typescript
{
  scene: "FinalBoss"
}
```

生成:

```text
BPM制約: 120-220
EnergyCurve: 20, 50, 80, 100
TempoCurve: 120, 140, 180, 220
```

Catmull-Rom補間後:

```text
120
123
127
132
138
145
153
162
172
182
194
207
220
```

Clamp適用後:

```text
最大220を保証
```

### K-Music-Graph推奨設定

```typescript
export const DefaultTempoSettings = {
  interpolation: "CatmullRom",
  bpmConstraint: {
    minBpm: 50,
    maxBpm: 220
  },
  maxDeltaPerBar: 4
} as const;
```

さらに上位ノードとして `Tempo Limiter` を追加すると、安全で自然なテンポ変化を保証しやすくなります。

```text
Scene
  ↓
BPM Constraint
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
CatmullRom
  ↓
Limiter
  ↓
TempoMap
```

## シーン別BPM設定を型安全にする

TypeScriptの型システムを使うと、`SceneType → BpmConstraint` を安全に管理できます。  
`Record<string, ...>` のままだと `SceneBpmConstraint["AAAA"]` のような参照を防ぎにくいため、Union型と `satisfies` を組み合わせます。

### SceneType

```typescript
export const SceneTypes = [
  "Town",
  "Field",
  "Dungeon",
  "Battle",
  "Boss",
  "FinalBoss",
  "Event",
  "Victory",
  "Defeat",
  "Menu",
  "Title",
  "Ending"
] as const;

export type SceneType = typeof SceneTypes[number];
```

### BPM制約型

```typescript
export interface BpmRange {
  readonly min: number;
  readonly default: number;
  readonly max: number;
  readonly maxDeltaPerBar: number;
}
```

### 型安全なプリセット

```typescript
export const SceneBpmPreset = {
  Town: {
    min: 60,
    default: 90,
    max: 120,
    maxDeltaPerBar: 2
  },
  Field: {
    min: 70,
    default: 100,
    max: 140,
    maxDeltaPerBar: 3
  },
  Dungeon: {
    min: 60,
    default: 85,
    max: 130,
    maxDeltaPerBar: 2
  },
  Battle: {
    min: 100,
    default: 140,
    max: 180,
    maxDeltaPerBar: 4
  },
  Boss: {
    min: 120,
    default: 150,
    max: 200,
    maxDeltaPerBar: 4
  },
  FinalBoss: {
    min: 130,
    default: 170,
    max: 220,
    maxDeltaPerBar: 5
  },
  Event: {
    min: 70,
    default: 100,
    max: 150,
    maxDeltaPerBar: 3
  },
  Victory: {
    min: 100,
    default: 140,
    max: 180,
    maxDeltaPerBar: 5
  },
  Defeat: {
    min: 40,
    default: 60,
    max: 90,
    maxDeltaPerBar: 2
  },
  Menu: {
    min: 60,
    default: 90,
    max: 120,
    maxDeltaPerBar: 2
  },
  Title: {
    min: 70,
    default: 110,
    max: 150,
    maxDeltaPerBar: 3
  },
  Ending: {
    min: 50,
    default: 80,
    max: 130,
    maxDeltaPerBar: 2
  }
} satisfies Record<SceneType, BpmRange>;
```

### ヘルパー

```typescript
export function getBpmPreset(
  scene: SceneType
): BpmRange {
  return SceneBpmPreset[scene];
}
```

### AIとの連携

```typescript
export interface MusicIntent {
  scene: SceneType;
  energy: number;
  complexity: number;
}
```

```typescript
const preset = getBpmPreset(intent.scene);
const bpm = preset.default;
```

### Energy連動

```typescript
export function energyToBpm(
  energy: number,
  preset: BpmRange
): number {
  const t = energy / 100;
  return Math.round(
    preset.min + (preset.max - preset.min) * t
  );
}
```

Town（60-120 BPM）の例:

```text
Energy 0   -> 60
Energy 50  -> 90
Energy 100 -> 120
```

### Sceneごとのテンポ特性

BPMレンジだけでなく、補間・カーブ特性を持たせると拡張しやすくなります。

```typescript
export interface SceneTempoProfile {
  bpm: BpmRange;
  preferredInterpolation:
    | "Linear"
    | "EaseInOut"
    | "CatmullRom";
  preferredCurve:
    | "Flat"
    | "Rise"
    | "Fall"
    | "Wave";
}
```

```typescript
export const SceneTempoProfiles:
Record<SceneType, SceneTempoProfile> = {
  Town: {
    bpm: SceneBpmPreset.Town,
    preferredInterpolation: "CatmullRom",
    preferredCurve: "Wave"
  },
  Field: {
    bpm: SceneBpmPreset.Field,
    preferredInterpolation: "CatmullRom",
    preferredCurve: "Wave"
  },
  Dungeon: {
    bpm: SceneBpmPreset.Dungeon,
    preferredInterpolation: "EaseInOut",
    preferredCurve: "Rise"
  },
  Battle: {
    bpm: SceneBpmPreset.Battle,
    preferredInterpolation: "EaseInOut",
    preferredCurve: "Rise"
  },
  Boss: {
    bpm: SceneBpmPreset.Boss,
    preferredInterpolation: "CatmullRom",
    preferredCurve: "Rise"
  },
  FinalBoss: {
    bpm: SceneBpmPreset.FinalBoss,
    preferredInterpolation: "CatmullRom",
    preferredCurve: "Wave"
  },
  Event: {
    bpm: SceneBpmPreset.Event,
    preferredInterpolation: "Linear",
    preferredCurve: "Flat"
  },
  Victory: {
    bpm: SceneBpmPreset.Victory,
    preferredInterpolation: "EaseInOut",
    preferredCurve: "Rise"
  },
  Defeat: {
    bpm: SceneBpmPreset.Defeat,
    preferredInterpolation: "Linear",
    preferredCurve: "Fall"
  },
  Menu: {
    bpm: SceneBpmPreset.Menu,
    preferredInterpolation: "CatmullRom",
    preferredCurve: "Flat"
  },
  Title: {
    bpm: SceneBpmPreset.Title,
    preferredInterpolation: "EaseInOut",
    preferredCurve: "Rise"
  },
  Ending: {
    bpm: SceneBpmPreset.Ending,
    preferredInterpolation: "CatmullRom",
    preferredCurve: "Fall"
  }
};
```

### 最終形

```text
SceneType
    ↓
SceneTempoProfile
    ↓
EnergyCurve
    ↓
TempoCurve
    ↓
CatmullRom
    ↓
TempoMap
```

`satisfies Record<SceneType, BpmRange>` を使うことで、SceneType追加時の設定漏れ検出、不正キー防止、Rust側スキーマとの同期性向上が期待できます。

## 関連ドキュメント

- [MusicGraph](../index.md)
- [ノードベースのBGM作成](./ノードベースのBGM作成.md)
- [メロディーの改善](./メロディーの改善.md)
- [現実装の評価](./現実装の評価.md)
- [Composition層のノード構成](./Composition層のノード構成.md)
- [ノードごとの入出力型](./ノードごとの入出力型.md)
- [TypeScriptの型定義](./TypeScriptの型定義.md)
