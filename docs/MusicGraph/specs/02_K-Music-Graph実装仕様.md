# 02_K-Music-Graph実装仕様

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

この文書は、RPG音楽をAdaptive Musicとして実装するための仕様です。作曲理論は「[ゲームBGMの作成手順（RPG）](./01_ゲームBGMの作成手順（RPG）.md)」、Section形式は「[03_K-Music-Graph_JSONSchema](./03_K-Music-Graph_JSONSchema.md)」を参照します。

## 目次

- [1. システム構成](#1-システム構成)
- [2. Music State](#2-music-state)
- [3. Theme and Composition](#3-theme-and-composition)
- [4. Section System](#4-section-system)
- [5. Transition System](#5-transition-system)
- [6. Adaptive Music](#6-adaptive-music)
- [7. Arrangement System](#7-arrangement-system)
- [8. Performance Layer](#8-performance-layer)
- [9. MIDI Export](#9-midi-export)
- [10. Selection Rules](#10-selection-rules)

## 1. システム構成

```text
GameState
  ↓
MusicState
  ↓
Theme
  ↓
SectionGraph
  ↓
Composition
  ↓
Arrangement
  ↓
Performance
  ↓
MIDI / Audio
```

各層の責務:

| Layer | 入力 | 出力 |
|---|---|---|
| GameState | プレイヤーと敵の状態 | 生状態 |
| MusicState | GameState | energy/tension/danger/complexity |
| Theme | 世界観とテーマID | Motif |
| SectionGraph | MusicState | Section候補 |
| Composition | Motif、Theory、Section | Phrase、Harmony |
| Arrangement | Section、Instrument Registry | Layer、Track |
| Performance | NoteSequence | Velocity、Timing、Dynamics |
| Rendering | TrackData | MIDI、Audio |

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

すべての数値は0～100を推奨します。

```typescript
function toMusicState(game: GameState): MusicState {
  return {
    energy: game.enemyNearby ? 50 : 20,
    tension: game.bossPhase > 0 ? 95 : (game.enemyNearby ? 60 : 10),
    danger: game.enemyCount >= 3 ? 90 : (game.enemyNearby ? 60 : 10),
    complexity: game.inDungeon ? 40 : 20,
    timeInArea: game.timeInArea
  };
}
```

## 3. Theme and Composition

Composition層は次のノードへ分けます。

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

### 3.1 Motif

```typescript
interface MotifData {
  id: string;
  pitches: number[];
  durations: number[];
  key: string;
}
```

### 3.2 Variation

```typescript
type PitchVariation = "Transpose" | "Invert" | "Retrograde" | "Octave";
type RhythmVariation = "Density" | "Swing" | "Syncopation" | "Expand" | "Reduce";
type OrnamentVariation = "GraceNote" | "Trill" | "Mordent";

interface VariationSettings {
  pitch: PitchVariation[];
  rhythm: RhythmVariation[];
  ornament: OrnamentVariation[];
  amount: number;
}
```

### 3.3 Counter Melody

主旋律と並行する副旋律は、主旋律の音程範囲、拍、和声と衝突しない範囲で生成します。

## 4. Section System

各Sectionは次の共通属性を持ちます。

```text
id
type
bars
tempo
key
energy
tension
rarity
loopable
cooldownBars
syncMode
crossFadeBars
layers
transitions
```

### 4.1 Exploration

```json
{
  "id": "Ambient",
  "type": "Exploration",
  "bars": 8,
  "energy": 10,
  "tension": 10,
  "loopable": true
}
```

### 4.2 Dungeon

```json
{
  "id": "Drone",
  "type": "Dungeon",
  "bars": 16,
  "energy": 10,
  "tension": 60,
  "loopable": true
}
```

### 4.3 Battle

```json
{
  "id": "Climax",
  "type": "Battle",
  "bars": 16,
  "energy": 95,
  "tension": 100,
  "loopable": true
}
```

### 4.4 Boss

```json
{
  "id": "BossPhase2",
  "type": "Boss",
  "bars": 16,
  "energy": 100,
  "tension": 100,
  "loopable": true
}
```

## 5. Transition System

### 5.1 SyncMode

```typescript
type SyncMode =
  | "Immediate"
  | "NextBar"
  | "SectionEnd";
```

通常のBGM遷移は`SectionEnd`を推奨します。探索内の定常遷移は`NextBar`も利用できます。

### 5.2 FadeSettings

```typescript
interface FadeSettings {
  fadeInBars: number;
  fadeOutBars: number;
  curve: "Linear" | "EqualPower" | "Sine";
}
```

### 5.3 Section Transition

```json
{
  "target": "MelodyB",
  "weight": 50,
  "conditions": {
    "minEnergy": 20,
    "maxEnergy": 50,
    "maxTension": 40
  }
}
```

### 5.4 Graph Transition

```json
{
  "event": "EnterDungeon",
  "from": "Exploration",
  "to": "Dungeon",
  "syncMode": "SectionEnd",
  "crossFadeBars": 2
}
```

### 5.5 Pending Transition

遷移要求は即時実行せず、同期条件を満たすまでキューします。

```cpp
struct PendingTransition {
    GraphId fromGraph;
    SectionId fromSection;
    GraphId toGraph;
    SectionId toSection;
    SyncMode syncMode;
    int fadeBars;
};

bool CanExecute(const PendingTransition& transition) {
    if (transition.syncMode == Immediate) return true;
    if (transition.syncMode == NextBar) return IsBarEnd();
    if (transition.syncMode == SectionEnd) return IsSectionEnd();
    return false;
}
```

## 6. Adaptive Music

### 6.1 Exploration

```text
Danger < 30
  Ambient
  MelodyA
  MelodyB
  Variation
```

### 6.2 Alert

```text
Danger >= 30
  Adventure
  Tension
```

### 6.3 Dungeon

```text
EnterDungeon
  Exploration
  → DungeonEntry
  → Drone
```

### 6.4 Battle

```text
Danger >= 80
  BattleIntro
  → BuildUp
  → Main
  → Climax
```

### 6.5 Boss

```text
BossHP 100-70: BuildUp
BossHP 69-30: Main / Climax
BossHP 29-0: Phase2
```

## 7. Arrangement System

Arrangement層は楽器とレイヤーを割り当てます。

```text
InstrumentRegistry
  ↓
InstrumentFamily
  ↓
ScenePreset
  ↓
Layer
  ↓
Track
```

```typescript
interface InstrumentDefinition {
  id: string;
  name: string;
  gmProgram: number;
  family: "Piano" | "Strings" | "Brass" | "Percussion" | "Choir" | "Synth";
  role: "Melody" | "Bass" | "Harmony" | "Percussion" | "Effect";
}
```

シーンプリセット:

```text
Town: Piano, Strings, Woodwinds
Field: Strings, Woodwinds, Harp
Dungeon: LowStrings, SynthPad, Noise
Battle: Strings, Brass, Percussion
Boss: Strings, Brass, Choir, Taiko
```

## 8. Performance Layer

Performance層はMIDIノートに演奏表現を付与します。

```typescript
interface HumanizeSettings {
  timingMs: number;
  velocityRandom: number;
  durationRandomPercent: number;
  swingRatio: number;
  pitchDriftCent: number;
}
```

制約:

- `timingMs`はSectionのダウンビートを壊さない範囲へ制限する
- `swingRatio`はリズム指定のあるLayerだけに適用する
- `pitchDriftCent`は演奏表現として使用し、和声判定には使わない

## 9. MIDI Export

```typescript
interface NoteData {
  positionTick: number;
  pitch: number;
  durationTick: number;
  velocity: number;
  trackId: string;
}

interface TrackData {
  id: string;
  instrumentProgram: number;
  notes: NoteData[];
}
```

出力順:

```text
SectionGraph
  ↓
Rendered Tracks
  ↓
Tempo / TimeSignature / Program Events
  ↓
.mid
```

## 10. Selection Rules

```json
{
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
}
```

候補が0件の場合は、クールダウンを無視、ペナルティのみ、全候補許可の順へフォールバックします。
