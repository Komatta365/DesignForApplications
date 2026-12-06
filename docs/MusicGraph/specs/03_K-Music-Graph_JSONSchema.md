# 03_K-Music-Graph_JSONSchema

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

この文書はK-Music-GraphのSection、Transition、Graph、Adaptive Music設定の標準JSON形式を定義します。

## 共通Header

```json
{
  "$schema": "KMusicGraph.Section",
  "id": "MelodyA",
  "type": "Exploration",
  "bars": 16,
  "tempo": 90,
  "key": "D",
  "energy": 30,
  "tension": 20,
  "rarity": 10,
  "loopable": true,
  "maxLoops": 1,
  "cooldownBars": 16,
  "syncMode": "SectionEnd",
  "crossFadeBars": 2,
  "layers": [
    "Piano",
    "Strings",
    "Flute"
  ],
  "transitions": []
}
```

## 共通Section Schema

| Field | Type | Required | Description |
|---|---|---:|---|
| id | string | yes | Graph内で一意なSection ID |
| type | string | yes | Exploration, Dungeon, Battle, Boss |
| bars | integer | yes | Section長 |
| tempo | integer | no | Section固有テンポ |
| key | string | no | 調 |
| energy | integer | yes | 0～100 |
| tension | integer | yes | 0～100 |
| complexity | integer | no | 20～50を探索推奨値とする |
| memorability | integer | no | 50～70を探索推奨値とする |
| rarity | integer | no | 0～100 |
| loopable | boolean | yes | 終了後ループ可能か |
| maxLoops | integer | no | 最大反復回数、-1は無限 |
| cooldownBars | integer | no | 再選択までの小節数 |
| syncMode | string | yes | Immediate, NextBar, SectionEnd |
| crossFadeBars | integer | no | クロスフェード小節数 |
| layers | array | yes | レイヤーID一覧 |
| transitions | array | yes | 遷移一覧 |

## Transition Schema

```json
{
  "target": "MelodyB",
  "weight": 50,
  "conditions": {
    "minEnergy": 20,
    "maxEnergy": 50,
    "minTension": 0,
    "maxTension": 40,
    "danger": null,
    "dayNight": null
  }
}
```

| Field | Type | Description |
|---|---|---|
| target | string | 遷移先SectionまたはGraph内ID |
| weight | integer | 選択重み |
| conditions | object | 条件付き遷移 |

## Exploration Section

```json
{
  "$schema": "KMusicGraph.Section",
  "id": "Ambient",
  "type": "Exploration",
  "bars": 8,
  "tempo": 90,
  "key": "D",
  "energy": 10,
  "tension": 10,
  "rarity": 20,
  "loopable": true,
  "cooldownBars": 16,
  "syncMode": "SectionEnd",
  "crossFadeBars": 0,
  "layers": ["Pad", "SoftStrings", "PianoArp"],
  "transitions": [
    { "target": "MelodyA", "weight": 60 },
    { "target": "MelodyB", "weight": 30 },
    { "target": "Ambient", "weight": 10 }
  ]
}
```

## Dungeon Section

```json
{
  "$schema": "KMusicGraph.Section",
  "id": "Drone",
  "type": "Dungeon",
  "bars": 16,
  "tempo": 70,
  "key": "D",
  "energy": 10,
  "tension": 60,
  "rarity": 20,
  "loopable": true,
  "maxLoops": -1,
  "cooldownBars": 0,
  "syncMode": "SectionEnd",
  "crossFadeBars": 0,
  "layers": ["LowPad", "LowStrings", "WindNoise"],
  "transitions": [
    { "target": "TensionA", "weight": 50 },
    { "target": "TensionB", "weight": 20 },
    { "target": "Mystery", "weight": 10 },
    { "target": "Drone", "weight": 20 }
  ]
}
```

## Battle Section

```json
{
  "$schema": "KMusicGraph.Section",
  "id": "Climax",
  "type": "Battle",
  "bars": 16,
  "tempo": 150,
  "key": "D",
  "energy": 95,
  "tension": 100,
  "rarity": 20,
  "loopable": true,
  "maxLoops": -1,
  "cooldownBars": 0,
  "syncMode": "SectionEnd",
  "crossFadeBars": 1,
  "layers": ["Strings", "Brass", "Percussion", "Choir"],
  "transitions": [
    { "target": "Climax", "weight": 70 },
    { "target": "Phase2", "weight": 30 }
  ]
}
```

## SectionGraph

```json
{
  "$schema": "KMusicGraph.SectionGraph",
  "graph": "Exploration",
  "entry": "Ambient",
  "sections": [
    "Ambient",
    "MelodyA",
    "MelodyB",
    "Variation"
  ]
}
```

## Adaptive Music Graph

```json
{
  "$schema": "KMusicGraph.AdaptiveGraph",
  "states": [
    "Exploration",
    "Dungeon",
    "Battle",
    "Boss"
  ],
  "transitions": [
    {
      "event": "EnterDungeon",
      "from": "Exploration",
      "to": "Dungeon",
      "syncMode": "SectionEnd",
      "crossFadeBars": 2
    },
    {
      "event": "StartBattle",
      "from": "Dungeon",
      "to": "Battle",
      "syncMode": "NextBar",
      "crossFadeBars": 1
    },
    {
      "event": "ReturnToExploration",
      "from": "Battle",
      "to": "Exploration",
      "syncMode": "SectionEnd",
      "crossFadeBars": 2
    }
  ]
}
```

## SelectionRules

```json
{
  "$schema": "KMusicGraph.SelectionRules",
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

## 統合Top-Level Schema

```json
{
  "$schema": "KMusicGraph.Project",
  "engine": {
    "ppq": 480,
    "timeSignature": "4/4",
    "key": "D"
  },
  "graphs": {},
  "sections": {},
  "selectionRules": {},
  "stateTransitions": [],
  "layerFades": []
}
```

検証ルール:

```text
Section.idは同一Graph内で一意
Transition.targetは定義済みSectionまたは有効なGraphへ存在する
Graph.entryはsections内に存在する
barsは1以上
energy/tension/rarityは0～100
cooldownBarsは0以上
crossFadeBarsは0以上
syncModeは列挙値のみ
weightは0より大きい
maxLoops=-1は無限ループ
```
