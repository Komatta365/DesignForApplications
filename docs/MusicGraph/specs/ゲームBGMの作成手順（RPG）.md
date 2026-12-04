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

RPGのゲームBGMは、アクションゲームと違って **「テーマ性」と「記憶に残る旋律」** が重要です。  
K-Music-Graphで実装するなら、以下の流れが有効です。

## RPG BGM作成フロー

```text
シーン定義
  ↓
感情設計
  ↓
セクション設計
  ↓
モチーフ作成
  ↓
メロディ展開
  ↓
ハーモニー作成
  ↓
伴奏
  ↓
ベース
  ↓
ドラム
  ↓
アレンジ
  ↓
Humanize
  ↓
出力
```

## 1. シーン定義

まず用途を決めます。

```text
町
フィールド
ダンジョン
通常戦闘
ボス戦
ラスボス
イベント
エンディング
```

例:

```text
雪の王国の町
```

## 2. 感情設計

シーンから感情を定義します。

```text
平和
懐かしい
少し寂しい
```

型:

```typescript
interface MusicIntent {
  scene: SceneType;
  mood: string;
  energy: number;
  complexity: number;
}
```

## 3. セクション設計

町BGM:

```text
Intro
Theme
Variation
Loop
Outro
```

ボス戦:

```text
Intro
Theme
BuildUp
Climax
Phase2
Loop
```

## 4. モチーフ作成

最重要です。  
まず4音程度の核を作ります。

例:

```text
A
C
D
F
```

これが次のテーマになります。

```text
主人公のテーマ
ボスのテーマ
町のテーマ
```

## 5. メロディ展開

モチーフから16小節を作ります。

基本:

```text
A
A'
B
A''
```

例:

```text
Theme
  A
  A'
  B
  A''
```

K-Music-Graph:

```text
Motif
  ↓
Phrase
  ↓
Variation
```

## 6. ハーモニー

コード進行例:

町:

```text
I
V
vi
IV
```

フィールド:

```text
I
iii
IV
V
```

ボス:

```text
i
♭II
VI
V7
```

## 7. 伴奏作成

Theme:

```text
Pad中心
```

BuildUp:

```text
Arpeggio追加
```

Climax:

```text
Ostinato追加
```

## 8. ベース

Theme:

```text
Root Bass
```

Climax:

```text
Ostinato Bass
```

例:

```text
D
A
D
A
```

## 9. ドラム

町:

```text
無し
または軽いパーカッション
```

戦闘:

```text
Kick
Snare
HiHat
```

ボス:

```text
Kick
Snare
Crash
Timpani
Taiko
```

## 10. アレンジ

音色を割り当てます。

町:

```text
Piano
Strings
Flute
```

フィールド:

```text
Strings
Woodwinds
Harp
```

ボス:

```text
Strings
Brass
Choir
Percussion
```

## 11. Energy連動

K-Music-Graphの強みです。

```text
Danger
  ↓
Energy
  ↓
楽器追加
```

例:

```text
Energy 20:
Piano
Strings
```

```text
Energy 80:
Strings
Brass
Percussion
```

## RPG向けK-Music-Graph完成構成

```text
Scene
  ↓
MusicIntent
  ↓
SectionPlan
  ↓
EnergyCurve
  ↓
TempoCurve
  ↓
Motif Generator
  ↓
Phrase Generator
  ↓
Variation
  ↓
Counter Melody
  ↓
Harmony Generator
  ↓
Accompaniment
  ↓
Bass Generator
  ↓
Drum Generator
  ↓
Arrangement
  ↓
Humanize
  ↓
MIDI / Audio Output
```

## RPGで最も重要な3要素

優先順位:

```text
① Motif（テーマ）
② Melody（旋律）
③ Arrangement（オーケストレーション）
```

RPGの名曲は複雑なコード進行よりも、次の流れで作られることが多くあります。

```text
4～8音の印象的なモチーフ
  ↓
変奏
  ↓
再登場
```

K-Music-Graphでも **Motif → Phrase → Variation** を中心に据える構成が有効です。

## モチーフ変奏ノードを実装

Composition層の中核ノードです。  
RPG名曲の多くは「モチーフ → 変奏 → 変奏 → 変奏」で構成されるため、4音モチーフから長尺へ展開できるVariationノードを標準化します。

### Variations Node

```typescript
export type VariationType =
  | "Transpose"
  | "Invert"
  | "Retrograde"
  | "Rhythm"
  | "Octave"
  | "Sequence"
  | "Expand"
  | "Reduce"
  | "Ornament"
  | "Energy";
```

### 型定義

```typescript
export interface VariationSettings {
  type: VariationType;
  strength: number; // 0-100
}

export interface MotifData {
  notes: NoteData[];
}

export interface PhraseData {
  notes: NoteData[];
}
```

### 変奏タイプ

1) Transpose（移調）  
`A C D F` +2 → `B D E G`  
実装: `pitch += interval`  
用途: `A'` 生成

2) Invert（反行）  
`A C D F` → `A F E C`  
実装: `newPitch = center - (pitch - center)`  
用途: 敵テーマ

3) Retrograde（逆行）  
`A C D F` → `F D C A`  
用途: ダーク系

4) Rhythm Variation（リズム変化）  
`♩ ♩ ♩ ♩` → `♩ ♪♪ ♩` / `♩.♪♩`  
用途: BuildUp

5) Octave（オクターブ）  
`A4 C5 D5 F5` → `A5 C6 D6 F6`  
用途: Climax

6) Sequence（シークエンス）  
`A C D F` → `B D E G` → `C E F A`  
用途: JRPGフィールド

7) Expand（音程拡大）  
`A C D F` → `A D F A`  
用途: ボス戦

8) Reduce（音程圧縮）  
`A C D F` → `A B C D`  
用途: 町BGM

9) Ornament（装飾）  
`A` → `G# A` / `A B A`  
用途: 和風・神秘

10) Energy Variation（独自）  
Energy連動で変奏を自動選択します。

```text
Energy 20  -> Reduce
Energy 50  -> Transpose
Energy 80  -> Expand + Rhythm
Energy 100 -> Expand + Ornament + Octave
```

### RPG用展開例

元モチーフ:

```text
A C D F
```

```text
Theme       : A C D F
Variation 1 : B D E G
Variation 2 : A F E C
Variation 3 : A5 C6 D6 F6
Variation 4 : A D F A
```

結果:

```text
Theme A / A' / B / A''
```

### ノード構造

```text
Motif
  ↓
Variation
 ├─ Transpose
 ├─ Invert
 ├─ Rhythm
 ├─ Octave
 ├─ Sequence
 └─ Ornament
  ↓
Phrase Generator
  ↓
Theme / BuildUp / Climax
```

### AIとの連携

AIは音符列そのものではなく、モチーフと変奏種別を返します。

```json
{
  "motif": "A C D F",
  "variations": ["Transpose", "Sequence", "Octave"]
}
```

K-Music-Graph側で

```text
Motif
  ↓
Variation
  ↓
Phrase
  ↓
Section
```

へ展開することで、同一モチーフから町・フィールド・戦闘・ボス戦まで一貫したテーマ展開を構築しやすくなります。

## 変奏処理をTypeScriptで実装

K-Music-GraphでVariationノードをそのまま実装できる構成例です。

### 基本型

```typescript
export interface NoteData {
  pitch: number; // MIDI Note
  velocity: number;
  startBeat: number;
  duration: number;
}

export interface MotifData {
  notes: NoteData[];
}

export type VariationType =
  | "Transpose"
  | "Invert"
  | "Retrograde"
  | "Octave"
  | "Expand"
  | "Reduce";
```

### 共通ユーティリティ

```typescript
function cloneNotes(
  notes: NoteData[]
): NoteData[] {
  return notes.map(note => ({ ...note }));
}

function getCenterPitch(
  notes: NoteData[]
): number {
  const pitches = notes.map(n => n.pitch);
  return Math.round(
    (Math.min(...pitches) + Math.max(...pitches)) / 2
  );
}
```

### 1. Transpose（移調）

```typescript
export function transpose(
  motif: MotifData,
  semitone: number
): MotifData {
  return {
    notes: motif.notes.map(note => ({
      ...note,
      pitch: note.pitch + semitone
    }))
  };
}
```

例:

```text
A4 C5 D5 F5
  ↓ +2
B4 D5 E5 G5
```

### 2. Invert（反行）

```typescript
export function invert(
  motif: MotifData
): MotifData {
  const center = getCenterPitch(motif.notes);
  return {
    notes: motif.notes.map(note => ({
      ...note,
      pitch: center - (note.pitch - center)
    }))
  };
}
```

例:

```text
69 72 74 77
↓
77 74 72 69
```

### 3. Retrograde（逆行）

```typescript
export function retrograde(
  motif: MotifData
): MotifData {
  const notes = cloneNotes(motif.notes);
  return {
    notes: notes.reverse()
  };
}
```

例:

```text
A C D F
↓
F D C A
```

### 4. Octave（オクターブ変換）

```typescript
export function octaveShift(
  motif: MotifData,
  octave: number
): MotifData {
  return {
    notes: motif.notes.map(note => ({
      ...note,
      pitch: note.pitch + octave * 12
    }))
  };
}
```

### 5. Expand（音程拡大）

```typescript
export function expand(
  motif: MotifData,
  factor = 1.5
): MotifData {
  const root = motif.notes[0].pitch;
  return {
    notes: motif.notes.map(note => {
      const interval = note.pitch - root;
      return {
        ...note,
        pitch: Math.round(root + interval * factor)
      };
    })
  };
}
```

例:

```text
A C D F
interval: 0 3 5 8
↓
0 5 8 12
```

### 6. Reduce（音程圧縮）

```typescript
export function reduce(
  motif: MotifData,
  factor = 0.6
): MotifData {
  const root = motif.notes[0].pitch;
  return {
    notes: motif.notes.map(note => {
      const interval = note.pitch - root;
      return {
        ...note,
        pitch: Math.round(root + interval * factor)
      };
    })
  };
}
```

### 7. Rhythm Variation（リズム変奏）

```typescript
export function rhythmVariation(
  motif: MotifData
): MotifData {
  const notes = cloneNotes(motif.notes);
  notes.forEach((note, index) => {
    if (index % 2 === 1) {
      note.duration *= 0.5;
    }
  });
  return { notes };
}
```

例:

```text
♩ ♩ ♩ ♩
↓
♩ ♪♪ ♩
```

### 8. Ornament（装飾音）

```typescript
export function addGraceNote(
  motif: MotifData
): MotifData {
  const result: NoteData[] = [];

  motif.notes.forEach(note => {
    result.push({
      pitch: note.pitch - 1,
      velocity: Math.max(1, note.velocity - 20),
      startBeat: note.startBeat - 0.125,
      duration: 0.125
    });

    result.push({ ...note });
  });

  return { notes: result };
}
```

### Variations Node（本体）

```typescript
export interface VariationNodeSettings {
  type: VariationType;
  amount: number;
}
```

```typescript
export function applyVariation(
  motif: MotifData,
  settings: VariationNodeSettings
): MotifData {
  switch (settings.type) {
    case "Transpose":
      return transpose(motif, settings.amount);
    case "Invert":
      return invert(motif);
    case "Retrograde":
      return retrograde(motif);
    case "Octave":
      return octaveShift(motif, settings.amount);
    case "Expand":
      return expand(motif, settings.amount);
    case "Reduce":
      return reduce(motif, settings.amount);
    default:
      return motif;
  }
}
```

### RPG向け運用例

```text
Motif (A C D F)
      ↓
Theme (A C D F)
      ↓
Transpose(+2) -> B D E G
      ↓
Invert        -> A F E C
      ↓
Octave(+1)    -> A5 C6 D6 F6
      ↓
Expand(1.5)   -> A D F A
      ↓
Phrase Generator
      ↓
A / A' / B / A''
```

この変奏ノード群により、**Motif → Variation → Phrase → Section** パイプラインを実装しやすくなり、1つのモチーフから町・フィールド・戦闘・ボス曲まで一貫したテーマ展開を行えます。

## リズム変奏も統合

現行のVariationは `Transpose / Invert / Retrograde / Octave / Expand / Reduce` など、音高変奏（Pitch Variation）寄りです。  
RPG実運用ではリズム変奏の比重が高いため、VariationNodeへ統合します。

### VariationNode 完全版

```typescript
export type VariationType =
  | "Transpose"
  | "Invert"
  | "Retrograde"
  | "Octave"
  | "Expand"
  | "Reduce"
  | "RhythmShift"
  | "RhythmDensity"
  | "Syncopation"
  | "Swing"
  | "Augmentation"
  | "Diminution"
  | "Ornament"
  | "Energy";
```

### リズム変奏タイプ

#### RhythmShift（開始位置シフト）

```text
1 2 3 4
↓
1.5 2.5 3.5 4.5
```

```typescript
export function rhythmShift(
  motif: MotifData,
  beats: number
): MotifData {
  return {
    notes: motif.notes.map(n => ({
      ...n,
      startBeat: n.startBeat + beats
    }))
  };
}
```

#### RhythmDensity（音数増減）

```text
♩ ♩ ♩ ♩
↓
♩ ♪♪ ♩
```

```typescript
export function rhythmDensity(
  motif: MotifData,
  density: number
): MotifData {
  const result: NoteData[] = [];

  for (const note of motif.notes) {
    result.push(note);

    if (Math.random() < density) {
      result.push({
        ...note,
        startBeat: note.startBeat + note.duration / 2,
        duration: note.duration / 2,
        velocity: Math.max(1, note.velocity - 10)
      });
    }
  }

  return { notes: result };
}
```

#### Syncopation（シンコペーション）

```text
|1|2|3|4|
↓
|1&|2|3&|4|
```

```typescript
export function syncopation(
  motif: MotifData
): MotifData {
  return {
    notes: motif.notes.map((note, i) => ({
      ...note,
      startBeat: note.startBeat + (i % 2 === 0 ? 0.25 : 0)
    }))
  };
}
```

#### Swing（8分シャッフル）

```typescript
export interface SwingSettings {
  amount: number;
}
```

```text
0.50 = Straight
0.60 = Light Swing
0.66 = Jazz Swing
```

#### Augmentation（音価拡大）

```text
♩
↓
♩.
```

```typescript
export function augmentation(
  motif: MotifData,
  factor = 2
): MotifData {
  return {
    notes: motif.notes.map(n => ({
      ...n,
      duration: n.duration * factor
    }))
  };
}
```

#### Diminution（音価圧縮）

```text
♩
↓
♪♪
```

```typescript
export function diminution(
  motif: MotifData,
  factor = 0.5
): MotifData {
  return {
    notes: motif.notes.map(n => ({
      ...n,
      duration: n.duration * factor
    }))
  };
}
```

### RPGプリセット

Town:

```typescript
["Reduce", "Augmentation"]
```

効果:

```text
穏やか
伸びる
```

Field:

```typescript
["Transpose", "RhythmDensity"]
```

Battle:

```typescript
["Expand", "Diminution", "RhythmDensity"]
```

Boss:

```typescript
["Expand", "Syncopation", "Diminution", "Octave"]
```

FinalBoss:

```typescript
["Expand", "Octave", "RhythmDensity", "Syncopation", "Ornament"]
```

### Energy連動

```text
Energy 20  -> Augmentation + Reduce
Energy 50  -> Transpose + RhythmShift
Energy 80  -> Expand + Density
Energy 100 -> Expand + Density + Syncopation + Ornament + Octave
```

### 統合VariationNode

```typescript
export interface VariationNodeSettings {
  types: VariationType[];
  strength: number;
  energy: number;
}
```

適用順:

```text
Pitch Variation
  ↓
Rhythm Variation
  ↓
Ornament
  ↓
Phrase Generator
```

### K-Music-Graph完成版

```text
Motif
  ↓
Variation
├ Pitch
│  ├ Transpose
│  ├ Invert
│  ├ Retrograde
│  └ Octave
├ Rhythm
│  ├ Density
│  ├ Syncopation
│  ├ Swing
│  ├ Augmentation
│  └ Diminution
└ Ornament
  ↓
Phrase Generator
  ↓
Section
```

この構成にすると、`A C D F` の4音モチーフから、Town/Field/Battle/Boss/FinalBossの各バージョンを同一テーマで自動展開しやすくなり、RPG向けの統一された世界観構築に有効です。

## Swingの実装を追加

Swingは「後ろにずらす」だけでなく、K-Music-Graphでは **リズム変奏ノードの一種** として扱う設計が有効です。

### 型定義

```typescript
export interface SwingSettings {
  /**
   * 0.5 = ストレート
   * 0.55 = 軽いSwing
   * 0.60 = Pop Swing
   * 0.66 = Jazz Swing
   */
  ratio: number;
}
```

```typescript
export interface NoteData {
  pitch: number;
  velocity: number;
  startBeat: number;
  duration: number;
}
```

### Swingアルゴリズム（8分）

ストレート:

```text
|1   &|2   &|
0.0 0.5
1.0 1.5
```

Swing 60%:

```text
|1     &|2     &|
0.0   0.6
1.0   1.6
```

Jazz 66%:

```text
|1       &|
0.0    0.666
```

```typescript
export function applySwing(
  notes: NoteData[],
  settings: SwingSettings
): NoteData[] {
  const ratio = settings.ratio;

  return notes.map(note => {
    const beat = Math.floor(note.startBeat);
    const offset = note.startBeat - beat;
    const isOffBeat = Math.abs(offset - 0.5) < 0.01;

    if (!isOffBeat) {
      return note;
    }

    return {
      ...note,
      startBeat: beat + ratio
    };
  });
}
```

出力例:

```text
入力: 0.0, 0.5, 1.0, 1.5, 2.0, 2.5
60%: 0.0, 0.6, 1.0, 1.6, 2.0, 2.6
```

### 16分Swing（アクション寄り）

元:

```text
0.0
0.25
0.50
0.75
```

変換:

```text
0.0
0.30
0.50
0.80
```

```typescript
export interface Swing16Settings {
  ratio: number;
}
```

```typescript
export function apply16thSwing(
  notes: NoteData[],
  ratio = 0.6
): NoteData[] {
  return notes.map(note => {
    const subdivision = Math.round(note.startBeat * 4) % 4;

    if (subdivision === 1) {
      return {
        ...note,
        startBeat: note.startBeat + (ratio - 0.5) * 0.5
      };
    }

    return note;
  });
}
```

### 楽器/シーン別プリセット

Town:

```typescript
{ ratio: 0.54 }
```

Field:

```typescript
{ ratio: 0.56 }
```

Battle:

```typescript
{ ratio: 0.50 }
```

Boss:

```typescript
{ ratio: 0.52 }
```

Jazz:

```typescript
{ ratio: 0.66 }
```

### Energy連動

```typescript
export function getSwingRatio(
  energy: number
): number {
  const maxSwing = 0.60;
  const minSwing = 0.50;

  return maxSwing - (energy / 100) * (maxSwing - minSwing);
}
```

結果:

```text
Energy 20  -> 0.58
Energy 50  -> 0.55
Energy 100 -> 0.50
```

```text
町・探索    -> 揺れる
ボス・ラスボス -> タイト
```

### K-Music-Graphノード

```text
Motif
  ↓
Variation
 ├─ Pitch
 ├─ Rhythm
 └─ Swing
  ↓
Phrase
```

### 最終統合

```typescript
export interface RhythmVariationSettings {
  density: number;
  syncopation: boolean;
  swingRatio: number;
  augmentation: number;
  diminution: number;
}
```

VariationNode内の適用順:

```text
Pitch Variation
  ↓
Rhythm Variation
  ↓
Swing
  ↓
Ornament
```

この順序により、RPG向けの自然な揺れとノリを保ったフレーズ生成がしやすくなります。

## Swingを既存ノードへ統合

Swingを独立ノードにせず、Rhythm Variation内部へ統合すると、K-Music-Graphのグラフを簡潔に保てます。

### 統合後のComposition構成

変更前:

```text
Motif
  ↓
Pitch Variation
  ↓
Rhythm Variation
  ↓
Swing
  ↓
Ornament
  ↓
Phrase
```

変更後:

```text
Motif
  ↓
Variation
 ├ Pitch
 ├ Rhythm
 ├ Swing
 └ Ornament
  ↓
Phrase
```

### VariationSettings

```typescript
export interface VariationSettings {
  // Pitch
  transpose?: number;
  invert?: boolean;
  retrograde?: boolean;
  octaveShift?: number;
  expandFactor?: number;
  reduceFactor?: number;

  // Rhythm
  density?: number;
  syncopation?: boolean;
  augmentation?: number;
  diminution?: number;

  // Swing
  swingRatio?: number;

  // Ornament
  graceNote?: boolean;
  trill?: boolean;

  // Global
  strength?: number;
}
```

### RhythmProcessor

```typescript
export class RhythmProcessor {
  apply(
    motif: MotifData,
    settings: VariationSettings
  ): MotifData {
    let result = motif;

    if (settings.density) {
      result = rhythmDensity(result, settings.density);
    }

    if (settings.syncopation) {
      result = syncopation(result);
    }

    if (settings.augmentation) {
      result = augmentation(result, settings.augmentation);
    }

    if (settings.diminution) {
      result = diminution(result, settings.diminution);
    }

    if (settings.swingRatio) {
      result = applySwing(result, settings.swingRatio);
    }

    return result;
  }
}
```

### Swing統合実装

```typescript
export function applySwing(
  motif: MotifData,
  ratio: number
): MotifData {
  const notes = motif.notes.map(note => {
    const beat = Math.floor(note.startBeat);
    const local = note.startBeat - beat;
    const isOffBeat = Math.abs(local - 0.5) < 0.01;

    if (!isOffBeat) {
      return note;
    }

    return {
      ...note,
      startBeat: beat + ratio
    };
  });

  return { notes };
}
```

### シーン別プリセット

```typescript
export const RhythmPresets = {
  Town: {
    density: 0.1,
    swingRatio: 0.56
  },
  Field: {
    density: 0.2,
    swingRatio: 0.54
  },
  Battle: {
    density: 0.5,
    swingRatio: 0.50
  },
  Boss: {
    density: 0.7,
    syncopation: true,
    swingRatio: 0.52
  },
  FinalBoss: {
    density: 0.8,
    syncopation: true,
    swingRatio: 0.51
  }
} as const;
```

### Energy連動

```typescript
export function createRhythmSettings(
  energy: number
): VariationSettings {
  return {
    density: Math.min(1, energy / 100),
    syncopation: energy > 70,
    swingRatio: 0.60 - energy * 0.001
  };
}
```

結果:

```text
Energy=20  -> Density=0.2 / Swing=0.58
Energy=50  -> Density=0.5 / Swing=0.55
Energy=100 -> Density=1.0 / Swing=0.50
```

### 最終Variationノード

```text
Variation
├ Pitch
│  ├ Transpose
│  ├ Invert
│  ├ Retrograde
│  ├ Octave
│  ├ Expand
│  └ Reduce
├ Rhythm
│  ├ Density
│  ├ Syncopation
│  ├ Augmentation
│  ├ Diminution
│  └ Swing
└ Ornament
```

### K-Music-Graph推奨グラフ

```text
Motif
  ↓
Variation
  ↓
Phrase
  ↓
Counter Melody
  ↓
Harmony
  ↓
Bass
  ↓
Drums
```

この設計では、AIは次のような最小出力で十分です。

```json
{
  "variation": {
    "density": 0.7,
    "syncopation": true,
    "swingRatio": 0.52
  }
}
```

ノード数を増やさずに、Swingを含むリズム変奏を一括制御できます。

## VariationNodeの完全実装

K-Music-GraphではVariationNodeは単なるエフェクトではなく、`Motif → VariationNode → Phrase` の中核ノードです。  
拡張性のために、処理はStrategy Patternで追加可能にしておく構成が有効です。

### 基本型

```typescript
export interface NoteData {
  pitch: number;
  velocity: number;
  startBeat: number;
  duration: number;
}

export interface MotifData {
  notes: NoteData[];
}

export interface VariationSettings {
  // Pitch
  transpose?: number;
  invert?: boolean;
  retrograde?: boolean;
  octaveShift?: number;
  expandFactor?: number;
  reduceFactor?: number;

  // Rhythm
  density?: number;
  syncopation?: boolean;
  augmentation?: number;
  diminution?: number;
  swingRatio?: number;

  // Ornament
  graceNote?: boolean;
  trill?: boolean;

  // Global
  strength?: number;
}
```

### VariationNode（Strategy Pattern）

```typescript
export type VariationStep = (
  motif: MotifData,
  settings: VariationSettings
) => MotifData;

function cloneMotif(motif: MotifData): MotifData {
  return {
    notes: motif.notes.map(n => ({ ...n }))
  };
}

function sortNotes(motif: MotifData): MotifData {
  return {
    notes: [...motif.notes].sort(
      (a, b) => a.startBeat - b.startBeat || a.pitch - b.pitch
    )
  };
}

const pitchStrategies: VariationStep[] = [
  (m, s) => (s.transpose ? transpose(m, s.transpose) : m),
  (m, s) => (s.invert ? invert(m) : m),
  (m, s) => (s.retrograde ? retrograde(m) : m),
  (m, s) => (s.octaveShift ? octaveShift(m, s.octaveShift) : m),
  (m, s) => (s.expandFactor ? expand(m, s.expandFactor) : m),
  (m, s) => (s.reduceFactor ? reduce(m, s.reduceFactor) : m)
];

const rhythmStrategies: VariationStep[] = [
  (m, s) => (s.density ? rhythmDensity(m, s.density) : m),
  (m, s) => (s.syncopation ? syncopation(m) : m),
  (m, s) => (s.augmentation ? augmentation(m, s.augmentation) : m),
  (m, s) => (s.diminution ? diminution(m, s.diminution) : m),
  (m, s) => (s.swingRatio ? applySwing(m, s.swingRatio) : m)
];

const ornamentStrategies: VariationStep[] = [
  (m, s) => (s.graceNote ? addGraceNotes(m) : m),
  (m, s) => (s.trill ? addTrill(m) : m)
];

function runStrategies(
  motif: MotifData,
  settings: VariationSettings,
  strategies: VariationStep[]
): MotifData {
  return strategies.reduce((acc, step) => step(acc, settings), motif);
}

export class VariationNode {
  process(
    motif: MotifData,
    settings: VariationSettings
  ): MotifData {
    let result = cloneMotif(motif);
    result = runStrategies(result, settings, pitchStrategies);
    result = runStrategies(result, settings, rhythmStrategies);
    result = runStrategies(result, settings, ornamentStrategies);
    return sortNotes(result);
  }
}
```

### Swing統合実装

```typescript
export function applySwing(
  motif: MotifData,
  ratio: number
): MotifData {
  return {
    notes: motif.notes.map(note => {
      const beat = Math.floor(note.startBeat);
      const local = note.startBeat - beat;
      const isOffBeat = Math.abs(local - 0.5) < 0.01;

      if (!isOffBeat) {
        return note;
      }

      return {
        ...note,
        startBeat: beat + ratio
      };
    })
  };
}
```

### Density

```typescript
export function rhythmDensity(
  motif: MotifData,
  density: number
): MotifData {
  const notes: NoteData[] = [];

  for (const note of motif.notes) {
    notes.push(note);

    if (Math.random() < density) {
      notes.push({
        ...note,
        startBeat: note.startBeat + note.duration / 2,
        duration: note.duration / 2,
        velocity: Math.max(1, note.velocity - 10)
      });
    }
  }

  return { notes };
}
```

### Syncopation

```typescript
export function syncopation(
  motif: MotifData
): MotifData {
  return {
    notes: motif.notes.map((note, index) => {
      if (index % 2 === 0) {
        return {
          ...note,
          startBeat: note.startBeat + 0.25
        };
      }
      return note;
    })
  };
}
```

### Augmentation

```typescript
export function augmentation(
  motif: MotifData,
  factor = 2
): MotifData {
  return {
    notes: motif.notes.map(note => ({
      ...note,
      duration: note.duration * factor
    }))
  };
}
```

### Diminution

```typescript
export function diminution(
  motif: MotifData,
  factor = 0.5
): MotifData {
  return {
    notes: motif.notes.map(note => ({
      ...note,
      duration: note.duration * factor
    }))
  };
}
```

### Ornament

```typescript
export function addGraceNotes(
  motif: MotifData
): MotifData {
  const notes: NoteData[] = [];

  for (const note of motif.notes) {
    notes.push({
      pitch: note.pitch - 1,
      velocity: Math.max(1, note.velocity - 15),
      startBeat: note.startBeat - 0.125,
      duration: 0.125
    });

    notes.push(note);
  }

  return { notes };
}
```

### Trill

```typescript
export function addTrill(
  motif: MotifData
): MotifData {
  const notes: NoteData[] = [];

  for (const note of motif.notes) {
    notes.push({
      ...note,
      duration: note.duration / 2
    });

    notes.push({
      ...note,
      pitch: note.pitch + 2,
      startBeat: note.startBeat + note.duration / 2,
      duration: note.duration / 2
    });
  }

  return { notes };
}
```

### RPG向けプリセット

```typescript
export const VariationPresets = {
  Town: {
    reduceFactor: 0.8,
    augmentation: 1.2,
    swingRatio: 0.56
  },
  Field: {
    transpose: 2,
    density: 0.2,
    swingRatio: 0.54
  },
  Battle: {
    expandFactor: 1.4,
    diminution: 0.75,
    density: 0.5
  },
  Boss: {
    expandFactor: 1.6,
    octaveShift: 1,
    density: 0.7,
    syncopation: true,
    swingRatio: 0.52
  },
  FinalBoss: {
    expandFactor: 2,
    octaveShift: 1,
    density: 0.9,
    syncopation: true,
    swingRatio: 0.51,
    graceNote: true
  }
} satisfies Record<string, VariationSettings>;
```

この実装により、`Motif → VariationNode → PhraseGenerator → SectionGenerator` のRPG作曲パイプラインを安定して構築できます。

## メロディ改善の評価指標を追加

K-Music-Graphでは、画像生成の `Aesthetic Score` や `CLIP Score` に相当する指標として **Melody Score** を導入すると、改善ループを回しやすくなります。

```text
生成
  ↓
評価
  ↓
改善
  ↓
再生成
```

### MelodyEvaluatorノード

```text
Motif
  ↓
Variation
  ↓
Phrase
  ↓
MelodyEvaluator
  ↓
Score
```

### 型定義

```typescript
export interface MelodyScore {
  overall: number;
  memorability: number;
  motifConsistency: number;
  contour: number;
  rhythmVariety: number;
  tensionRelease: number;
  singability: number;
  repetitionBalance: number;
}
```

### 1. Memorability（覚えやすさ）

最重要指標です。

良い例:

```text
A C D F
```

```text
短い
反復あり
```

悪い例:

```text
A C# F Bb D E G# A
```

```text
複雑すぎる
```

実装例:

```typescript
memorability = motifReuseRate * simplicityScore;
```

指標:

```text
モチーフ長
反復率
音域幅
```

### 2. MotifConsistency（テーマ統一感）

Theme:

```text
A C D F
```

Variation:

```text
B D E G
```

は高評価。  
突然 `F# B C G#` へ飛ぶ場合は低評価。

計算:

```typescript
motifSimilarity(motif, phrase);
```

### 3. Contour（旋律線）

良い:

```text
上昇
下降
上昇
```

悪い:

```text
同音連打のみ
```

評価項目:

```text
山
谷
方向変化
```

### 4. RhythmVariety（リズム多様性）

悪い:

```text
♩ ♩ ♩ ♩
```

良い:

```text
♩
♪♪
♩.
♪
```

評価式:

```typescript
uniqueDurations / totalNotes;
```

### 5. TensionRelease（緊張と解決）

RPGで重要な指標です。

```text
Dm
Bb
Gm
A7
↓
Dm
```

```text
E
C#
A
↓
D
```

評価:

```typescript
cadenceScore;
```

### 6. Singability（歌いやすさ）

評価対象:

```text
音域
跳躍
半音率
```

目安:

```text
最大跳躍 8 semitone 以下
```

### 7. RepetitionBalance（反復バランス）

悪い:

```text
全部同じ
```

悪い:

```text
全部違う
```

良い:

```text
A
A'
B
A
```

評価:

```typescript
reuseRatio;
```

### RPG専用評価

Theme Reuse:

```typescript
themeReuseScore;
```

例:

```text
町:   A C D F
戦闘: A D F A
ボス: A C D F（変形）
```

同一テーマ系統を保つほど高評価。

### Energy適合度（独自）

```text
Energy 20  -> 音数少
Energy 100 -> 音数多 / 跳躍多
```

評価:

```typescript
energyMatchScore;
```

### 総合スコア

```typescript
overall =
  memorability * 0.25 +
  motifConsistency * 0.20 +
  contour * 0.15 +
  rhythmVariety * 0.10 +
  tensionRelease * 0.15 +
  repetitionBalance * 0.10 +
  energyMatchScore * 0.05;
```

### K-Music-Graph向け完成形

```text
Motif
  ↓
Variation
  ↓
Phrase
  ↓
MelodyEvaluator
  ├ Memorability
  ├ MotifConsistency
  ├ Contour
  ├ RhythmVariety
  ├ TensionRelease
  ├ Singability
  ├ RepetitionBalance
  └ EnergyMatch
  ↓
Overall Score
```

### AIとの連携

```text
Generate
  ↓
Score 72
  ↓
Improve
  ↓
Score 85
  ↓
Accept
```

VariationNodeの次にMelodyEvaluatorNodeを置いて自動評価→再生成ループを回すことで、「それっぽいメロディ」ではなく、RPGらしいテーマ性と記憶性を持つ旋律へ改善しやすくなります。

## MelodyEvaluatorを実装

K-Music-Graphでは次のループを作ることで、生成品質を段階的に改善できます。

```text
Motif
  ↓
Variation
  ↓
Phrase
  ↓
MelodyEvaluator
  ↓
Score
  ↓
Auto Improve
```

### 型定義

```typescript
export interface MelodyScore {
  overall: number;
  memorability: number;
  motifConsistency: number;
  contour: number;
  rhythmVariety: number;
  tensionRelease: number;
  singability: number;
  repetitionBalance: number;
  energyMatch: number;
}

export interface MelodyEvaluationResult {
  score: MelodyScore;
  suggestions: string[];
}
```

### Evaluator本体

```typescript
export class MelodyEvaluator {
  evaluate(
    motif: MotifData,
    phrase: MotifData,
    energy = 50
  ): MelodyEvaluationResult {
    const memorability = this.evaluateMemorability(phrase);
    const motifConsistency = this.evaluateMotifConsistency(motif, phrase);
    const contour = this.evaluateContour(phrase);
    const rhythmVariety = this.evaluateRhythmVariety(phrase);
    const tensionRelease = this.evaluateTensionRelease(phrase);
    const singability = this.evaluateSingability(phrase);
    const repetitionBalance = this.evaluateRepetitionBalance(motif, phrase);
    const energyMatch = this.evaluateEnergyMatch(phrase, energy);

    const overall =
      memorability * 0.25 +
      motifConsistency * 0.20 +
      contour * 0.15 +
      rhythmVariety * 0.10 +
      tensionRelease * 0.10 +
      singability * 0.10 +
      repetitionBalance * 0.05 +
      energyMatch * 0.05;

    return {
      score: {
        overall,
        memorability,
        motifConsistency,
        contour,
        rhythmVariety,
        tensionRelease,
        singability,
        repetitionBalance,
        energyMatch
      },
      suggestions: this.generateSuggestions({
        memorability,
        motifConsistency,
        contour,
        rhythmVariety,
        tensionRelease,
        singability,
        repetitionBalance,
        energyMatch
      })
    };
  }

  private evaluateMemorability(
    phrase: MotifData
  ): number {
    const pitches = phrase.notes.map(n => n.pitch);
    const unique = new Set(pitches).size;
    const complexity = unique / pitches.length;
    return Math.max(0, 100 - complexity * 100);
  }

  private evaluateMotifConsistency(
    motif: MotifData,
    phrase: MotifData
  ): number {
    const motifPitches = motif.notes.map(n => n.pitch);
    const phrasePitches = phrase.notes.map(n => n.pitch);
    let matches = 0;

    for (const pitch of motifPitches) {
      if (phrasePitches.includes(pitch)) {
        matches++;
      }
    }

    return (matches / motifPitches.length) * 100;
  }

  private evaluateContour(
    phrase: MotifData
  ): number {
    let changes = 0;
    let previous = 0;

    for (let i = 1; i < phrase.notes.length; i++) {
      const diff = phrase.notes[i].pitch - phrase.notes[i - 1].pitch;
      const sign = Math.sign(diff);

      if (previous !== 0 && sign !== previous) {
        changes++;
      }
      previous = sign;
    }

    return Math.min(100, changes * 15);
  }

  private evaluateRhythmVariety(
    phrase: MotifData
  ): number {
    const durations = phrase.notes.map(n => n.duration);
    const unique = new Set(durations).size;
    return Math.min(100, unique * 20);
  }

  private evaluateSingability(
    phrase: MotifData
  ): number {
    let penalty = 0;

    for (let i = 1; i < phrase.notes.length; i++) {
      const leap = Math.abs(
        phrase.notes[i].pitch - phrase.notes[i - 1].pitch
      );

      if (leap > 12) {
        penalty += 15;
      } else if (leap > 7) {
        penalty += 5;
      }
    }

    return Math.max(0, 100 - penalty);
  }

  private evaluateEnergyMatch(
    phrase: MotifData,
    energy: number
  ): number {
    const pitches = phrase.notes.map(n => n.pitch);
    const range = Math.max(...pitches) - Math.min(...pitches);
    const expected = energy / 4;

    return Math.max(0, 100 - Math.abs(range - expected) * 2);
  }

  private evaluateTensionRelease(
    phrase: MotifData
  ): number {
    if (phrase.notes.length < 2) return 50;

    const last = phrase.notes[phrase.notes.length - 1].pitch;
    const beforeLast = phrase.notes[phrase.notes.length - 2].pitch;
    const resolution = Math.abs(last - beforeLast);
    return Math.max(0, 100 - resolution * 8);
  }

  private evaluateRepetitionBalance(
    motif: MotifData,
    phrase: MotifData
  ): number {
    const motifPitches = motif.notes.map(n => n.pitch).join(",");
    const phrasePitches = phrase.notes.map(n => n.pitch).join(",");
    const reuseRatio =
      motifPitches.length > 0
        ? Math.min(1, phrasePitches.split(motifPitches).length / 4)
        : 0;
    return Math.round(reuseRatio * 100);
  }

  private generateSuggestions(
    score: Omit<MelodyScore, "overall">
  ): string[] {
    const result: string[] = [];

    if (score.memorability < 60) {
      result.push("モチーフを簡略化");
    }
    if (score.rhythmVariety < 40) {
      result.push("リズム変奏を追加");
    }
    if (score.contour < 50) {
      result.push("上昇下降の対比を増加");
    }
    if (score.singability < 60) {
      result.push("跳躍を減らす");
    }

    return result;
  }
}
```

### AutoImproveNode連携例

```typescript
if (score.rhythmVariety < 40) {
  phrase = variationNode.process(phrase, {
    density: 0.3,
    swingRatio: 0.55
  });
}
```

### K-Music-Graph完成形

```text
Motif
  ↓
Variation
  ↓
Phrase
  ↓
MelodyEvaluator
  ├ Memorability
  ├ MotifConsistency
  ├ Contour
  ├ RhythmVariety
  ├ Singability
  ├ EnergyMatch
  ↓
AutoImprove
  ↓
Phrase
```

RPG向けでは、**Memorability / MotifConsistency / Contour** の3指標を重めに評価する運用が有効です。

## 複数音源を組み込む

結論として、K-Music-Graphでは**複数音源の組み込みを前提**にするのが有効です。  
ただし、楽器ごとに専用ノードを増やすのではなく、汎用的なInstrumentレイヤーで管理します。

```text
Piano Node
Guitar Node
Violin Node
Trumpet Node
...
```

のようなノード増殖は避け、次の設計を推奨します。

### Instrument Definition型

```typescript
export interface InstrumentDefinition {
  id: string;
  name: string;

  gmProgram?: number;

  minMidi: number;
  maxMidi: number;

  category:
    | "Piano"
    | "Guitar"
    | "Bass"
    | "Strings"
    | "Brass"
    | "Woodwind"
    | "Accordion"
    | "Percussion"
    | "Synth";

  roles: InstrumentRole[];
}
```

### GM対応例

```typescript
export const Instruments = {
  Piano: {
    gmProgram: 0
  },
  AcousticGuitar: {
    gmProgram: 24
  },
  Violin: {
    gmProgram: 40
  },
  Trumpet: {
    gmProgram: 56
  },
  Accordion: {
    gmProgram: 21
  },
  Flute: {
    gmProgram: 73
  }
};
```

### ノードは1つに集約

```text
Instrument ノード
  Instrument: [ Violin ▼ ]
  Role:       [ Main Melody ▼ ]
```

```text
NoteSequence
  ↓
Violin
  ↓
Audio
```

### Arrangement Layerで自動割当

既存ロール（Main Melody / Counter Melody / Harmony / Bass / Drums）へ、AIまたはプリセットで楽器を割り当てます。

町BGMの例:

```text
Main Melody = Flute
Counter     = Violin
Harmony     = Accordion
Bass        = Acoustic Bass
Drums       = Brush Kit
```

ボス戦の例:

```text
Main Melody = Violin
Counter     = Trumpet
Harmony     = String Ensemble
Bass        = Contrabass
Drums       = Timpani
```

### RPGプリセット例

```typescript
export const RPGInstrumentPresets = {
  MedievalTown: {
    melody: "Flute",
    counter: "Violin",
    harmony: "Accordion",
    bass: "AcousticBass"
  },
  JRPGBattle: {
    melody: "Trumpet",
    counter: "Strings",
    harmony: "StringsPad",
    bass: "ElectricBass",
    drums: "RockKit"
  },
  FinalBoss: {
    melody: "Violin",
    counter: "Trumpet",
    harmony: "Choir",
    bass: "Contrabass",
    drums: "EpicPercussion"
  }
} as const;
```

### K-Music-Graph独自の発展（Energy連動オーケストレーション）

```text
Melody
  ↓
Orchestrator
  ↓
Instrument Assignment
```

```text
Energy 20  -> Flute / Piano
Energy 60  -> Violin / Strings
Energy 100 -> Trumpet / Choir / Epic Brass
```

### 推奨ノード構成

```text
Motif
  ↓
Variation
  ↓
Phrase
  ↓
Orchestrator
  ↓
Instrument Assignment
  ├ Piano
  ├ Guitar
  ├ Bass
  ├ Violin
  ├ Viola
  ├ Cello
  ├ Trumpet
  ├ Trombone
  ├ Horn
  ├ Flute
  ├ Clarinet
  ├ Accordion
  ├ Choir
  └ Drums
  ↓
Mixer
```

### Instrument Registry推奨

K-Music-Graphでは、次を登録できる**Instrument Registry**を初期実装しておくと拡張性が高くなります。

```text
GM 128音色
+ Drum Kit
+ 独自オーケストラ音源
```

これにより、同じメロディでも自動オーケストレーションで曲調を大きく変えられます。

```text
和風の町    -> Shakuhachi / Koto / Shamisen
雪山のボス  -> Strings / Choir / Trumpet / Timpani
```

## GM音色一覧を追加

K-Music-Graphに組み込む場合、GM(Level 1)音色を**Instrument Registry**として保持すると扱いやすくなります。

### 型定義

```typescript
export interface GMInstrument {
  program: number;
  name: string;
  category: GMCategory;
}

export type GMCategory =
  | "Piano"
  | "ChromaticPercussion"
  | "Organ"
  | "Guitar"
  | "Bass"
  | "Strings"
  | "Ensemble"
  | "Brass"
  | "Reed"
  | "Pipe"
  | "SynthLead"
  | "SynthPad"
  | "SynthEffects"
  | "Ethnic"
  | "Percussive"
  | "SoundEffects";
```

### Piano (0-7)

```text
0  Acoustic Grand Piano
1  Bright Acoustic Piano
2  Electric Grand Piano
3  Honky-tonk Piano
4  Electric Piano 1
5  Electric Piano 2
6  Harpsichord
7  Clavi
```

### Chromatic Percussion (8-15)

```text
8   Celesta
9   Glockenspiel
10  Music Box
11  Vibraphone
12  Marimba
13  Xylophone
14  Tubular Bells
15  Dulcimer
```

### Organ (16-23)

```text
16 Drawbar Organ
17 Percussive Organ
18 Rock Organ
19 Church Organ
20 Reed Organ
21 Accordion
22 Harmonica
23 Tango Accordion
```

### Guitar (24-31)

```text
24 Acoustic Guitar (nylon)
25 Acoustic Guitar (steel)
26 Electric Guitar (jazz)
27 Electric Guitar (clean)
28 Electric Guitar (muted)
29 Overdriven Guitar
30 Distortion Guitar
31 Guitar Harmonics
```

### Bass (32-39)

```text
32 Acoustic Bass
33 Electric Bass (finger)
34 Electric Bass (pick)
35 Fretless Bass
36 Slap Bass 1
37 Slap Bass 2
38 Synth Bass 1
39 Synth Bass 2
```

### Strings (40-47)

```text
40 Violin
41 Viola
42 Cello
43 Contrabass
44 Tremolo Strings
45 Pizzicato Strings
46 Orchestral Harp
47 Timpani
```

### Ensemble (48-55)

```text
48 String Ensemble 1
49 String Ensemble 2
50 Synth Strings 1
51 Synth Strings 2
52 Choir Aahs
53 Voice Oohs
54 Synth Voice
55 Orchestra Hit
```

### Brass (56-63)

```text
56 Trumpet
57 Trombone
58 Tuba
59 Muted Trumpet
60 French Horn
61 Brass Section
62 Synth Brass 1
63 Synth Brass 2
```

### Reed (64-71)

```text
64 Soprano Sax
65 Alto Sax
66 Tenor Sax
67 Baritone Sax
68 Oboe
69 English Horn
70 Bassoon
71 Clarinet
```

### Pipe (72-79)

```text
72 Piccolo
73 Flute
74 Recorder
75 Pan Flute
76 Blown Bottle
77 Shakuhachi
78 Whistle
79 Ocarina
```

### Synth Lead (80-87)

```text
80 Lead 1 (square)
81 Lead 2 (sawtooth)
82 Lead 3 (calliope)
83 Lead 4 (chiff)
84 Lead 5 (charang)
85 Lead 6 (voice)
86 Lead 7 (fifths)
87 Lead 8 (bass+lead)
```

### Synth Pad (88-95)

```text
88 Pad 1 (new age)
89 Pad 2 (warm)
90 Pad 3 (polysynth)
91 Pad 4 (choir)
92 Pad 5 (bowed)
93 Pad 6 (metallic)
94 Pad 7 (halo)
95 Pad 8 (sweep)
```

### Ethnic (104-111)

RPG向けで特に使いやすいカテゴリです。

```text
104 Sitar
105 Banjo
106 Shamisen
107 Koto
108 Kalimba
109 Bagpipe
110 Fiddle
111 Shanai
```

### RPG向けおすすめGM音色

町:

```text
Melody   : 73 Flute
Counter  : 40 Violin
Harmony  : 21 Accordion
Bass     : 32 Acoustic Bass
```

フィールド:

```text
Melody   : 73 Flute
Counter  : 40 Violin
Harmony  : 48 String Ensemble 1
Bass     : 32 Acoustic Bass
```

通常戦闘:

```text
Melody   : 56 Trumpet
Counter  : 40 Violin
Harmony  : 48 String Ensemble 1
Bass     : 33 Electric Bass
```

ボス戦:

```text
Melody   : 40 Violin
Counter  : 60 French Horn
Harmony  : 52 Choir Aahs
Bass     : 43 Contrabass
```

和風RPG:

```text
Melody   : 77 Shakuhachi
Counter  : 107 Koto
Harmony  : 106 Shamisen
Bass     : 43 Contrabass
```

### Instrument Registry完成形

```typescript
export interface InstrumentAssignment {
  melody: number;
  counter: number;
  harmony: number;
  bass: number;
  drums: string;
}

export const RPGPresets = {
  Town: {
    melody: 73,
    counter: 40,
    harmony: 21,
    bass: 32
  },
  Boss: {
    melody: 40,
    counter: 60,
    harmony: 52,
    bass: 43
  },
  Oriental: {
    melody: 77,
    counter: 107,
    harmony: 106,
    bass: 43
  }
} as const;
```

自然言語入力が「和風の雪国の町」の場合、次のような自動割り当てを狙えます。

```text
Melody  = Shakuhachi (77)
Counter = Koto (107)
Harmony = Shamisen (106)
Bass    = Contrabass (43)
```

## ドラムキット一覧も追加

K-Music-Graphでは、**GM Drum Map**に加えて**Drum Kit Preset**を持つ設計が有効です。

```text
GM Drum Note
  ↓
Drum Kit
  ↓
Drum Pattern
  ↓
Drum Generator
```

### Drum Kit型

```typescript
export interface DrumKit {
  name: string;
  kick: number[];
  snare: number[];
  closedHat: number[];
  openHat: number[];
  crash: number[];
  ride: number[];
  tomLow: number[];
  tomMid: number[];
  tomHigh: number[];
}
```

### GM標準キット

#### Standard Kit

```typescript
export const StandardKit: DrumKit = {
  name: "Standard",
  kick: [35, 36],
  snare: [38, 40],
  closedHat: [42],
  openHat: [46],
  crash: [49, 57],
  ride: [51, 59],
  tomLow: [41, 45],
  tomMid: [47, 48],
  tomHigh: [50]
};
```

#### Rock Kit（アクション向き）

```typescript
export const RockKit: DrumKit = {
  name: "Rock",
  kick: [36],
  snare: [38],
  closedHat: [42],
  openHat: [46],
  crash: [49],
  ride: [51],
  tomLow: [41],
  tomMid: [47],
  tomHigh: [50]
};
```

用途:

```text
Battle
Action
Boss
```

#### Orchestral Kit（RPG向け）

```typescript
export const OrchestralKit: DrumKit = {
  name: "Orchestral",
  kick: [36],
  snare: [38],
  closedHat: [],
  openHat: [],
  crash: [49],
  ride: [51],
  tomLow: [41],
  tomMid: [47],
  tomHigh: [50]
};
```

実際には次をレイヤー追加します。

```text
Timpani
Bass Drum
Suspended Cymbal
```

#### Epic Kit（ボス戦向き）

```typescript
export const EpicKit: DrumKit = {
  name: "Epic",
  kick: [36],
  snare: [38],
  closedHat: [42],
  openHat: [46],
  crash: [49, 57],
  ride: [51],
  tomLow: [41],
  tomMid: [47],
  tomHigh: [50]
};
```

利用:

```text
Kick
Snare
Crash
Tom
```

#### Taiko Kit（GM互換代替）

```typescript
export const TaikoKit: DrumKit = {
  name: "Taiko",
  kick: [41],
  snare: [43],
  closedHat: [],
  openHat: [],
  crash: [49],
  ride: [],
  tomLow: [41],
  tomMid: [47],
  tomHigh: [50]
};
```

用途:

```text
和風
神話
ラスボス
```

#### Hybrid Kit（最近のJRPG向け）

```typescript
export const HybridKit: DrumKit = {
  name: "Hybrid",
  kick: [36],
  snare: [38],
  closedHat: [42],
  openHat: [46],
  crash: [49],
  ride: [51],
  tomLow: [41],
  tomMid: [47],
  tomHigh: [50]
};
```

組み合わせ:

```text
Rock + Orchestra + Choir
```

### プリセット対応

Town:

```typescript
drumKit = null;
```

または

```text
Tambourine程度
```

Field:

```typescript
drumKit = StandardKit;
```

Battle:

```typescript
drumKit = RockKit;
```

Boss:

```typescript
drumKit = EpicKit;
```

FinalBoss:

```typescript
drumKit = HybridKit;
// or TaikoKit
```

### K-Music-Graph用型

```typescript
export const DrumKits = {
  Standard: StandardKit,
  Rock: RockKit,
  Orchestra: OrchestralKit,
  Epic: EpicKit,
  Taiko: TaikoKit,
  Hybrid: HybridKit
} as const;
```

### Arrangementへの統合

```typescript
export interface ArrangementPreset {
  melody: number;
  counter: number;
  harmony: number;
  bass: number;
  drumKit: keyof typeof DrumKits;
}
```

ボス戦:

```typescript
{
  melody: 40, // Violin
  counter: 60, // Horn
  harmony: 52, // Choir
  bass: 43, // Contrabass
  drumKit: "Epic"
}
```

ラスボス:

```typescript
{
  melody: 40,
  counter: 56,
  harmony: 52,
  bass: 43,
  drumKit: "Hybrid"
}
```

### 最終構造

```text
MusicIntent
  ↓
ArrangementPreset
  ├ Melody Instrument
  ├ Counter Instrument
  ├ Harmony Instrument
  ├ Bass Instrument
  └ Drum Kit
  ↓
Instrument Assignment
  ↓
MIDI
```

ここまで実装できると、K-Music-Graphは次の要素を統合したRPG/アクション向け作曲基盤になります。

```text
GM128音色
+ GM Drum Kit
+ Humanize
+ Variation
+ MelodyEvaluator
```

## ベロシティと人間味を追加

打ち込み感を減らすには、次の順で処理するのが効果的です。

```text
GM音色
  ↓
DrumKit
  ↓
Velocity
  ↓
Humanize
  ↓
MIDI
```

### Velocity Layer

まず全ノートへベロシティカーブを適用します。

共通型:

```typescript
export interface VelocityProfile {
  min: number;
  max: number;
  accent: number;
  random: number;
}
```

楽器別プリセット:

```typescript
export const PianoVelocity: VelocityProfile = {
  min: 60,
  max: 110,
  accent: 15,
  random: 8
};

export const ViolinVelocity: VelocityProfile = {
  min: 75,
  max: 115,
  accent: 10,
  random: 4
};

export const TrumpetVelocity: VelocityProfile = {
  min: 85,
  max: 127,
  accent: 15,
  random: 3
};

export const BassVelocity: VelocityProfile = {
  min: 80,
  max: 120,
  accent: 12,
  random: 5
};

export const DrumVelocity: VelocityProfile = {
  min: 70,
  max: 127,
  accent: 20,
  random: 10
};
```

拍アクセント(4/4):

```text
1拍目 = 強
2拍目 = 弱
3拍目 = 中
4拍目 = 弱
```

```typescript
const BeatAccent = [1.0, 0.8, 0.9, 0.8] as const;
velocity = base * BeatAccent[beat];
```

結果イメージ:

```text
110 88 99 88
```

### Phrase Dynamics

フレーズ全体の抑揚を別レイヤーで加えます。

4小節:

```text
90 100 110 120
```

8小節:

```text
90 95 100 105 110 115 120 125
```

```typescript
export type PhraseShape =
  | "Flat"
  | "Crescendo"
  | "Diminuendo"
  | "Arch";
```

### Humanize Layer

次に人間味を追加します。

Timing:

```text
1.000 2.000 3.000
↓
0.994 2.012 2.997
```

```typescript
export interface TimingHumanize {
  maxMs: number;
}
```

Duration:

```text
1.000
↓
0.985 1.023
```

```typescript
export interface DurationHumanize {
  percent: number;
}
```

Velocity:

```text
100 100 100
↓
97 103 99
```

```typescript
export interface VelocityHumanize {
  random: number;
}
```

楽器別Humanize例:

```typescript
export const HumanizePresets = {
  Piano: {
    timingMs: 12,
    velocityRandom: 10,
    durationRandom: 5
  },
  Violin: {
    timingMs: 6,
    velocityRandom: 4,
    durationRandom: 2
  },
  Accordion: {
    timingMs: 15,
    velocityRandom: 8,
    durationRandom: 6
  },
  Drums: {
    timingMs: 4,
    velocityRandom: 12,
    durationRandom: 0
  }
} as const;
```

### Drum Humanize

ドラムは専用の強弱設計を推奨します。

```text
Kick   : 120 95 110 100
Snare  : 115 105 118 110
HiHat  : 80 70 85 75
```

### Energy連動

K-Music-GraphではEnergyで演奏揺れを制御できます。

```text
Energy 20  -> Timing ±15ms / Velocity ±10
Energy 100 -> Timing ±3ms  / Velocity ±3
```

```text
静かな町   -> ゆらぐ
ラスボス   -> タイト
```

### Arrangementへの統合

```typescript
export interface PerformanceProfile {
  velocity: VelocityProfile;
  timingHumanizeMs: number;
  durationHumanizePercent: number;
  phraseShape: PhraseShape;
}
```

### 最終構成

```text
Melody
  ↓
Velocity Generator
  ↓
Phrase Dynamics
  ↓
Humanize
  ├ Timing
  ├ Velocity
  ├ Duration
  └ Swing
  ↓
Instrument Assignment
  ↓
GM Instrument
  ↓
MIDI Export
```

RPG向け推奨プリセット:

```text
Town      : Humanize Strong
Field     : Humanize Medium
Battle    : Humanize Light
Boss      : Humanize Tight
FinalBoss : Humanize VeryTight
```

特に **Velocity Generator → Phrase Dynamics → Humanize** の順に適用すると、生成曲の印象が大きく向上します。

## 人間味の処理コードを実装

K-Music-Graphでは、Humanizeを単なるランダム処理ではなく、**Performance Humanizer**として統合実装します。

```text
Timing
Velocity
Duration
Phrase Dynamics
Swing
```

### 型定義

```typescript
export interface NoteData {
  pitch: number;
  velocity: number;
  startBeat: number;
  duration: number;
}

export type PhraseShape =
  | "Flat"
  | "Crescendo"
  | "Diminuendo"
  | "Arch";
```

```typescript
export interface HumanizeSettings {
  // タイミング揺らぎ
  timingMs: number;
  // ベロシティ揺らぎ
  velocityRandom: number;
  // 長さ揺らぎ
  durationRandomPercent: number;
  // Swing
  swingRatio: number;
  // フレーズ抑揚
  phraseShape: PhraseShape;
  // BPM
  bpm: number;
}
```

### Humanizer本体

```typescript
export class Humanizer {
  process(
    notes: NoteData[],
    settings: HumanizeSettings
  ): NoteData[] {
    let result = notes.map(n => ({ ...n }));

    result = this.applyPhraseDynamics(
      result,
      settings.phraseShape
    );

    result = this.applySwing(
      result,
      settings.swingRatio
    );

    result = this.applyTiming(
      result,
      settings.timingMs,
      settings.bpm
    );

    result = this.applyVelocity(
      result,
      settings.velocityRandom
    );

    result = this.applyDuration(
      result,
      settings.durationRandomPercent
    );

    return result;
  }

  private applyPhraseDynamics(
    notes: NoteData[],
    shape: PhraseShape
  ): NoteData[] {
    const count = notes.length;

    return notes.map((note, index) => {
      const t =
        count <= 1
          ? 0
          : index / (count - 1);

      let scale = 1;

      switch (shape) {
        case "Crescendo":
          scale = 0.8 + t * 0.4;
          break;

        case "Diminuendo":
          scale = 1.2 - t * 0.4;
          break;

        case "Arch":
          scale =
            0.8 +
            Math.sin(Math.PI * t) * 0.4;
          break;
      }

      return {
        ...note,
        velocity: Math.max(
          1,
          Math.min(
            127,
            Math.round(note.velocity * scale)
          )
        )
      };
    });
  }

  private applySwing(
    notes: NoteData[],
    ratio: number
  ): NoteData[] {
    if (ratio <= 0.5) {
      return notes;
    }

    return notes.map(note => {
      const beat = Math.floor(note.startBeat);
      const local = note.startBeat - beat;
      const isOffBeat =
        Math.abs(local - 0.5) < 0.01;

      if (!isOffBeat) {
        return note;
      }

      return {
        ...note,
        startBeat: beat + ratio
      };
    });
  }

  private applyTiming(
    notes: NoteData[],
    timingMs: number,
    bpm: number
  ): NoteData[] {
    const msPerBeat = 60000 / bpm;

    return notes.map(note => {
      const offsetMs =
        (Math.random() * 2 - 1) * timingMs;

      return {
        ...note,
        startBeat:
          note.startBeat + offsetMs / msPerBeat
      };
    });
  }

  private applyVelocity(
    notes: NoteData[],
    randomRange: number
  ): NoteData[] {
    return notes.map(note => {
      const offset = Math.round(
        (Math.random() * 2 - 1) * randomRange
      );

      return {
        ...note,
        velocity: Math.max(
          1,
          Math.min(127, note.velocity + offset)
        )
      };
    });
  }

  private applyDuration(
    notes: NoteData[],
    percent: number
  ): NoteData[] {
    return notes.map(note => {
      const rate =
        1 +
        ((Math.random() * 2 - 1) * percent) /
          100;

      return {
        ...note,
        duration: note.duration * rate
      };
    });
  }
}
```

### RPG用プリセット

```typescript
export const HumanizePresets = {
  Town: {
    bpm: 90,
    timingMs: 15,
    velocityRandom: 10,
    durationRandomPercent: 6,
    swingRatio: 0.56,
    phraseShape: "Arch"
  },
  Field: {
    bpm: 110,
    timingMs: 10,
    velocityRandom: 6,
    durationRandomPercent: 4,
    swingRatio: 0.54,
    phraseShape: "Arch"
  },
  Battle: {
    bpm: 140,
    timingMs: 5,
    velocityRandom: 6,
    durationRandomPercent: 2,
    swingRatio: 0.50,
    phraseShape: "Crescendo"
  },
  Boss: {
    bpm: 160,
    timingMs: 3,
    velocityRandom: 4,
    durationRandomPercent: 1,
    swingRatio: 0.52,
    phraseShape: "Crescendo"
  },
  FinalBoss: {
    bpm: 180,
    timingMs: 2,
    velocityRandom: 3,
    durationRandomPercent: 1,
    swingRatio: 0.51,
    phraseShape: "Arch"
  }
} as const;
```

### K-Music-Graphへの統合

```text
Motif
  ↓
VariationNode
  ↓
PhraseGenerator
  ↓
VelocityGenerator
  ↓
Humanizer
  ├ PhraseDynamics
  ├ Swing
  ├ Timing
  ├ Velocity
  └ Duration
  ↓
InstrumentAssignment
  ↓
MIDIExport
```

この構成で、メロディ・ベース・ドラム全体に自然な揺らぎと抑揚を付与できます。

## 楽器ごとに揺らぎを変える

全楽器を同一Humanize設定で処理せず、楽器特性ごとに揺らぎを変える設計を推奨します。

```text
ピアノ        -> 揺れやすい
ドラム        -> タイト
ストリングス  -> ピッチも揺れる
ブラス        -> アタックが遅れる
```

### InstrumentPerformanceProfile

```typescript
export interface InstrumentPerformanceProfile {
  timingMs: number;
  velocityRandom: number;
  durationRandomPercent: number;
  swingRatio: number;
  pitchDriftCent: number;
  attackDelayMs: number;
  releaseRandomMs: number;
}
```

### 楽器別プロファイル

```typescript
export const PianoProfile: InstrumentPerformanceProfile = {
  timingMs: 12,
  velocityRandom: 10,
  durationRandomPercent: 6,
  swingRatio: 0.55,
  pitchDriftCent: 0,
  attackDelayMs: 0,
  releaseRandomMs: 20
};

export const ViolinProfile: InstrumentPerformanceProfile = {
  timingMs: 6,
  velocityRandom: 4,
  durationRandomPercent: 3,
  swingRatio: 0.52,
  pitchDriftCent: 8,
  attackDelayMs: 15,
  releaseRandomMs: 30
};

export const CelloProfile: InstrumentPerformanceProfile = {
  timingMs: 8,
  velocityRandom: 5,
  durationRandomPercent: 4,
  swingRatio: 0.52,
  pitchDriftCent: 5,
  attackDelayMs: 20,
  releaseRandomMs: 40
};

export const TrumpetProfile: InstrumentPerformanceProfile = {
  timingMs: 4,
  velocityRandom: 3,
  durationRandomPercent: 2,
  swingRatio: 0.50,
  pitchDriftCent: 2,
  attackDelayMs: 12,
  releaseRandomMs: 10
};

export const HornProfile: InstrumentPerformanceProfile = {
  timingMs: 8,
  velocityRandom: 5,
  durationRandomPercent: 3,
  swingRatio: 0.50,
  pitchDriftCent: 4,
  attackDelayMs: 30,
  releaseRandomMs: 20
};

export const AccordionProfile: InstrumentPerformanceProfile = {
  timingMs: 18,
  velocityRandom: 12,
  durationRandomPercent: 8,
  swingRatio: 0.58,
  pitchDriftCent: 0,
  attackDelayMs: 10,
  releaseRandomMs: 40
};

export const FluteProfile: InstrumentPerformanceProfile = {
  timingMs: 10,
  velocityRandom: 6,
  durationRandomPercent: 5,
  swingRatio: 0.55,
  pitchDriftCent: 6,
  attackDelayMs: 25,
  releaseRandomMs: 20
};

export const DrumProfile: InstrumentPerformanceProfile = {
  timingMs: 3,
  velocityRandom: 12,
  durationRandomPercent: 0,
  swingRatio: 0.50,
  pitchDriftCent: 0,
  attackDelayMs: 0,
  releaseRandomMs: 0
};
```

### ピッチ揺らぎ（弦・管楽器向け）

```typescript
private applyPitchDrift(
  note: NoteData,
  cents: number
) {
  return {
    ...note,
    pitchBend: (Math.random() * 2 - 1) * cents
  };
}
```

### アタック遅延

```typescript
private applyAttackDelay(
  note: NoteData,
  attackMs: number,
  bpm: number
) {
  const beatMs = 60000 / bpm;

  return {
    ...note,
    startBeat: note.startBeat + attackMs / beatMs
  };
}
```

### 楽器別Humanizer

```typescript
export class InstrumentHumanizer {
  process(
    notes: NoteData[],
    profile: InstrumentPerformanceProfile
  ): NoteData[] {
    return notes.map(note => {
      note = applyTiming(note, profile.timingMs);
      note = applyVelocity(note, profile.velocityRandom);
      note = applyDuration(note, profile.durationRandomPercent);
      note = applyPitchDrift(note, profile.pitchDriftCent);
      return note;
    });
  }
}
```

### RPGプリセット適用例

```text
町:
  Flute      -> FluteProfile
  Accordion  -> AccordionProfile
  Violin     -> ViolinProfile

戦闘:
  Trumpet    -> TrumpetProfile
  Violin     -> ViolinProfile
  Drums      -> DrumProfile

ボス:
  Violin / Horn / Choir / Contrabass / Drums
  それぞれ別プロファイルを適用
```

### K-Music-Graph最終構造

```text
Melody
  ↓
Velocity Generator
  ↓
Phrase Dynamics
  ↓
Humanizer
  ├ Piano
  ├ Violin
  ├ Cello
  ├ Trumpet
  ├ Horn
  ├ Accordion
  ├ Flute
  └ Drums
  ↓
MIDI Export
```

さらに、`GM Program -> InstrumentProfile -> HumanizeProfile` を自動解決するInstrument Registryを用意すると、楽器追加時の運用負荷を下げられます。

## 楽器別設定をJSON化

`GM Program -> Instrument Registry -> Instrument Profile -> Humanize -> Arrangement` をデータドリブンで接続するため、楽器設定のJSON化を推奨します。

### Instrument Registry JSON例

```json
{
  "40": {
    "name": "Violin",
    "category": "Strings",
    "midiRange": {
      "min": 55,
      "max": 103,
      "preferredMin": 62,
      "preferredMax": 93
    },
    "humanize": {
      "timingMs": 6,
      "velocityRandom": 4,
      "durationRandomPercent": 3,
      "swingRatio": 0.52,
      "pitchDriftCent": 8,
      "attackDelayMs": 15,
      "releaseRandomMs": 30
    },
    "velocity": {
      "min": 75,
      "max": 115,
      "accent": 10
    },
    "role": ["Melody", "Counter"]
  },
  "56": {
    "name": "Trumpet",
    "category": "Brass",
    "midiRange": {
      "min": 58,
      "max": 94,
      "preferredMin": 65,
      "preferredMax": 89
    },
    "humanize": {
      "timingMs": 4,
      "velocityRandom": 3,
      "durationRandomPercent": 2,
      "swingRatio": 0.5,
      "pitchDriftCent": 2,
      "attackDelayMs": 12,
      "releaseRandomMs": 10
    },
    "velocity": {
      "min": 85,
      "max": 127,
      "accent": 15
    },
    "role": ["Melody", "BrassLead"]
  },
  "21": {
    "name": "Accordion",
    "category": "Organ",
    "midiRange": {
      "min": 41,
      "max": 96,
      "preferredMin": 53,
      "preferredMax": 84
    },
    "humanize": {
      "timingMs": 18,
      "velocityRandom": 12,
      "durationRandomPercent": 8,
      "swingRatio": 0.58,
      "pitchDriftCent": 0,
      "attackDelayMs": 10,
      "releaseRandomMs": 40
    },
    "velocity": {
      "min": 60,
      "max": 105,
      "accent": 10
    },
    "role": ["Harmony", "Pad"]
  },
  "73": {
    "name": "Flute",
    "category": "Pipe",
    "midiRange": {
      "min": 60,
      "max": 96,
      "preferredMin": 67,
      "preferredMax": 91
    },
    "humanize": {
      "timingMs": 10,
      "velocityRandom": 6,
      "durationRandomPercent": 5,
      "swingRatio": 0.55,
      "pitchDriftCent": 6,
      "attackDelayMs": 25,
      "releaseRandomMs": 20
    },
    "velocity": {
      "min": 65,
      "max": 110,
      "accent": 8
    },
    "role": ["Melody"]
  }
}
```

### Drum Kitは別管理（Channel 10）

```json
{
  "EpicKit": {
    "type": "DrumKit",
    "humanize": {
      "timingMs": 3,
      "velocityRandom": 12,
      "durationRandomPercent": 0,
      "swingRatio": 0.5
    },
    "notes": {
      "kick": [35, 36],
      "snare": [38, 40],
      "closedHat": [42],
      "openHat": [46],
      "crash": [49, 57],
      "ride": [51],
      "lowTom": [41],
      "midTom": [47],
      "highTom": [50]
    },
    "velocity": {
      "kick": {
        "min": 95,
        "max": 127
      },
      "snare": {
        "min": 90,
        "max": 122
      },
      "hihat": {
        "min": 60,
        "max": 95
      },
      "crash": {
        "min": 115,
        "max": 127
      }
    }
  }
}
```

### 単一設定ファイルへ統合

```json
{
  "instruments": {},
  "drumKits": {},
  "humanizePresets": {},
  "arrangementPresets": {},
  "scenePresets": {}
}
```

この形にしておくと、次の流れをJSON設定の差し替えだけで制御できます。

```text
Scene = Boss
  ↓
ArrangementPreset = EpicBoss
  ↓
Instrument Registry
  ↓
Humanize Profile
  ↓
MIDI生成
```

## 全楽器の設定を追加

GM128音色をすべて個別詳細で持つより、`GM Program -> Instrument Family -> Humanize Profile -> Range Profile` の継承構造にすると保守性が高くなります。

### 共通スキーマ

```json
{
  "program": 40,
  "name": "Violin",
  "category": "Strings",
  "range": {
    "minMidi": 55,
    "maxMidi": 103,
    "preferredMinMidi": 62,
    "preferredMaxMidi": 93
  },
  "humanize": {
    "timingMs": 6,
    "velocityRandom": 4,
    "durationRandomPercent": 3,
    "swingRatio": 0.52,
    "pitchDriftCent": 8,
    "attackDelayMs": 15,
    "releaseRandomMs": 30
  }
}
```

### Piano Family（Program 0-7）

```json
{
  "category": "Piano",
  "humanize": {
    "timingMs": 12,
    "velocityRandom": 10,
    "durationRandomPercent": 6,
    "swingRatio": 0.55,
    "pitchDriftCent": 0,
    "attackDelayMs": 0,
    "releaseRandomMs": 20
  },
  "range": {
    "minMidi": 21,
    "maxMidi": 108,
    "preferredMinMidi": 36,
    "preferredMaxMidi": 96
  }
}
```

代表音色:

```text
0 Acoustic Grand Piano
1 Bright Piano
2 Electric Grand Piano
3 Honky-tonk Piano
4 Electric Piano 1
5 Electric Piano 2
6 Harpsichord
7 Clavi
```

### Guitar Family（Program 24-31）

```json
{
  "category": "Guitar",
  "humanize": {
    "timingMs": 8,
    "velocityRandom": 8,
    "durationRandomPercent": 5,
    "swingRatio": 0.54,
    "pitchDriftCent": 0,
    "attackDelayMs": 5,
    "releaseRandomMs": 15
  },
  "range": {
    "minMidi": 40,
    "maxMidi": 88,
    "preferredMinMidi": 45,
    "preferredMaxMidi": 76
  }
}
```

### Bass Family（Program 32-39）

```json
{
  "category": "Bass",
  "humanize": {
    "timingMs": 6,
    "velocityRandom": 6,
    "durationRandomPercent": 3,
    "swingRatio": 0.5,
    "pitchDriftCent": 2,
    "attackDelayMs": 5,
    "releaseRandomMs": 10
  },
  "range": {
    "minMidi": 28,
    "maxMidi": 67,
    "preferredMinMidi": 28,
    "preferredMaxMidi": 52
  }
}
```

### Strings Family（Program 40-47）

```json
{
  "category": "Strings",
  "humanize": {
    "timingMs": 6,
    "velocityRandom": 4,
    "durationRandomPercent": 3,
    "swingRatio": 0.52,
    "pitchDriftCent": 8,
    "attackDelayMs": 15,
    "releaseRandomMs": 30
  },
  "range": {
    "minMidi": 36,
    "maxMidi": 103,
    "preferredMinMidi": 48,
    "preferredMaxMidi": 88
  }
}
```

対象:

```text
40 Violin
41 Viola
42 Cello
43 Contrabass
44 Tremolo Strings
45 Pizzicato Strings
46 Harp
47 Timpani
```

### Ensemble Family（Program 48-55）

```json
{
  "category": "Ensemble",
  "humanize": {
    "timingMs": 8,
    "velocityRandom": 3,
    "durationRandomPercent": 2,
    "swingRatio": 0.5,
    "pitchDriftCent": 5,
    "attackDelayMs": 20,
    "releaseRandomMs": 40
  }
}
```

### Brass Family（Program 56-63）

```json
{
  "category": "Brass",
  "humanize": {
    "timingMs": 4,
    "velocityRandom": 3,
    "durationRandomPercent": 2,
    "swingRatio": 0.5,
    "pitchDriftCent": 2,
    "attackDelayMs": 12,
    "releaseRandomMs": 10
  }
}
```

### Reed Family（Program 64-71）

```json
{
  "category": "Reed",
  "humanize": {
    "timingMs": 10,
    "velocityRandom": 6,
    "durationRandomPercent": 5,
    "swingRatio": 0.54,
    "pitchDriftCent": 5,
    "attackDelayMs": 20,
    "releaseRandomMs": 25
  }
}
```

### Pipe Family（Program 72-79）

```json
{
  "category": "Pipe",
  "humanize": {
    "timingMs": 10,
    "velocityRandom": 6,
    "durationRandomPercent": 5,
    "swingRatio": 0.55,
    "pitchDriftCent": 6,
    "attackDelayMs": 25,
    "releaseRandomMs": 20
  }
}
```

### Synth Lead（Program 80-87）

```json
{
  "category": "SynthLead",
  "humanize": {
    "timingMs": 2,
    "velocityRandom": 2,
    "durationRandomPercent": 1,
    "swingRatio": 0.5,
    "pitchDriftCent": 0,
    "attackDelayMs": 0,
    "releaseRandomMs": 0
  }
}
```

### Synth Pad（Program 88-95）

```json
{
  "category": "SynthPad",
  "humanize": {
    "timingMs": 4,
    "velocityRandom": 2,
    "durationRandomPercent": 2,
    "swingRatio": 0.5,
    "pitchDriftCent": 0,
    "attackDelayMs": 30,
    "releaseRandomMs": 60
  }
}
```

### Ethnic Family（Program 104-111）

和風RPGで重要なカテゴリです。

```json
{
  "category": "Ethnic",
  "humanize": {
    "timingMs": 15,
    "velocityRandom": 10,
    "durationRandomPercent": 8,
    "swingRatio": 0.57,
    "pitchDriftCent": 6,
    "attackDelayMs": 10,
    "releaseRandomMs": 40
  }
}
```

対象:

```text
104 Sitar
105 Banjo
106 Shamisen
107 Koto
108 Kalimba
109 Bagpipe
110 Fiddle
111 Shanai
```

### Drum Kit

```json
{
  "EpicKit": {
    "timingMs": 3,
    "velocityRandom": 12,
    "durationRandomPercent": 0,
    "swingRatio": 0.5,
    "kick": [35, 36],
    "snare": [38, 40],
    "closedHat": [42],
    "openHat": [46],
    "crash": [49, 57],
    "ride": [51],
    "tomLow": [41],
    "tomMid": [47],
    "tomHigh": [50]
  }
}
```

### 最終構成

```json
{
  "families": {},
  "instruments": {},
  "drumKits": {},
  "humanizePresets": {},
  "scenePresets": {},
  "arrangementPresets": {}
}
```

実運用では次の順で自動解決します。

```text
Scene
  ↓
Preset
  ↓
Instrument
  ↓
Family
  ↓
Humanize
```

まず16ファミリーを定義し、その上でGM個別音色をマッピングする方針が、拡張性と保守性のバランスに優れます。

## GM128音色を完全なJSON

GM128を完全JSON化することは可能ですが、`128音色 × 音域 × Humanize × Velocity × ロール` まで含めると非常に長大になります。  
K-Music-Graphでは、まず **GM128完全マッピングJSON** を持ち、Family設定を継承する構造が実用的です。

### GM128マッピングJSON（抜粋）

```json
{
  "0": { "name": "Acoustic Grand Piano", "category": "Piano" },
  "1": { "name": "Bright Acoustic Piano", "category": "Piano" },
  "2": { "name": "Electric Grand Piano", "category": "Piano" },
  "3": { "name": "Honky-tonk Piano", "category": "Piano" },
  "4": { "name": "Electric Piano 1", "category": "Piano" },
  "5": { "name": "Electric Piano 2", "category": "Piano" },
  "6": { "name": "Harpsichord", "category": "Piano" },
  "7": { "name": "Clavi", "category": "Piano" },
  "8": { "name": "Celesta", "category": "ChromaticPercussion" },
  "9": { "name": "Glockenspiel", "category": "ChromaticPercussion" },
  "10": { "name": "Music Box", "category": "ChromaticPercussion" },
  "11": { "name": "Vibraphone", "category": "ChromaticPercussion" },
  "12": { "name": "Marimba", "category": "ChromaticPercussion" },
  "13": { "name": "Xylophone", "category": "ChromaticPercussion" },
  "14": { "name": "Tubular Bells", "category": "ChromaticPercussion" },
  "15": { "name": "Dulcimer", "category": "ChromaticPercussion" }
}
```

### Family定義JSON（別管理）

```json
{
  "Piano": {
    "range": {
      "minMidi": 21,
      "maxMidi": 108,
      "preferredMinMidi": 36,
      "preferredMaxMidi": 96
    },
    "humanize": {
      "timingMs": 12,
      "velocityRandom": 10,
      "durationRandomPercent": 6,
      "swingRatio": 0.55
    }
  },
  "Strings": {
    "range": {
      "minMidi": 36,
      "maxMidi": 103,
      "preferredMinMidi": 48,
      "preferredMaxMidi": 88
    },
    "humanize": {
      "timingMs": 6,
      "velocityRandom": 4,
      "durationRandomPercent": 3,
      "swingRatio": 0.52
    }
  }
}
```

### K-Music-Graphでの実運用構成

```json
{
  "gmInstruments": {},
  "instrumentFamilies": {},
  "drumKits": {},
  "arrangementPresets": {},
  "humanizePresets": {},
  "scenePresets": {}
}
```

### 推奨: 3層構造

```text
GM128一覧
  +
Family定義
  +
Override定義
```

この構成なら、`Violin(40)` や `Trumpet(56)` だけ個別チューニングし、他は `Strings` / `Brass` を継承できます。

## 全音色の個別設定を生成

GM128全音色に対して、音域・Humanize・Velocity・役割・アーティキュレーションを完全展開することは可能です。  
ただしJSONは非常に大規模になるため、K-Music-Graphでは**自動生成スクリプト**で管理する方式を推奨します。

### 型定義

```typescript
export interface InstrumentProfile {
  program: number;
  name: string;
  category: string;
  range: {
    minMidi: number;
    maxMidi: number;
    preferredMinMidi: number;
    preferredMaxMidi: number;
  };
  velocity: {
    min: number;
    max: number;
    accent: number;
  };
  humanize: {
    timingMs: number;
    velocityRandom: number;
    durationRandomPercent: number;
    swingRatio: number;
    pitchDriftCent: number;
    attackDelayMs: number;
    releaseRandomMs: number;
  };
  roles: string[];
}
```

### ファミリー定義

```typescript
const Families = {
  Piano: {
    range: [21, 108],
    timingMs: 12,
    velocityRandom: 10
  },
  Guitar: {
    range: [40, 88],
    timingMs: 8,
    velocityRandom: 8
  },
  Bass: {
    range: [28, 67],
    timingMs: 6,
    velocityRandom: 6
  },
  Strings: {
    range: [36, 103],
    timingMs: 6,
    velocityRandom: 4
  },
  Brass: {
    range: [40, 94],
    timingMs: 4,
    velocityRandom: 3
  },
  Pipe: {
    range: [60, 96],
    timingMs: 10,
    velocityRandom: 6
  }
} as const;
```

### GM128から自動生成

```typescript
export function createInstrumentProfile(
  program: number,
  name: string,
  category: keyof typeof Families
): InstrumentProfile {
  const family = Families[category];

  return {
    program,
    name,
    category,
    range: {
      minMidi: family.range[0],
      maxMidi: family.range[1],
      preferredMinMidi: family.range[0] + 12,
      preferredMaxMidi: family.range[1] - 12
    },
    velocity: {
      min: 70,
      max: 120,
      accent: 10
    },
    humanize: {
      timingMs: family.timingMs,
      velocityRandom: family.velocityRandom,
      durationRandomPercent: 4,
      swingRatio: 0.52,
      pitchDriftCent: 3,
      attackDelayMs: 10,
      releaseRandomMs: 20
    },
    roles: []
  };
}
```

### 個別オーバーライド例

```json
{
  "40": {
    "name": "Violin",
    "range": {
      "minMidi": 55,
      "maxMidi": 103,
      "preferredMinMidi": 62,
      "preferredMaxMidi": 93
    },
    "humanize": {
      "timingMs": 6,
      "velocityRandom": 4,
      "durationRandomPercent": 3,
      "swingRatio": 0.52,
      "pitchDriftCent": 8
    }
  },
  "56": {
    "name": "Trumpet",
    "humanize": {
      "timingMs": 4,
      "velocityRandom": 3,
      "durationRandomPercent": 2,
      "swingRatio": 0.5,
      "pitchDriftCent": 2
    }
  }
}
```

### K-Music-Graph推奨構造

```text
GM128 Registry
  ↓
Family Profile
  ↓
Instrument Override
  ↓
Velocity Profile
  ↓
Humanize Profile
  ↓
Arrangement
```

実務では次の構成が最も保守しやすくなります。

```text
GM Program 0-127
  ↓
16ファミリー設定
  ↓
主要30音色だけ個別設定
```

## 関連ドキュメント

- [MusicGraph](../index.md)
- [ゲームBGMの作成](./ゲームBGMの作成.md)
- [ゲームBGMの作成手順](./ゲームBGMの作成手順.md)
- [ゲームBGMの作成手順（アクションゲーム）](./ゲームBGMの作成手順（アクションゲーム）.md)
