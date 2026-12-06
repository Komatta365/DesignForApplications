# ゲームBGMの作成手順（探索、ダンジョン）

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

ゲームBGMをノードベースで作る場合、最初に曲を書くのではなく、次の順で設計すると管理しやすくなります。

```text
ゲーム体験
  ↓
State
  ↓
Section
  ↓
Phrase / Layer
```

探索曲とダンジョン曲は、メロディの書き方だけでなく、テンポ、緊張度、セクション遷移、環境レイヤーの扱いも分けて設計します。

## 探索BGMの作成手順

草原フィールドを作る例です。

### 1. 感情を決める

まず音楽ではなく体験を決めます。

```text
広い草原
  ↓
穏やか
  ↓
少し冒険感
  ↓
敵は少ない
```

これを音楽要件へ変換します。

```text
テンポ: 90 BPM
明るい
緊張度: 20/100
ループ性重視
```

K-Music-Graphでは、感情や緊張度をそのまま音楽ノードへ渡すための要求データとして管理します。

```typescript
interface ExplorationMusicIntent {
  scene: "Exploration";
  environment: "Grassland";
  tempo: 90;
  mood: "Bright";
  tension: 20;
  energy: 20;
  complexity: 40;
  memorability: 60;
  enemyDensity: "Low";
  loopPriority: true;
}
```

探索BGMの目標値は次の範囲です。

| 項目 | 推奨値 |
|---|---:|
| Energy | 10～40 |
| Tension | 10～30 |
| Complexity | 20～50 |
| Memorability | 50～70 |

### 2. セクション設計

探索曲は4～6セクション程度が扱いやすいです。

```text
Intro
Ambient
MelodyA
MelodyB
Variation
```

各セクションの長さは次の例です。

```text
Intro      4小節
Ambient    8小節
MelodyA    16小節
MelodyB    16小節
Variation  8小節
```

K-Music-Graphでは、各セクションに次の属性を持たせます。

```typescript
interface SectionConfig {
  id: string;
  bars: number;
  tension: number;
  loopPoint: boolean;
  layerIds: string[];
  nextProbabilities: Record<string, number>;
}
```

## 探索BGMの設計基準

探索BGMは、名曲としての印象だけではなく、30分～1時間再生しても疲れないループ性と世界観を優先します。

### 目標値とループ時間

探索曲の目標値:

| 項目 | 推奨値 |
|---|---:|
| Energy | 10～40 |
| Tension | 10～30 |
| Complexity | 20～50 |
| Memorability | 50～70 |

ループ時間は90～180秒、理想は約120秒です。30秒以下のループは避けます。

### セクション構成

```text
最小構成
Ambient - MelodyA - MelodyB

推奨構成
Intro - Ambient - MelodyA - MelodyB - Variation

上級構成
Intro - Ambient - MelodyA - MelodyB - Sparse - Adventure - Scenic
```

`90 BPM、4/4`の推奨構成は約52小節、約140秒です。

### モチーフと音域

- モチーフは4～6音を推奨
- 主旋律は原則1オクターブ以内
- 推奨音域はC4～C5
- 2オクターブ以上の跳躍、高速フレーズ、15音以上のモチーフは避ける

良い例:

```text
A C D F
```

### コード進行

探索では安定した進行を優先します。

```text
I - V - vi - IV
D - A - Bm - G

または
I - iii - IV - V
```

### 遷移とバリエーション

Section遷移は16小節ごとを推奨し、4小節ごとの頻繁な切り替えは避けます。

バリエーションは最低3、推奨5～7種類です。

| Variation | 再生比率例 |
|---|---:|
| Ambient | 20% |
| Main | 40% |
| High | 15% |
| Sparse | 10% |
| Adventure | 10% |
| Scenic | 5% |

同じSectionの連続再生は禁止し、直近2Sectionを履歴に保持します。

```json
{
  "excludeCurrent": true,
  "cooldownHistory": 2
}
```

探索ではレイヤーを増やしすぎず、通常は3～6レイヤーを推奨します。

```text
Pad
Piano
Flute
Strings
Bell
```

### Section Energy基準

| Section | Energy |
|---|---:|
| Ambient | 10 |
| Main | 30 |
| High | 40 |
| Sparse | 5 |
| Adventure | 60 |
| Scenic | 20 |

隣接Section間のEnergy差は±30以内を推奨します。

### 採点基準

```text
LoopScore        30%
VariationScore   25%
ThemeScore       20%
LongPlayScore    25%
```

計算式:

```text
ExplorationScore =
LoopScore * 0.30 +
VariationScore * 0.25 +
ThemeScore * 0.20 +
LongPlayScore * 0.25
```

### 3. コード進行

探索曲はシンプルな進行を全セクション共通にすると、セクション間の遷移がしやすくなります。

草原フィールドでは、次の進行を基本ループとして使用します。

```text
| D | A | Bm | G |
```

機能的には `I - V - vi - IV` です。明るさ、冒険感、長時間ループ時の疲労の少なさのバランスがよく、セクション間でも和声上の不自然さを抑えられます。

楽器編成は、各セクションの役割に応じてレイヤーを分けます。

#### Ambient（8小節）

楽器:

```text
Pad
Soft Strings
Piano
```

配置:

```text
Pad     : コード保持
Strings : 長音
Piano   : アルペジオ
```

例:

```text
D  - A  - Bm - G
Pad     -----------------
Piano   D-F#-A  A-C#-E  B-D-F#  G-B-D
```

#### MelodyA（16小節）

楽器:

```text
Flute
Piano
Strings
```

主旋律の例:

```text
F# A B A
F# E D
```

4小節モチーフを基本に、16小節では次の展開が扱いやすいです。

```text
A
A'
B
A''
```

`AA'BA` より明確にする場合は、モチーフの反復、音高、終止形を別ノードへ分離します。

#### MelodyB（16小節）

楽器:

```text
Oboe
Strings
Bell
```

MelodyAとの差別化:

```text
MelodyAより1オクターブ上で再提示
リズムを変える
最後の2拍だけ別の終止へ変える
Bellを装飾として重ねる
```

#### Variation（8小節）

楽器:

```text
Bell
Harp
Choir Pad
```

Variationでは主旋律を外し、探索中の休憩ポイントとして扱います。

```text
主旋律なし
アルペジオと装飾音中心
Choir Padで空間を広げる
次のAmbientまたはMelodyAへ戻る
```

ミキサーレイヤー構造:

```text
Ambient Layer
├─ Pad
├─ Strings
└─ Piano

Melody Layer
├─ Flute
└─ Oboe

Color Layer
├─ Bell
├─ Harp
└─ Choir Pad

Output
```

### 4. Ambient作成

最初に主旋律を作らず、背景レイヤーを作ります。

```text
Pad
  ↓
Strings
  ↓
Soft Piano
```

目的:

```text
世界観を作る
音の余白を確保する
イントロからメロディへ自然に移行する
```

### 5. MelodyA作成

プレイヤーが覚えられる短いモチーフを作ります。

例:

```text
タン ターン タタタン
```

長すぎないことが重要です。

```text
4小節程度
```

メロディは単独で作るのではなく、`Motif → Phrase → Variation` と展開できるようモチーフとして保持します。

### 6. MelodyB作成

MelodyAを変形して作ります。

```text
音程を変える
リズムを変える
楽器を変える
```

MelodyBは完全に別の旋律へ変えず、MelodyAとの関連性を残すことで、草原のテーマを記憶しやすくします。

### 7. Variation作成

長時間ループしても飽きないよう、装飾用のセクションを用意します。

例:

```text
ベル
フルート
ハープ
追加のカウンターメロディ
```

Variationは主旋律を置き換えるセクションではなく、必要に応じて混ぜ替えられるレイヤーとして扱うと、ループ回数が増えても自然です。

### 8. 探索曲の遷移設定

探索曲では、セクションを循環させて長時間聴かせます。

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

確率的な遷移を使う場合は、次のように設定します。

```typescript
const explorationTransitions: Record<string, Record<string, number>> = {
  Ambient: { Ambient: 20, MelodyA: 60, MelodyB: 20 },
  MelodyA: { MelodyA: 30, MelodyB: 50, Variation: 20 },
  MelodyB: { MelodyA: 20, MelodyB: 30, Variation: 50 },
  Variation: { Ambient: 60, MelodyA: 40, MelodyB: 0 }
};
```

ループポイントと遷移ポイントを分けることで、バンドル済み楽曲の再生だけでなく、セクション単位のリアルタイム再生にも対応できます。

### 探索BGM向けバリエーション具体案

探索BGMでは「曲の数を増やす」のではなく、基本曲、バリエーション、レイヤー変化、ランダム装飾を組み合わせて長時間聴ける構成にします。

共通モチーフ:

```text
Key: D Major
Tempo: 90 BPM
F# A B A
A F# E D
```

| Variation | 長さ | 楽器 | 再生内容 | Energy |
|---|---:|---|---|---:|
| Calm | 8小節 | Pad、Piano | 主旋律なし。静かで広い安心感 | 10 |
| MainMelody | 16小節 | Pad、Piano、Flute | `F# A B A`を中心に再生 | 30 |
| HighMelody | 16小節 | Pad、Piano、Oboe、Strings | MainMelodyを+12半音で発展 | 45 |
| Sparse | 8小節 | Pad、Bell | `F#`と`B`など断片のみ | 5 |
| Harp | 8小節 | Pad、Harp、Choir | 主旋律なし。アルペジオ中心 | 15 |
| Adventure | 16小節 | Pad、Strings、Flute、Percussion | 8分刻み。発見時や移動速度増加時に使用 | 60 |
| Scenic | 8小節 | Choir、Bell、Strings | コードのみ。絶景ポイントで優先再生 | 20 |
| AmbientRandom | 8小節 | Wind、Bird、Bell | 主旋律なし。短い環境装飾を確率再生 | 0 |

各バリエーションは新しい曲として作らず、共通コード進行 `| D | A | Bm | G |` とモチーフを共有します。

#### バリエーション選択ノード

```json
{
  "variationSelector": {
    "input": [
      "tension",
      "timeInArea",
      "playerSpeed",
      "landmark",
      "dayNight"
    ],
    "output": "weightedSection",
    "sync": "SectionEnd"
  }
}
```

```json
{
  "sections": {
    "Calm": { "bars": 8, "energy": 10, "tension": 10, "rarity": 20 },
    "MainMelody": { "bars": 16, "energy": 30, "tension": 20, "rarity": 50 },
    "HighMelody": { "bars": 16, "energy": 45, "tension": 35, "rarity": 30 },
    "Sparse": { "bars": 8, "energy": 5, "tension": 5, "rarity": 25 },
    "Harp": { "bars": 8, "energy": 15, "tension": 10, "rarity": 20 },
    "Adventure": { "bars": 16, "energy": 60, "tension": 45, "rarity": 40 },
    "Scenic": { "bars": 8, "energy": 20, "tension": 5, "rarity": 5 },
    "AmbientRandom": { "bars": 8, "energy": 0, "tension": 0, "rarity": 15 }
  }
}
```

ノード構成:

```text
GameState
  ↓
ConditionNode
  ├─► Scenic
  ├─► Adventure
  ├─► MainMelody
  └─► Calm
  ↓
WeightedRandomNode
  ↓
Mixer
  ↓
Output
```

#### 通常探索時の遷移確率

通常探索では`Danger < 30`を基準にします。

```json
{
  "MainMelody": [
    { "target": "MainMelody", "weight": 30 },
    { "target": "HighMelody", "weight": 20 },
    { "target": "Sparse", "weight": 15 },
    { "target": "Harp", "weight": 10 },
    { "target": "Calm", "weight": 25 }
  ],
  "Calm": [
    { "target": "Calm", "weight": 20 },
    { "target": "MainMelody", "weight": 50 },
    { "target": "HighMelody", "weight": 15 },
    { "target": "Sparse", "weight": 10 },
    { "target": "Harp", "weight": 5 }
  ]
}
```

再生条件と補正:

| 条件 | 再生ルール | 遷移補正 |
|---|---|---|
| 通常探索、Danger < 30 | Calm、MainMelody、HighMelody、Sparse、Harpを選択 | 上記の通常確率 |
| TimeInArea > 180秒 | 同じ場所で反復感を減らす | Sparse +20%、Harp +15% |
| PlayerSpeed > 5.0 | Adventureを優先候補にする | Adventure 40%、MainMelody 40%、HighMelody 20% |
| Landmark == true | Scenicを優先 | Scenic 100%、1回再生後MainMelodyへ戻る |
| DayNight == Night | 夜間は静かなバリエーションへ寄せる | Calm +10%、Sparse +15%、Adventure -20% |
| 各Section終了時 | 環境装飾を追加再生 | AmbientRandomを15%で発火 |

ランダム環境演出:

```text
BirdA
BirdB
Wind
Bell
```

これらは15%以内の低確率で発火させ、主旋律やコード進行はそのまま維持します。

#### バリエーション選択アルゴリズム

優先条件を最初に判定し、該当しない場合はWeightedRandomNodeで選択します。

```typescript
interface ExplorationVariationContext {
  danger: number;
  timeInAreaSeconds: number;
  playerSpeed: number;
  landmark: boolean;
  dayNight: "Day" | "Night";
  sectionEnd: boolean;
}

function selectExplorationVariation(
  context: ExplorationVariationContext
): "Calm" | "MainMelody" | "HighMelody" | "Sparse" | "Harp" | "Adventure" | "Scenic" | "AmbientRandom" {
  if (context.landmark) return "Scenic";
  if (context.danger >= 30) return "MainMelody";
  if (context.playerSpeed > 5.0) return "Adventure";
  if (context.timeInAreaSeconds > 180) {
    return weightedSelect([
      { id: "Sparse", weight: 35 },
      { id: "Harp", weight: 25 },
      { id: "Calm", weight: 20 },
      { id: "MainMelody", weight: 20 }
    ]);
  }
  if (context.dayNight === "Night") {
    return weightedSelect([
      { id: "Calm", weight: 35 },
      { id: "Sparse", weight: 30 },
      { id: "Harp", weight: 20 },
      { id: "MainMelody", weight: 15 }
    ]);
  }
  return weightedSelect([
    { id: "Calm", weight: 20 },
    { id: "MainMelody", weight: 50 },
    { id: "HighMelody", weight: 15 },
    { id: "Sparse", weight: 10 },
    { id: "Harp", weight: 5 }
  ]);
}

function weightedSelect<T extends string>(
  choices: Array<{ id: T; weight: number }>
): T {
  const total = choices.reduce((sum, choice) => sum + choice.weight, 0);
  let value = Math.random() * total;
  for (const choice of choices) {
    value -= choice.weight;
    if (value < 0) return choice.id;
  }
  return choices[choices.length - 1].id;
}
```

クールダウン、エネルギー差、直前Sectionの連続再生を同じ選択処理へ統合します。

```text
通常候補を作る
  ↓ 候補0件
クールダウンを無視
  ↓ 候補0件
クールダウン中でもペナルティだけを適用
  ↓ 候補0件
全候補を許可
  ↓
リピートペナルティを適用
  ↓
WeightedRandomで選択
```

段階的フォールバックの定義:

```text
Level 1: 直前Sectionだけ除外し、通常候補を選択
Level 2: クールダウンを無視する
Level 3: クールダウン中でもweight *= 0.2
Level 4: 全候補を許可し、リピートペナルティだけ適用
```

擬似コード:

```cpp
struct SectionInfo {
    SectionId id;
    int weight;
    int energy;
    int cooldownBars;
    int cooldownRemaining;
};

SectionId SelectNextSection() {
    CandidateList candidates = BuildCandidates(
        CurrentGameState(),
        TransitionWeights(CurrentSection));

    ApplyCurrentSectionRule(candidates);
    ApplyCooldownRule(candidates);
    ApplyEnergyRule(candidates);

    if (candidates.empty()) {
        candidates = FallbackIgnoreCooldown();
    }

    if (candidates.empty()) {
        candidates = FallbackPenaltyOnly();
    }

    if (candidates.empty()) {
        candidates = AllowAllSections();
    }

    ApplyRepeatPenalty(candidates);
    return WeightedRandom(candidates);
}

void ApplyCurrentSectionRule(CandidateList& list) {
    list.remove_if([&](const SectionInfo& section) {
        return section.id == CurrentSection;
    });
}

void ApplyCooldownRule(CandidateList& list) {
    list.remove_if([&](const SectionInfo& section) {
        return section.cooldownRemaining > 0;
    });
}

void ApplyEnergyRule(CandidateList& list) {
    const int currentEnergy = CurrentSection.energy;
    list.remove_if([&](const SectionInfo& section) {
        return abs(section.energy - currentEnergy) > 30;
    });
}

CandidateList FallbackIgnoreCooldown() {
    CandidateList candidates =
        BuildCandidates(CurrentGameState(), TransitionWeights(CurrentSection));

    ApplyCurrentSectionRule(candidates);
    ApplyEnergyRule(candidates);
    return candidates;
}

CandidateList FallbackPenaltyOnly() {
    CandidateList candidates =
        AllowAllSections();

    for (auto& section : candidates) {
        if (section.cooldownRemaining > 0) {
            section.weight *= 0.2f;
        }
    }
    return candidates;
}

void ApplyRepeatPenalty(CandidateList& list) {
    for (auto& section : list) {
        int repeatCount = History.Count(section.id);
        section.weight *= pow(0.5f, repeatCount);
    }
}
```

履歴の例:

```text
履歴: Main, High, Main
MainのrepeatCount = 2
Main.weight = 50 * 0.5 * 0.5 = 12.5
```

候補が直前Sectionしか残らない場合、`excludeCurrentSection`をLevel 1で解除します。候補がすべてクールダウン中の場合、Level 2でクールダウン判定を無視します。それでも候補がない場合、Level 3のペナルティ候補を作り、同じSectionが連続するリスクを抑えつつ最終的に全許可へフォールバックします。

## ダンジョンBGMの作成手順

探索曲と考え方が少し違い、ダンジョンでは旋律より環境、低音、緊張感を優先します。

### 1. 感情設計

例:

```text
古代遺跡
暗い
不安
敵が近い
```

ダンジョンでは緊張度を高めに設定します。

```text
緊張度: 60/100
```

必要に応じて、プレイヤーの距離や敵の数を緊張度へ反映します。

```typescript
interface DungeonMusicIntent {
  scene: "Dungeon";
  environment: "AncientRuins";
  tempo: 70;
  mood: "Dark";
  tension: 60;
  enemyNear: true;
  environmentAmbience: true;
}
```

### 2. テンポ

探索曲より遅いテンポを使います。

```text
60～80 BPM
```

テンポを変えすぎず、低音の刻み、効果音、リバーブの変化で緊張感を調整します。

### 3. セクション

ダンジョンでは次のセクション構成を使います。

```text
Intro
Drone
TensionA
TensionB
Mystery
```

各セクションは、曲全体として聴かせるより、比較的短いループとして切り替え可能にするのが基本です。

### 4. Drone作成

まず低音レイヤーを作ります。

```text
低いストリングス
シンセ
リバーブ
```

主旋律がなくても構いません。安定した低音がダンジョンの空間を支えます。

```text
Drone
  ↓
低音レイヤーのみ
```

### 5. 効果音追加

ダンジョンでは音楽より環境音が重要になる場合があります。

```text
風
水滴
金属音
低いノイズ
遠い足音
```

環境音は無限ループの音楽素材として使うだけでなく、ランダム再生ノードへ渡すことで反復を目立たせません。

### 6. Tension作成

緊張感を上げるセクションです。

```text
低音パーカッション
短い刻み
不協和音
同期する反復モチーフ
```

敵が近づく、警戒状態になる、プレイヤーが迷うなど、ゲーム状態に応じてレイヤーを追加します。

例:

```text
Tension 60: Drone + Low Percussion
Tension 80: Drone + Low Percussion + Dissonance
Tension 100: Drone + Rhythm + Dissonance + Alarm
```

### 7. Mystery作成

プレイヤーを飽きさせないための変化セクションです。

例:

```text
ベル
逆再生
高音ストリングス
ランダムな水滴
```

MysteryはMystery専用の旋律を持つより、環境音や空間処理を重ねるだけでも効果があります。

## ダンジョン遷移例

```text
Drone
  │
  ├─50%→TensionA
  ├─30%→Mystery
  └─20%→Drone

TensionA
  ↓
Drone

TensionB
  ↓
Drone

Mystery
  ↓
Drone
```

ダンジョンでは緊張セクションから低緊張セクションへ戻るパターンがあり、探索曲より変化幅を確保しやすい構成です。

### ダンジョンセクションの具体設定

古代遺跡では、静寂と不安が続くことを前提に、長さと遷移条件を次のように決めます。

| Section | 長さ | 主な内容 | 遷移条件 |
|---|---:|---|---|
| Drone | 16小節（約50秒） | 低音パッド、低ストリング、風ノイズ | 50% TensionA、20% TensionB、10% Mystery、20% Drone |
| TensionA | 8小節（約25秒） | 低音パーカッション、不協和ストリング | 終了後100% Drone |
| TensionB | 8小節（約25秒） | 低い打撃音、金属音 | 終了後100% Drone |
| Mystery | 4小節（約12秒） | ベル、逆再生、高音ストリング | 終了後100% Drone |

```text
Drone
  ├─ 50% → TensionA
  ├─ 20% → TensionB
  ├─ 10% → Mystery
  └─ 20% → Drone

TensionA  ─100%→ Drone
TensionB  ─100%→ Drone
Mystery   ─100%→ Drone
```

遷移確率は固定ではなく、ゲーム状態を優先して選択することもできます。

```typescript
interface DungeonTransitionContext {
  tension: number;
  enemyCount: number;
  enemyNearby: boolean;
  playerAtCheckpoint: boolean;
}

function selectNextDungeonSection(
  current: "Drone" | "TensionA" | "TensionB" | "Mystery",
  context: DungeonTransitionContext
): "Drone" | "TensionA" | "TensionB" | "Mystery" {
  if (current !== "Drone") return "Drone";
  if (context.enemyNearby || context.tension >= 80) return "TensionA";
  if (context.enemyCount >= 3) return "TensionB";
  if (context.playerAtCheckpoint) return "Mystery";
  return "Drone";
}
```

## K-Music-Graph向けの理想構成

ゲーム向けでは曲単位ではなく、StateとSectionの階層で管理します。

```text
State
  ├─ Exploration
  ├─ Dungeon
  ├─ Alert
  ├─ Battle
  └─ Boss
```

各Stateの中にSectionを配置します。

```text
Exploration
  ├─ Intro
  ├─ Ambient
  ├─ MelodyA
  ├─ MelodyB
  └─ Variation

Dungeon
  ├─ Intro
  ├─ Drone
  ├─ TensionA
  ├─ TensionB
  └─ Mystery
```

各Sectionには次の情報を持たせます。

```text
長さ（Bar）
遷移確率
緊張度
レイヤー構成
ループ開始位置
ループ終了位置
```

型例:

```typescript
interface AdaptiveMusicSection {
  id: string;
  bars: number;
  tension: number;
  loopStartBar: number;
  loopEndBar: number;
  layers: string[];
  transitions: Record<string, number>;
}

interface AdaptiveMusicState {
  id: "Exploration" | "Dungeon" | "Alert" | "Battle" | "Boss";
  sections: AdaptiveMusicSection[];
}
```

## 推奨ノード構成

探索とダンジョンを同じグラフで扱う場合は、次の構成が分かりやすいです。

```text
Game Experience
  ↓
State Selector
  ├─ Exploration
  └─ Dungeon
  ↓
Music Intent
  ↓
Section Selector
  ├─ Transition Probability
  ├─ Loop Point
  └─ Tension
  ↓
Layer Mixer
  ├─ Pad / Strings
  ├─ Melody / Variation
  ├─ Drone / Low Percussion
  └─ Ambient / Effects
  ↓
Humanize
  ↓
Audio / Timeline
```

実装上は、StateとSectionを分離し、Sectionごとにレイヤー構成と遷移確率を保持します。これにより、単なる「曲」ではなく、FFやゼルダ、モンハンなどのAdaptive Musicに近い動的音楽システムを構築できます。

## 探索からダンジョンへの自然な遷移

曲を完全に切り替えるのではなく、共通レイヤーを残しながら探索の空気からダンジョンの緊張へ移します。

```text
Exploration
  ↓
Dungeon_Entry
  ↓
Dungeon
```

`Dungeon_Entry` は8小節を持つ遷移専用Stateです。探索側とダンジョン側のレイヤーを混ぜて切り替え、不自然なテンポジャンプや和声ジャンプを避けます。

### 遷移区間の設定

```text
探索
Pad
Strings
Flute
Piano

↓

Dungeon_Entry（8小節）
Pad
Strings
Flute -6dB
Dungeon Drone +3dB

↓

ダンジョン
Drone
Low Strings
Noise
```

コード進行は遷移区間でも探索と同じ `| D | A | Bm | G |` を維持し、ダンジョン側へ入った後にDroneを主軸へ変更します。

```text
EnterDungeon
Flute      1小節フェードアウト
Bell       1小節フェードアウト
Drone      2小節フェードイン
Noise      3小節フェードイン
LowString  2小節フェードイン
```

### グラフ構成

```text
Exploration State
├─ Ambient
├─ MelodyA
└─ MelodyB
      │
      │ EnterDungeon
      ▼
DungeonEntry Section
      │
      │ SectionEnd
      ▼
Dungeon State
├─ Drone
├─ TensionA
├─ TensionB
└─ Mystery
```

K-Music-Graphでは、State遷移とは別にレイヤー遷移ノードを持たせます。

```text
[Exploration State]
  │
  ▼
[EnterDungeon Condition]
  │
  ├─ State: Exploration → Dungeon_Entry
  ├─ Tension Target: 20 → 60
  └─ Tempo Target: 90 → 70
  │
  ▼
[DungeonEntry Section 8 Bars]
  │
  ├─ [Flute] FadeOut 2s
  ├─ [Bell] FadeOut 2s
  ├─ [Drone] FadeIn 4s
  ├─ [Noise] FadeIn 4s
  └─ [Low Strings] FadeIn 4s
  │
  ▼
[Section Complete]
  │
  ▼
[Dungeon State]
  ├─ Drone
  ├─ TensionA
  ├─ TensionB
  └─ Mystery
```

### K-Music-Graph実装ノード

```typescript
interface StateTransitionNode {
  type: "StateTransition";
  fromState: "Exploration" | "Dungeon";
  trigger: "EnterDungeon" | "LeaveDungeon";
  targetSection: "Dungeon_Entry";
  fadeDurationSeconds: number;
  tensionTarget: number;
  tempoTarget: number;
}

interface LayerFadeNode {
  type: "LayerFade";
  layerId: string;
  fromGainDb: number;
  toGainDb: number;
  fadeBars: number;
  curve: "Linear" | "EqualPower" | "Sine";
}

interface DungeonEntryConfig {
  bars: 8;
  harmony: ["D", "A", "Bm", "G"];
  targetState: "Dungeon";
  fades: LayerFadeNode[];
}

const dungeonEntry: DungeonEntryConfig = {
  bars: 8,
  harmony: ["D", "A", "Bm", "G"],
  targetState: "Dungeon",
  fades: [
    { type: "LayerFade", layerId: "Flute", fromGainDb: 0, toGainDb: -12, fadeBars: 1, curve: "Sine" },
    { type: "LayerFade", layerId: "Bell", fromGainDb: 0, toGainDb: -12, fadeBars: 1, curve: "Sine" },
    { type: "LayerFade", layerId: "Drone", fromGainDb: -24, toGainDb: 3, fadeBars: 2, curve: "EqualPower" },
    { type: "LayerFade", layerId: "Noise", fromGainDb: -24, toGainDb: 0, fadeBars: 3, curve: "EqualPower" },
    { type: "LayerFade", layerId: "LowStrings", fromGainDb: -24, toGainDb: 3, fadeBars: 2, curve: "EqualPower" }
  ]
};
```

遷移完了後は、ダンジョン側の`Section Selector`へ制御を渡します。探索レイヤーは完全停止ではなく、必要な共通レイヤーだけを残すことで、別曲へ切り替えたような印象を抑えられます。

## MIDIフレーズ定義（拍位置・音価・ベロシティ）

共通設定は `PPQ=480、4/4、Key=D Major`です。

| 音価 | Tick |
|---|---:|
| Whole | 1920 |
| Half | 960 |
| Quarter | 480 |
| Eighth | 240 |
| Sixteenth | 120 |

拍位置は `Bar:Beat:Tick` と表記し、1拍は480 Tick、1小節は1920 Tickです。例: `1:1:000`、`1:3:000`、`1:5:000`。

### Ambient - Piano Arpeggio（8小節）

#### Bar1（D）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 1:1:000 | D4 | 240 | 70 |
| 1:1:240 | F#4 | 240 | 65 |
| 1:2:000 | A4 | 240 | 75 |
| 1:2:240 | D5 | 240 | 80 |
| 1:3:000 | A4 | 240 | 75 |
| 1:3:240 | F#4 | 240 | 70 |
| 1:4:000 | D4 | 240 | 68 |
| 1:4:240 | A3 | 240 | 62 |

#### Bar2（A）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 2:1:000 | A3 | 240 | 70 |
| 2:1:240 | E4 | 240 | 65 |
| 2:2:000 | A4 | 240 | 75 |
| 2:2:240 | C#5 | 240 | 80 |
| 2:3:000 | A4 | 240 | 75 |
| 2:3:240 | E4 | 240 | 70 |
| 2:4:000 | C#4 | 240 | 68 |
| 2:4:240 | A3 | 240 | 62 |

Bar3はBm、Bar4はGとして、Bar1～4のアルペジオパターンをBar5～8へ反復します。

### MelodyA - Flute（16小節）

#### Phrase A（Bar1～3）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 1:1:000 | F#4 | 960 | 90 |
| 1:3:000 | A4 | 480 | 95 |
| 1:4:000 | B4 | 480 | 100 |
| 2:1:000 | A4 | 960 | 92 |
| 2:3:000 | F#4 | 480 | 85 |
| 2:4:000 | E4 | 480 | 82 |
| 3:1:000 | D4 | 1920 | 88 |

#### Phrase A'（Bar4）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 4:1:000 | F#4 | 480 | 92 |
| 4:2:000 | A4 | 480 | 95 |
| 4:3:000 | B4 | 480 | 98 |
| 4:4:000 | D5 | 480 | 105 |

#### Phrase B（Bar5～6）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 5:1:000 | D5 | 960 | 100 |
| 5:3:000 | C#5 | 480 | 96 |
| 5:4:000 | B4 | 480 | 92 |
| 6:1:000 | A4 | 960 | 92 |
| 6:3:000 | F#4 | 480 | 86 |
| 6:4:000 | E4 | 480 | 82 |

Bar7～8をA/A'派生で埋め、Bar1～8をBar9～16へ反復します。

### MelodyB - Oboe（16小節）

#### Bar1～2

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 1:1:000 | A4 | 480 | 92 |
| 1:2:000 | B4 | 480 | 97 |
| 1:3:000 | D5 | 960 | 105 |
| 2:1:000 | C#5 | 480 | 95 |
| 2:2:000 | B4 | 480 | 90 |
| 2:3:000 | A4 | 960 | 88 |

Bar3はF#4を長く保持し、Bar4はD5へ発展終止します。残りの12小節はこの展開とリズム変形を反復します。

### Variation - Bell（8小節）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 1:1:000 | D5 | 960 | 88 |
| 3:1:000 | A5 | 960 | 90 |
| 5:1:000 | F#5 | 960 | 85 |
| 7:1:000 | B5 | 1920 | 92 |

### Dungeon - Low Strings（16小節）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 1:1:000 | D2 | 7680 | 60 |
| 5:1:000 | D2 | 7680 | 58 |
| 9:1:000 | A1 | 7680 | 65 |
| 13:1:000 | D2 | 7680 | 60 |

各4小節分を保持し、4 × 1920 = 7680 Tickになります。

### TensionA - Low Percussion（8小節）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| x:1:000 | D1 | 480 | 95 |
| x:3:000 | D1 | 480 | 100 |

`x`は1～8の各小節を表します。

### Mystery - Bell（4小節）

| Position | Note | LengthTicks | Velocity |
|---|---|---:|---:|
| 1:1:000 | D5 | 960 | 65 |
| 2:3:000 | F5 | 960 | 70 |
| 3:2:000 | Ab5 | 960 | 75 |
| 4:1:000 | D5 | 1920 | 60 |

## 統合ノード設定JSON

```json
{
  "version": 1,
  "engine": {
    "ppq": 480,
    "timeSignature": "4/4",
    "key": "D",
    "rootPitch": "D"
  },
  "selectionRules": {
    "excludeCurrentSection": true,
    "cooldownHistory": 2,
    "repeatPenalty": 0.5,
    "maxEnergyDelta": 30,
    "penaltyWeightMultiplier": 0.2,
    "fallbackPolicy": [
      "ignoreCooldown",
      "applyPenaltyOnly",
      "allowAll"
    ]
  },
  "variationSections": {
    "Calm": {
      "energy": 10,
      "rarity": 20,
      "cooldownBars": 16
    },
    "MainMelody": {
      "energy": 30,
      "rarity": 50,
      "cooldownBars": 8
    },
    "HighMelody": {
      "energy": 50,
      "rarity": 10,
      "cooldownBars": 8
    },
    "Sparse": {
      "energy": 5,
      "rarity": 15,
      "cooldownBars": 16
    },
    "Harp": {
      "energy": 15,
      "rarity": 40,
      "cooldownBars": 32
    },
    "Adventure": {
      "energy": 60,
      "rarity": 20,
      "cooldownBars": 16
    },
    "Scenic": {
      "energy": 25,
      "rarity": 80,
      "cooldownBars": 64
    }
  },
  "graphs": {
    "Exploration": {
      "entrySection": "Ambient",
      "tempo": 90,
      "sections": {
        "Ambient": {
          "bars": 8,
          "loopCount": 2,
          "energy": 15,
          "tension": 10,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "Pad", "program": "WarmPad", "gainDb": 0 },
            { "id": "SoftStrings", "program": "SoftStrings", "gainDb": -2 },
            { "id": "PianoArp", "program": "Piano", "gainDb": -3 }
          ],
          "transitions": [
            { "target": "MelodyA", "weight": 60 },
            { "target": "MelodyB", "weight": 30 },
            { "target": "Ambient", "weight": 10 }
          ]
        },
        "MelodyA": {
          "bars": 16,
          "loopCount": 1,
          "energy": 30,
          "tension": 20,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "Pad", "program": "WarmPad", "gainDb": 0 },
            { "id": "Strings", "program": "Strings", "gainDb": -2 },
            { "id": "Piano", "program": "Piano", "gainDb": -3 },
            { "id": "Flute", "program": "Flute", "gainDb": 0 }
          ],
          "transitions": [
            { "target": "MelodyB", "weight": 50 },
            { "target": "Variation", "weight": 30 },
            { "target": "Ambient", "weight": 20 }
          ]
        },
        "MelodyB": {
          "bars": 16,
          "loopCount": 1,
          "energy": 35,
          "tension": 25,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "Pad", "program": "WarmPad", "gainDb": 0 },
            { "id": "Strings", "program": "Strings", "gainDb": -2 },
            { "id": "Oboe", "program": "Oboe", "gainDb": 0 },
            { "id": "Bell", "program": "Bell", "gainDb": -4 }
          ],
          "transitions": [
            { "target": "MelodyA", "weight": 50 },
            { "target": "Variation", "weight": 30 },
            { "target": "Ambient", "weight": 20 }
          ]
        },
        "Variation": {
          "bars": 8,
          "loopCount": 0,
          "energy": 20,
          "tension": 10,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "Harp", "program": "Harp", "gainDb": -2 },
            { "id": "Bell", "program": "Bell", "gainDb": -3 },
            { "id": "ChoirPad", "program": "ChoirPad", "gainDb": -4 }
          ],
          "transitions": [
            { "target": "Ambient", "weight": 100 }
          ]
        },
        "DungeonEntry": {
          "bars": 8,
          "loopCount": 0,
          "energy": 25,
          "tension": 45,
          "entrySync": "SectionEnd",
          "exitSync": "SectionEnd",
          "crossFadeBars": 2,
          "layers": [
            { "id": "Pad", "program": "WarmPad", "gainDb": -3 },
            { "id": "Strings", "program": "Strings", "gainDb": -4 },
            { "id": "Flute", "program": "Flute", "gainDb": 0 },
            { "id": "Drone", "program": "LowPad", "gainDb": -2 },
            { "id": "LowStrings", "program": "LowStrings", "gainDb": -2 },
            { "id": "Noise", "program": "WindNoise", "gainDb": -8 }
          ],
          "transitions": [
            { "target": "Drone", "weight": 100 }
          ]
        }
      }
    },
    "Dungeon": {
      "entrySection": "Drone",
      "tempo": 70,
      "sections": {
        "Drone": {
          "bars": 16,
          "loopCount": -1,
          "energy": 30,
          "tension": 60,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "LowPad", "program": "LowPad", "gainDb": 0 },
            { "id": "LowStrings", "program": "LowStrings", "gainDb": -2 },
            { "id": "WindNoise", "program": "WindNoise", "gainDb": -8 }
          ],
          "transitions": [
            { "target": "TensionA", "weight": 50 },
            { "target": "TensionB", "weight": 20 },
            { "target": "Mystery", "weight": 10 },
            { "target": "Drone", "weight": 20 }
          ]
        },
        "TensionA": {
          "bars": 8,
          "loopCount": 0,
          "energy": 55,
          "tension": 80,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "LowPad", "program": "LowPad", "gainDb": -2 },
            { "id": "Percussion", "program": "Taiko", "gainDb": 0 },
            { "id": "DissonanceStrings", "program": "LowStrings", "gainDb": -3 }
          ],
          "transitions": [
            { "target": "Drone", "weight": 100 }
          ]
        },
        "TensionB": {
          "bars": 8,
          "loopCount": 0,
          "energy": 60,
          "tension": 90,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "LowHit", "program": "Timpani", "gainDb": 0 },
            { "id": "MetalNoise", "program": "MetalImpact", "gainDb": -4 }
          ],
          "transitions": [
            { "target": "Drone", "weight": 100 }
          ]
        },
        "Mystery": {
          "bars": 4,
          "loopCount": 0,
          "energy": 40,
          "tension": 70,
          "entrySync": "SectionStart",
          "exitSync": "SectionEnd",
          "crossFadeBars": 0,
          "layers": [
            { "id": "ReversePad", "program": "ReversePad", "gainDb": -4 },
            { "id": "HighStrings", "program": "HighStrings", "gainDb": -3 },
            { "id": "Bell", "program": "Bell", "gainDb": 0 }
          ],
          "transitions": [
            { "target": "Drone", "weight": 100 }
          ]
        }
      }
    }
  },
  "stateTransitions": [
    {
      "event": "EnterDungeon",
      "fromGraph": "Exploration",
      "viaSection": "DungeonEntry",
      "toGraph": "Dungeon",
      "toSection": "Drone",
      "sync": "SectionEnd",
      "crossFadeBars": 2,
      "tempoRamp": {
        "from": 90,
        "to": 70,
        "durationBars": 3
      }
    },
    {
      "event": "DungeonEntryComplete",
      "fromGraph": "Exploration",
      "fromSection": "DungeonEntry",
      "targetGraph": "Dungeon",
      "targetSection": "Drone",
      "sync": "SectionEnd",
      "crossFadeBars": 0
    }
  ],
  "layerFades": [
    {
      "name": "Flute",
      "fromGraph": "Exploration",
      "fadeOutBars": 1,
      "curve": "Sine",
      "startSync": "SectionEnd"
    },
    {
      "name": "Bell",
      "fromGraph": "Exploration",
      "fadeOutBars": 1,
      "curve": "Sine",
      "startSync": "SectionEnd"
    },
    {
      "name": "Drone",
      "targetGraph": "Exploration",
      "fadeInBars": 2,
      "curve": "EqualPower",
      "startSync": "SectionEnd"
    },
    {
      "name": "LowStrings",
      "targetGraph": "Exploration",
      "fadeInBars": 2,
      "curve": "EqualPower",
      "startSync": "SectionEnd"
    },
    {
      "name": "Noise",
      "targetGraph": "Exploration",
      "fadeInBars": 3,
      "curve": "EqualPower",
      "startSync": "SectionEnd"
    }
  ]
}
```

## 小節同期とフェード設定

すべての遷移は小節グリッドで同期します。実時間ではなく小節数を持ち、現在テンポからフェード秒数を計算します。

```json
{
  "transitionSync": "SectionEnd",
  "crossFadeBars": 2,
  "entrySync": "SectionStart",
  "resolveTo": "Downbeat"
}
```

探索内の遷移はクロスフェード0小節です。Harmonyが共通なので、前Sectionと次Sectionの境界で即時切り替えます。

```json
{
  "explorationInternal": {
    "transitionSync": "SectionEnd",
    "crossFadeBars": 0
  },
  "explorationToDungeon": {
    "transitionSync": "SectionEnd",
    "targetSection": "DungeonEntry",
    "crossFadeBars": 2,
    "sourceTempo": 90,
    "targetTempo": 70,
    "tempoRampBars": 3
  }
}
```

90 BPMでは1拍が0.667秒、1小節が2.667秒です。

| 設定 | 小節数 | 90 BPM換算秒 |
|---|---:|---:|
| Fluteフェードアウト | 1 | 2.667 |
| Bellフェードアウト | 1 | 2.667 |
| Droneフェードイン | 2 | 5.333 |
| LowStringsフェードイン | 2 | 5.333 |
| Noiseフェードイン | 3 | 8.000 |
| クロスフェード | 2 | 5.333 |

### エンジン処理順

```text
EnterDungeon要求
  ↓
現在のExploration Section終了を待つ
  ↓
DungeonEntryをロードする
  ↓
SectionEndを基準に2小節クロスフェード
  ↓
3小節かけて90→70 BPMへテンポ変更
  ↓
DungeonEntryの8小節を再生
  ↓
SectionEndでDroneへ遷移
```

```json
{
  "timeline": {
    "request": "At any point in Exploration",
    "queueUntil": "CurrentSectionEnd",
    "entry": "DungeonEntry",
    "crossFade": {
      "bars": 2,
      "startSync": "SectionEnd",
      "curve": "EqualPower"
    },
    "tempoRamp": {
      "bars": 3,
      "from": 90,
      "to": 70
    },
    "exit": "DungeonEntrySectionEnd",
    "target": "Dungeon.Drone"
  }
}
```

## JSON参照・遷移条件の検証

`entrySection`、各遷移先、Graph間遷移は次の参照規則で検証します。

```text
Exploration.entrySection
  → Exploration.sections.Ambient

Exploration.sections[*].transitions[*].target
  → Exploration.sections[target]

Dungeon.entrySection
  → Dungeon.sections.Drone

Dungeon.sections[*].transitions[*].target
  → Dungeon.sections[target]

EnterDungeon
  Exploration.sections[viaSection]
  → Dungeon.sections[toSection]
```

検証済みの参照先は次のとおりです。

| 現在Section | 遷移先 |
|---|---|
| Ambient | MelodyA、MelodyB、Ambient |
| MelodyA | MelodyB、Variation、Ambient |
| MelodyB | MelodyA、Variation、Ambient |
| Variation | Ambient |
| DungeonEntry | Drone |
| Drone | TensionA、TensionB、Mystery、Drone |
| TensionA | Drone |
| TensionB | Drone |
| Mystery | Drone |

各遷移先はすべて定義済みです。探索とダンジョンの循環も正常です。

```text
Ambient → MelodyA → Variation → Ambient
Ambient → MelodyB → Variation → Ambient
Drone → TensionA → Drone
Drone → TensionB → Drone
Drone → Mystery → Drone
```

## 実装用遷移擬似コード

遷移要求は即時変更せず、`PendingTransition`としてキューします。

```cpp
struct PendingTransition {
    GraphId targetGraph;
    SectionId targetSection;
    SyncMode syncMode;
    int fadeBars;
};

std::optional<PendingTransition> pendingTransition;
```

ダンジョン侵入イベントでは、探索中のSectionに関係なく次のSection境界へ予約します。

```cpp
void OnEnterDungeon() {
    pendingTransition = PendingTransition{
        .targetGraph = ExploreGraph,
        .targetSection = DungeonEntrySection,
        .syncMode = SectionEnd,
        .fadeBars = 2
    };
}
```

毎Tick、遷移条件を判定します。

```cpp
void UpdateMusic() {
    if (pendingTransition && CanExecuteTransition(pendingTransition.value())) {
        ExecuteTransition(pendingTransition.value());
        pendingTransition.reset();
    }
}
```

同期判定:

```cpp
bool CanExecuteTransition(const PendingTransition& transition) {
    switch (transition.syncMode) {
        case Immediate:
            return true;
        case NextBar:
            return IsBarEnd();
        case SectionEnd:
            return IsSectionEnd();
        default:
            return false;
    }
}
```

遷移実行時はクロスフェード開始後、SectionをSectionEnd同期でロードします。

```cpp
void ExecuteTransition(const PendingTransition& transition) {
    StartCrossFade(
        currentGraph,
        transition.targetGraph,
        transition.fadeBars);

    LoadSection(
        transition.targetGraph,
        transition.targetSection);
}
```

クロスフェードとレイヤーフェードは小節数で管理し、実秒へ変換します。

```cpp
float GetBarDurationSeconds(int bpm) {
    return 60.0f * 4.0f / static_cast<float>(bpm);
}

void StartCrossFade(
    GraphId from,
    GraphId to,
    int fadeBars)
{
    const float duration =
        static_cast<float>(fadeBars) *
        GetBarDurationSeconds(GetCurrentTempo());

    Mixer.CrossFade(from, to, duration, EqualPowerCurve);
}

void ApplyDungeonEntryLayerFades() {
    Mixer.SetVolumeCurve(fluteTrack, 1.0f, 0.0f,
                         GetBarDurationSeconds(90) * 1,
                         SineCurve);

    Mixer.SetVolumeCurve(bellTrack, 1.0f, 0.0f,
                         GetBarDurationSeconds(90) * 1,
                         SineCurve);

    Mixer.SetVolumeCurve(droneTrack, 0.0f, 1.0f,
                         GetBarDurationSeconds(90) * 2,
                         EqualPowerCurve);

    Mixer.SetVolumeCurve(noiseTrack, 0.0f, 1.0f,
                         GetBarDurationSeconds(90) * 3,
                         EqualPowerCurve);
}
```

`DungeonEntry`終了時に、次の遷移を確定します。

```cpp
void OnSectionEnd(SectionId section) {
    if (section == DungeonEntrySection) {
        ExecuteDirectTransition(
            DungeonGraph,
            DroneSection,
            SectionEnd,
            0);
    }
}
```

推奨ノード構成:

```text
SectionNode
  ↓
StateTransitionNode
  ↓
LayerFadeNode
  ↓
Mixer
```
