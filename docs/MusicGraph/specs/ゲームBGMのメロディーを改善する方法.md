# ゲームBGMのメロディーを改善する方法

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

K-Music-Graph で生成したメロディが単調になる最大の原因は、次のような一段処理にあります。

```text
Scale
  ↓
Melody Generator
  ↓
完成メロディ
```

実際のRPG名曲は、次の階層構造で作られています。

```text
モチーフ
  ↓
変奏
  ↓
フレーズ
  ↓
セクション
```

## 1. モチーフを短くする

まず4～8音だけ作ります。

悪い例:

```text
16小節を一気に生成
```

良い例:

```text
A C D F
```

## 2. AABA構造を追加

単調な曲:

```text
A
A
A
A
```

改善:

```text
A
A'
B
A''
```

K-Music-Graphでは次で実現します。

```text
Motif
  ↓
Variation
  ↓
Phrase Generator
```

## 3. 音程変奏を増やす

次の変奏を積極的に利用します。

```text
Transpose
Invert
Retrograde
Expand
Reduce
Octave
```

ボス戦:

```text
Expand + Octave
```

町:

```text
Reduce + Augmentation
```

## 4. リズム変奏を増やす

音高以上に重要です。

単調:

```text
♩ ♩ ♩ ♩
```

改善:

```text
♩ ♪♪ ♩
```

利用:

```text
Density
Syncopation
Swing
Augmentation
Diminution
```

## 5. フレーズ終止を作る

初心者AIの特徴:

```text
全部同じテンション
```

改善として、4小節ごとに次を作ります。

```text
緊張
  ↓
解決
```

例:

```text
Dm
Bb
Gm
A7
```

最後を

```text
E
C#
A
```

で終わらせると解決感を作れます。

## 6. シーケンスを追加

JRPG定番の展開です。

```text
A C D F
  ↓（2度上）
B D E G
  ↓（さらに上）
C E F A
```

```text
Sequence Generator
```

の追加を推奨します。

## 7. コール＆レスポンス

主旋律だけでは単調になりやすいため、対旋律を作ります。

主旋律:

```text
A C D F
```

対旋律:

```text
F E D C
```

```text
Counter Melody
```

ノードで扱います。

## 8. エネルギーと連動

K-Music-Graph独自の強みです。

Energy 20:

```text
音数少
跳躍少
```

Energy 100:

```text
音数多
跳躍多
装飾多
```

実装例:

```text
Energy 20  -> Reduce
Energy 50  -> Transpose
Energy 80  -> Density
Energy 100 -> Expand + Ornament + Octave
```

## 9. リフを作る

RPGでも有効です。

```text
D A D A
```

低弦の

```text
Cinematic Ostinato
```

として常時鳴らすと、推進力を維持できます。

## 10. AIの役割を変える

現在:

```text
AI
  ↓
メロディ生成
```

改善:

```text
AI
  ↓
Motif生成

K-Music-Graph
  ↓
Variation
  ↓
Phrase
  ↓
Section
```

## K-Music-Graphで最も効果が大きい改善

優先順位:

```text
① VariationNode
② Phrase Generator
③ Counter Melody
④ Sequence Generator
⑤ Energy連動
```

特に **Sequence Generator** と **Counter Melody** を追加すると、同じモチーフから町・フィールド・戦闘・ボス・ラスボスまで一貫したテーマ展開が可能になります。  
現状のK-Music-Graphでは、次に実装すべきは **Phrase Generator と Sequence Generator** です。

## 関連ドキュメント

- [MusicGraph](../index.md)
- [メロディーの改善](./メロディーの改善.md)
- [ゲームBGMの作成](./ゲームBGMの作成.md)
- [ゲームBGMの作成手順（RPG）](./ゲームBGMの作成手順（RPG）.md)
