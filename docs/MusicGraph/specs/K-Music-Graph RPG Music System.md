# K-Music-Graph RPG Music System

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

この文書はRPGのBGMを作曲理論ではなく、K-Music-Graph内部の実装仕様として定義します。作曲方針は[ゲームBGMの作成手順（RPG）](./ゲームBGMの作成手順（RPG）.md)を参照します。

## 目次

- [1. 概要](#1-概要)
- [2. Music State](#2-music-state)
- [3. Composition Layer](#3-composition-layer)
- [4. Section System](#4-section-system)
- [5. Transition System](#5-transition-system)
- [6. Adaptive Music](#6-adaptive-music)
- [7. Variation Node](#7-variation-node)
- [8. Melody Evaluator](#8-melody-evaluator)
- [9. Arrangement System](#9-arrangement-system)
- [10. Humanize System](#10-humanize-system)
- [11. MIDI Export](#11-midi-export)
- [12. JSON Schema](#12-json-schema)

## 1. 概要

最上位の処理は、ゲーム状態を音楽状態へ変換し、その状態に対応するTheme、Section、Transitionを選ぶ構成です。

```text
GameState
  ↓
MusicState
  Energy / Tension / Danger / Complexity
  ↓
Theme
  ↓
Section
  ↓
Transition
  ↓
Adaptive Music
  ↓
Arrangement
  ↓
Performance
  ↓
MIDI / Audio
```

### 1.1 Adaptive Music

Adaptive Musicは、単一曲ではなく複数Sectionをゲーム状態で選択・接続するシステムです。

```text
Exploration
Dungeon
Battle
Boss
Event
Ending
```

### 1.2 Theme Based Composition

Themeは作品全体で共有し、SceneごとのSectionは同じMotifを別の編曲へ展開します。

```text
HeroTheme
  ├─ Town
  ├─ Field
  ├─ Event
  └─ BossPhase
```

## 2. Music State

```typescript
interface GameState {
  enemyCount: number;
  enemyNearby: boolean;
  playerSpeed: number;
  landmark: boolean;
  dayNight: "Day" | "Night";
  inDungeon: boolean;
  bossPhase: number;
}

interface MusicState {
  energy: number;
  tension: number;
  danger: number;
  complexity: number;
  timeInArea: number;
}
```

推奨値範囲は0～100です。

| GameState | Energy | Tension | Danger |
|---|---:|---:|---:|
| 敵なし探索 | 20 | 10 | 0 |
| 敵接近 | 50 | 60 | 70 |
| 戦闘直前 | 80 | 85 | 90 |
| ボスフェーズ2 | 100 | 95 | 100 |

## 3. Composition Layer

Composition層は旋律と和声の構造だけを扱います。

```text
Motif
  ↓
Phrase
  ↓
Variation
  ↓
Counter Melody
  ↓
Harmony
```

各ノードは作曲データを返し、楽器や演奏表現を決定しません。

```typescript
interface CompositionSection {
  motifId: string;
  phraseIds: string[];
  counterMelodyIds: string[];
  chordProgression: string[];
  variationTypes: string[];
}
```

## 4. Section System

### 4.1 Section Metadata

```json
{
  "id": "MelodyA",
  "bars": 16,
  "energy": 30,
  "tension": 20,
  "rarity": 10,
  "loopable": true,
  "entrySync": "SectionStart",
  "exitSync": "SectionEnd",
  "crossFadeBars": 0,
  "layers": ["Pad", "Strings", "Piano", "Flute"]
}
```

### 4.2 Exploration Sections

| Section | Bars | Energy |
|---|---:|---:|
| Intro | 4 | 10 |
| Ambient | 8 | 10 |
| MelodyA | 16 | 30 |
| MelodyB | 16 | 40 |
| Variation | 8 | 20 |

### 4.3 Dungeon Sections

| Section | Bars | Tension |
|---|---:|---:|
| Drone | 16 | 60 |
| TensionA | 8 | 80 |
| TensionB | 8 | 90 |
| Mystery | 4 | 70 |

### 4.4 Battle Sections

```text
Intro
BuildUp
Climax
Phase2
Loop
```

## 5. Transition System

### 5.1 Section Transition

Section内遷移は重み付き遷移で管理します。

```json
{
  "source": "MelodyA",
  "transitions": [
    { "target": "MelodyB", "weight": 50 },
    { "target": "Variation", "weight": 30 },
    { "target": "Ambient", "weight": 20 }
  ]
}
```

### 5.2 Graph Transition

Graph遷移はStateまたはGraph間の切り替えです。

```json
{
  "event": "EnterDungeon",
  "fromGraph": "Exploration",
  "viaSection": "DungeonEntry",
  "toGraph": "Dungeon",
  "toSection": "Drone",
  "sync": "SectionEnd"
}
```

### 5.3 Layer Transition

LayerはSection遷移とは別にフェード制御します。

```json
{
  "layer": "Flute",
  "fadeOutBars": 1,
  "curve": "Sine"
}
```

### 5.4 Cross Fade

探索→ダンジョンは2小節クロスフェードを推奨します。

```json
{
  "crossFadeBars": 2,
  "curve": "EqualPower"
}
```

### 5.5 Sync Mode

```text
Immediate   = 即時
NextBar     = 次の小節
SectionEnd  = Section終了
SectionStart= Section開始
```

フレーズを壊さないため、通常遷移は`SectionEnd`、探索内は`NextBar`もしくは`SectionEnd`を使用します。

## 6. Adaptive Music

### 6.1 Exploration → Dungeon

```text
Exploration
  ↓
DungeonEntry（8 Bars）
  ↓
Dungeon Drone
```

### 6.2 Dungeon → Battle

```text
Dungeon
  ↓
Alert
  ↓
Battle
```

### 6.3 Battle → Exploration

勝利後は即時ではなく、SectionEndで勝利メロディを短く再生し、探索へ戻します。

### 6.4 Boss Phase Transition

BossフェーズはBossHPと直接接続します。

```text
BossHP 100-70
  Intro / BuildUp

BossHP 69-30
  Climax

BossHP 29-0
  Phase2
```

## 7. Variation Node

### 7.1 Pitch Variation

```text
Transpose
Invert
Retrograde
Octave
```

### 7.2 Rhythm Variation

```text
Density
Swing
Syncopation
Expand
Reduce
```

### 7.3 Ornament

```text
Grace Note
Trill
Mordent
Turn
```

VariationNodeは元のMotif、Section長、Code進行を壊さず、制約内で差分を生成します。

## 8. Melody Evaluator

```typescript
interface MelodyEvaluation {
  memorability: number;
  motifConsistency: number;
  contour: number;
  rhythmVariety: number;
  tensionRelease: number;
  singability: number;
  repetitionBalance: number;
  energyMatch: number;
}
```

評価項目は、生成した旋律を自動改善する前に基準値を持つために使用します。

## 9. Arrangement System

### 9.1 Instrument Registry

楽器名ではなくGM Programまたは内部InstrumentIdで管理します。

```json
{
  "instrumentId": "gm:40",
  "name": "Violin",
  "family": "Strings",
  "role": "Melody",
  "minMidi": 55,
  "maxMidi": 103
}
```

### 9.2 Instrument Families

```text
Piano
Guitar
Bass
Strings
Brass
Pipe
Choir
Percussion
Synth
```

### 9.3 Arrangement Presets

```text
Town: Piano, Strings, Woodwinds
Field: Strings, Woodwinds, Harp
Dungeon: LowStrings, SynthPad, Noise
Battle: Strings, Brass, Percussion
Boss: Strings, Brass, Choir, Taiko
```

## 10. Humanize System

### 10.1 Timing

楽器ファミリーごとのTiming offsetを持ちます。

### 10.2 Velocity

Velocityは`min、max、accent、velocityRandom`で管理します。

### 10.3 Duration

音符長は`durationRandomPercent`で小さく揺らします。

### 10.4 Pitch Drift

Pitch driftはCent単位で適用し、音程記号とテンポ同期を壊さない範囲に制限します。

## 11. MIDI Export

### 11.1 NoteData

```typescript
interface NoteData {
  positionTick: number;
  pitch: number;
  durationTick: number;
  velocity: number;
  trackId: string;
}
```

### 11.2 TrackData

```typescript
interface TrackData {
  id: string;
  name: string;
  instrumentProgram: number;
  notes: NoteData[];
}
```

### 11.3 MIDI Export

```text
Section Timeline
  ↓
TrackData
  ↓
MIDI Header
  ↓
Note / Program / Tempo / TimeSignature Events
  ↓
.mid
```

## 12. JSON Schema

統合設定の最小構成:

```json
{
  "engine": {
    "ppq": 480,
    "timeSignature": "4/4"
  },
  "graphs": {
    "Exploration": {
      "entrySection": "Ambient",
      "sections": {}
    },
    "Dungeon": {
      "entrySection": "Drone",
      "sections": {}
    }
  },
  "selectionRules": {
    "excludeCurrentSection": true,
    "cooldownHistory": 2,
    "repeatPenalty": 0.5,
    "maxEnergyDelta": 30,
    "fallbackPolicy": [
      "ignoreCooldown",
      "applyPenaltyOnly",
      "allowAll"
    ]
  },
  "stateTransitions": [],
  "layerFades": []
}
```

SectionのGraph参照は、全遷移先が定義済みSectionを指すこと、Graphの`entrySection`が存在すること、Transitionの`targetGraph`と`targetSection`が正しく対応することを検証します。

## 関連ドキュメント

- [ゲームBGMの作成手順（RPG）](./ゲームBGMの作成手順（RPG）.md)
- [ゲームBGMの作成手順（探索、ダンジョン）](./ゲームBGMの作成手順（探索、ダンジョン）.md)
- [Composition層のノード構成](./Composition層のノード構成.md)
- [ノードごとの入出力型](./ノードごとの入出力型.md)
- [TypeScriptの型定義](./TypeScriptの型定義.md)
