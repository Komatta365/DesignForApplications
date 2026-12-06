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

この文書は、作曲者とサウンドデザイナー向けの完成版RPG作曲手順です。詳細なシーン別手順は「[ゲームBGMの作成手順（RPG）](./ゲームBGMの作成手順（RPG）.md)」、実装ノードは「[02_K-Music-Graph実装仕様](./02_K-Music-Graph実装仕様.md)」、シリアライズ形式は「[03_K-Music-Graph_JSONSchema](./03_K-Music-Graph_JSONSchema.md)」を参照します。

## 目次

- [1. RPG音楽の考え方](#1-rpg音楽の考え方)
- [2. シーン定義](#2-シーン定義)
- [3. 感情設計](#3-感情設計)
- [4. 世界観テーマ設計](#4-世界観テーマ設計)
- [5. モチーフ設計](#5-モチーフ設計)
- [6. 探索BGM](#6-探索bgm)
- [7. ダンジョンBGM](#7-ダンジョンbgm)
- [8. 戦闘BGM](#8-戦闘bgm)
- [9. ハーモニー](#9-ハーモニー)
- [10. オーケストレーション](#10-オーケストレーション)
- [11. 変奏](#11-変奏)
- [12. Adaptive Music](#12-adaptive-music)
- [13. チェックリスト](#13-チェックリスト)

## 1. RPG音楽の考え方

RPGの楽曲は、作品全体でテーマを共有し、シーンごとに変奏することが重要です。

```text
作品テーマ
  ├─ 主人公テーマ
  ├─ 敵勢力テーマ
  ├─ 地域テーマ
  └─ ラスボステーマ

作品テーマ
  ↓
町 / 探索 / ダンジョン / 戦闘 / ボス
```

### 1.1 テーマ性

テーマは曲ごとに再作成せず、長い作品の中で繰り返し認識できるモチーフとして管理します。

### 1.2 記憶に残る旋律

4～8音の短いモチーフから始めます。跳躍、リズム、反復、終止を明確にして、プレイヤーが聴き分けられる旋律へ展開します。

### 1.3 シーンとの結び付き

楽曲単体ではなく、町、フィールド、ダンジョン、戦闘の再生状態との関係を先に決めます。

## 2. シーン定義

| シーン | 感情 | 代表的なRole |
|---|---|---|
| 町 | 安心、生活、懐かしさ | Theme、会話、Loop |
| フィールド | 冒険、移動、広大さ | Main Theme、環境レイヤー |
| 掃索 | 静けさ、好奇心、緊張 | Ambient、変奏、Section遷移 |
| ダンジョン | 不安、孤独、静寂 | Drone、Tension、Mystery |
| 戦闘 | 危険、速度、集中 | BuildUp、Main、Climax |
| ボス | 威圧、対決、変化 | Boss Theme、Phase変化 |
| ラスボス | 世界規模、決意、悲劇 | 各テーマ統合、最終Phase |
| エンディング | 成立、余韻、解放 | Theme再提示、持続解決 |

## 3. 感情設計

作曲前にMusicIntentへ感情を変換します。

```typescript
interface RPGMusicIntent {
  scene: "Town" | "Field" | "Exploration" | "Dungeon" | "Battle" | "Boss" | "FinalBoss" | "Ending";
  mood: string;
  energy: number;
  tension: number;
  complexity: number;
  loopPriority: boolean;
}
```

- `Mood`: 明るい、暗い、懐かしい、不安、荘厳
- `Energy`: 静的からクライマックスまでの力
- `Tension`: 危険や不協和の強度
- `Complexity`: 主旋律と伴奏の密度

例:

```text
敵なし探索
Energy 20
Tension 10

敵接近
Energy 50
Tension 60

戦闘
Energy 80
Tension 85
```

## 4. 世界観テーマ設計

作品単位で複数テーマを定義します。

```text
主人公テーマ
敵勢力テーマ
地域テーマ
仲間テーマ
ラスボステーマ
```

各テーマは町、戦闘、イベントへ変奏します。

```text
主人公テーマ
  ├─ 町
  ├─ フィールド
  ├─ 仲間イベント
  └─ ラスボス前
```

特定の場面にだけ完全に新しい旋律を作らず、テーマの核を再利用します。

## 5. モチーフ設計

モチーフは4～8音程度で作ります。

例:

```text
A C D F
F# A B A
E G A B
```

モチーフ作成の優先順:

```text
覚える形を決める
  ↓
開始音と終止音を決める
  ↓
反復するリズムを決める
  ↓
Phraseへ展開する
  ↓
場面ごとのVariationへ展開する
```

## 6. 探索BGM

探索BGMはRPG内で最も長く流れるため、長時間ループ、印象的過ぎない旋律、段階的な緊張度変化を重視します。

推奨構成:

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

推奨小節数:

| Section | Bars |
|---|---:|
| Intro | 4 |
| Ambient | 8 |
| MelodyA | 16 |
| MelodyB | 16 |
| Variation | 8 |

推奨Energy:

| Section | Energy |
|---|---:|
| Ambient | 10 |
| MelodyA | 30 |
| MelodyB | 40 |
| Variation | 20 |

バリエーション:

```text
Calm
Main
High
Sparse
Adventure
Scenic
```

詳細は「[ゲームBGMの作成手順（探索、ダンジョン）](./ゲームBGMの作成手順（探索、ダンジョン）.md)」を参照します。

## 7. ダンジョンBGM

ダンジョンはメロディより、低音、静寂、環境音、不協和、緊張度を優先します。

```text
Drone
  ├─ TensionA
  ├─ TensionB
  └─ Mystery
```

Tensionの目安:

| Section | Bars | Tension |
|---|---:|---:|
| Drone | 16 | 60 |
| TensionA | 8 | 80 |
| TensionB | 8 | 90 |
| Mystery | 4 | 70 |

## 8. 戦闘BGM

戦闘曲はリズムとエネルギー変化を重視します。

```text
Intro
  ↓
BuildUp
  ↓
Main
  ↓
Climax
  ↓
Loop
```

ボス戦では`Phase2`を追加し、BossHPに応じてSectionを切り替えます。

```text
100-70%: BuildUp
69-30%: Main / Climax
29-0%: Phase2
```

## 9. ハーモニー

探索、ダンジョン、戦闘はコード進行を変えすぎず、テンポ、リズム、レイヤー、旋律で差を作ります。

探索例:

```text
| D | A | Bm | G |
```

ダンジョン例:

```text
単一低音または短い不協和フレーズ
```

戦闘例:

```text
i - VI - III - VII
または短いオスティナート
```

## 10. オーケストレーション

楽器選択とレイヤー設計は、Sectionごとの役割に合わせます。

| Scene | 主な楽器 |
|---|---|
| Town | Piano, Strings, Woodwinds |
| Field | Strings, Woodwinds, Harp |
| Dungeon | Low Strings, Synth Pad, Noise |
| Battle | Strings, Brass, Percussion |
| Boss | Strings, Brass, Choir, Taiko |

レイヤーは主旋律、伴奏、環境、緊張の役割へ分けます。

```text
Ambient Layer
Melody Layer
Counter Melody
Percussion
Environmental Sound
```

## 11. 変奏

Variationはモチーフを壊さずに変化させます。

```text
Transpose
Invert
Retrograde
Rhythm
Octave
Ornament
```

探索では装飾、楽器変更、リズム変更、オクターブ変更が扱いやすいです。

## 12. Adaptive Music

ゲーム状態から音楽状態へ変換します。

```typescript
interface MusicState {
  energy: number;
  tension: number;
  danger: number;
  complexity: number;
}
```

例:

```text
敵なし: Danger 0-30
  Ambient / Main / MelodyB

敵接近: Danger 30-60
  Adventure / Tension

戦闘: Danger 80以上
  Battle / Climax
```

Section、遷移、レイヤーの切り替えは、曲の途中ではなく小節境界またはSection終了に揃えます。

## 13. チェックリスト

- [ ] 作品テーマを定義した
- [ ] モチーフが4～8音程度か
- [ ] シーンごとの感情をMusicIntentへ変換した
- [ ] Exploration/Dungeon/Battle/BossのSectionを分けた
- [ ] Sectionにbars、energy、tension、loopableを持たせた
- [ ] 遷移をSectionEndまたはNextBarへ揃えた
- [ ] テーマ再提示とバリエーションの役割を決めた
- [ ] クロスフェードを小節単位で設定した
- [ ] 最終的にMIDI/Audioへ出力できる構造か
