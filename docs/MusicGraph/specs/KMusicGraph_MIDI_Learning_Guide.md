# KMusicGraph MIDI学習・自動生成ガイド

## 目的と対象
KMusicGraphでゲームBGM（Battle / Boss / Field / Town / Dungeonなど）のMIDIを学習し、条件付き生成や自然言語からの生成を実現するための設計ガイド。これまでの相談内容を整理し、実装時の注意点を補足したもの。

## 1. 全体アーキテクチャ

```text
利用許諾を確認したMIDI
  → MIDI解析・品質検査
  → 楽器・拍・小節・フレーズの正規化
  → タグ付けとデータセット構築
  → トークン化
  → GRU / Transformerの学習
  → 条件付きMIDI生成
  → 構造・音域・重複などの検証
  → MIDI書き出し
```

最初は「コード進行を条件にした単旋律の4〜8小節生成」を目標にする。複数トラック・曲全体・自然言語入力は段階的に追加する。

## 2. GRUとTransformer

| 項目 | GRU | Transformer |
|---|---|---|
| 特徴 | 過去情報を隠れ状態に圧縮して順次処理 | Attentionで系列内の関係を学習 |
| 強み | 比較的軽量でベースラインを作りやすい | 長距離の反復や複雑な関係を扱いやすい |
| 注意 | 長期構造の保持に限界がある | 長い系列ほどメモリ・計算負荷が増える |
| 推奨用途 | 初期プロトタイプ、短いフレーズ | 条件付き生成、複数トラック、長めの系列 |

どちらが優れるかはデータ量だけでは決まらない。**同じデータ分割・評価方法で比較**する。

## 3. MIDIデータの収集と権利

候補として話題にしたもの：
- **VGMusic**: ゲーム音楽の耳コピ・編曲MIDIが多い。**CC0とみなさない**。原曲とMIDI制作者双方の権利・サイト条件を確認。
- **Lakh MIDI Dataset**: 大規模な一般音楽MIDIの研究用候補。収録物ごとの権利を確認。
- **MAESTRO**: ピアノ演奏表現の研究向け候補。ゲームBGM専用ではない。利用条件を確認。
- **GiantMIDI-Piano**: ピアノ中心。権利・配布条件を個別確認。
- **OpenGameArt**: ゲーム素材の候補。CC0で絞り込み、**実際にMIDIが付属するか**を確認。
- **GitHub / Hugging Face**: リポジトリのライセンスだけでなく、**収録MIDIそれぞれの権利**も確認。

### 権利確認の原則
- CC0の明記された**個々のMIDI**、自作曲、または適切な許諾のあるデータを優先。
- 原曲がパブリックドメインでも、打ち込み・編曲の権利は別の場合がある。
- CC BYは表示義務、CC BY-SAは共有条件、CC BY-NCは非商用条件などを個別に確認。AI学習やモデル配布への適用は法域・利用形態による。
- 個人のローカル学習だからといって**常に適法と断定はできない**。公開・商用化の前に改めて確認する。
- このガイドは法律上の助言ではない。具体的な利用許諾や法的判断は一次資料・専門家で確認する。
- **CC0と検証済みの特定GitHubリポジトリは、これまでの会話では確定していない**。未検証の候補をCC0と表示しない。

### データ来歴の記録例
```json
{
  "file": "battle_001.mid",
  "sourceUrl": "https://example.org/item/001",
  "license": "CC0-1.0",
  "licenseEvidenceUrl": "https://example.org/item/001/license",
  "verifiedAt": "2026-12-11",
  "rightsReviewed": true
}
```
※ URLとレコードは形式を示す架空の例。

## 4. MIDI解析と前処理

1. MIDI形式（Type 0/1など）とトラック、テンポ変更、拍子、PPQを読み取る。
2. Note On/Offを対応付け、`pitch / startTick / durationTick / velocity / channel / program`を得る。
3. テンポマップ・拍子変更を保持し、拍・小節位置へ変換する。
4. ドラム（GMでは一般にチャンネル10）と旋律楽器を区別。ただしチャンネルやプログラム番号だけで役割を断定しない。
5. 不正なノート、極端に短いノート、重複、無音区間、欠落したNote Offを検査する。
6. 必要に応じてキー・コード・メロディ役割を**推定**する。推定値には信頼度を残す。
7. 4〜8小節単位でフレーズ化し、元曲・開始位置との対応を維持する。
8. 学習・検証・テストは**曲単位で分割してから**フレーズ化・データ拡張する。類似フレーズの漏洩を防ぐ。

### ノート表現の例
```json
{
  "file": "battle_001.mid",
  "ticksPerBeat": 480,
  "notes": [
    {"track": 1, "pitch": 62, "startTick": 0, "durationTick": 480, "velocity": 100},
    {"track": 1, "pitch": 65, "startTick": 480, "durationTick": 480, "velocity": 92}
  ]
}
```

## 5. タグの設計

**人間の判断が必要なタグ**と**MIDIから取得・推定できる値**を分ける。

- `scene`: Battle / Boss / Field / Town / Dungeon / Event / Ending / Title。フォルダ名や曲名から仮ラベルを作り、必要なら確認。
- `moods`: Heroic / Peaceful / Dark / Tense / Adventureなど。主観的なので自動推定値は要確認。
- `tempo`: MIDIのテンポイベントから取得。途中で変わる場合は代表値とテンポマップを分ける。
- `timeSignature`: MIDIメタイベントから取得。未記載の場合は不明として扱う。
- `key`: キー署名があれば読み取れるが、実際の調性と一致するとは限らない。音符からの推定も可能。
- `energy`: 1〜5などの任意尺度。ノート密度、音域、ベロシティなどから推定可能だが絶対的な値ではない。
- `instruments`: プログラムチェンジから推定。実際の音色や役割と一致しない場合がある。

### 曲単位メタデータ例
```json
{
  "id": "battle_001",
  "file": "Battle/battle_001.mid",
  "scene": "Battle",
  "moods": ["Heroic", "Tense"],
  "tempoBpm": 160,
  "timeSignature": "4/4",
  "key": {"root": "D", "mode": "Minor", "confidence": 0.72},
  "energy": 5,
  "tagsSource": {"scene": "folder", "tempoBpm": "midi", "key": "estimated"}
}
```
※ 値はサンプルであり、実際の曲を解析した結果ではない。

## 6. 1000曲を手入力せずタグ付けする方法

```text
Dataset/
  Battle/
    battle_001.mid
    battle_002.mid
  Town/
    town_001.mid
  Field/
    field_001.mid
```

1. フォルダ名を`scene`の初期値として取り込む。
2. MIDIからテンポ、拍子、音域、ノート密度、楽器番号などを抽出。
3. キー、コード、ムード、エネルギーは推定し、`confidence`と推定手法を記録。
4. 不確かな曲だけレビュー画面で一括修正する。
5. 修正結果をCSV/JSONへ再出力し、後から再現できるようにする。

**注意:** 「速い曲＝Battle」「短調＝Dark」と決めつけるのは避ける。簡易ルールは仮ラベルとして扱う。

## 7. CSV設計

曲単位の`songs.csv`とノート単位の`notes.csv`を分けると、重複するタグ情報を減らせる。

### songs.csv
```csv
song_id,file,scene,moods,tempo_bpm,key,energy,license
battle_001,Battle/battle_001.mid,Battle,Heroic;Tense,160,Dm,5,CC0-1.0
town_001,Town/town_001.mid,Town,Peaceful,95,C,2,CC0-1.0
```

### notes.csv
```csv
song_id,track,bar,start_tick,pitch,duration_tick,velocity
battle_001,1,1,0,62,480,100
battle_001,1,1,480,65,480,92
```

※ CSVの値は架空のサンプル。`bar`は1始まり、`start_tick`は曲先頭からの絶対tickとして統一する。拍子変更やテンポ変更の完全な再現には別途`tempo_events.csv`等を用意する。

### フレーズ単位の追加情報
`phrases.csv`に`song_id,phrase_id,start_bar,end_bar,scene,moods`を保持する。タグは原則として曲から継承し、フレーズ固有の特徴だけ上書きする。

## 8. トークン化と学習

単純な音高列は休符・長さ・和音・強弱を失いやすい。例として以下のようなイベント系列を使う。

```text
<BAR> <POSITION_0> <CHORD_Dm> <PITCH_62> <DURATION_4> <VELOCITY_100>
<POSITION_4> <PITCH_65> <DURATION_4> <VELOCITY_92>
```

- REMI系などの小節・位置ベース表現や、時間差イベント表現を比較する。
- 同時発音の順序を統一し、休符・持続・テンポ・楽器を適切に表現する。
- 学習時は`scene`、`mood`、`chord`などを条件トークンとして与える。
- 転調は音域とドラムを保護して実施する。12通りの転調は**12曲の独立した新曲ではなく、相関した拡張サンプル**。
- テンポ変更やベロシティ変更は目的に応じて行う。表現を破壊する拡張は避ける。

## 9. 自然言語からMIDIへ

KMusicGraphでは2段階方式が扱いやすい。

```text
「夕暮れの港町の穏やかなRPG曲」
  → LLM / ルールでMusicSpecを生成
  → MusicSpecに基づきコード進行と構成を決定
  → 条件付きGRU / Transformerでメロディ等を生成
  → ルール検証・MIDI書き出し
```

### MusicSpec例
```json
{
  "scene": "Town",
  "moods": ["Peaceful", "Nostalgic"],
  "tempoBpm": 85,
  "key": "G Major",
  "meter": "4/4",
  "structure": ["A", "B", "A"],
  "chords": ["G", "Em", "C", "D"],
  "instruments": ["Piano", "Strings"]
}
```

これは**生成計画の例**であり、自然言語だけから正解の調性やコードが一意に決まるわけではない。テキストとMIDIの対応を直接学習する場合は、信頼できる説明文とMIDIのペアが必要。

## 10. 生成後の品質改善

- コード進行と強拍の整合性を確認。ただし非和声音を機械的に全削除しない。
- 楽器の音域、極端な跳躍、過密な和音、無音、異常なノート長を検査。
- モチーフの反復・変奏とフレーズ終止を評価。
- Humanizeはタイミングとベロシティを小さく調整するが、原曲のグルーヴを損なわない。
- 学習データの丸写しに近い出力を検出するため、音高・リズム系列の類似度をチェック。
- 客観指標（音域、ノート密度、反復率、コード適合など）と試聴評価を併用する。

## 11. KMusicGraphの実装段階

### Phase 1: データセット生成
- MIDIフォルダを指定して一括読み込み。
- フォルダ由来の`scene`とMIDI解析値を自動付与。
- `songs.csv` / `notes.csv` / `phrases.csv`を出力。
- 権利・出典・品質フラグを保存。

### Phase 2: 短いフレーズ生成
- 単旋律を対象にGRUをベースラインとして学習。
- `scene`とコード進行を条件に4〜8小節生成。
- 学習曲と生成曲の類似度・試聴品質を確認。

### Phase 3: モデルと編曲の拡張
- Transformerと比較。
- ベース・伴奏・ドラムを追加し、トラック役割を明示。
- 曲構成（Intro / A / B / Outro）とループ適性を扱う。

### Phase 4: 自然言語UI
- プロンプトをMusicSpecへ変換。
- ユーザーがテンポ・シーン・ムード・楽器・コードを編集可能にする。
- 生成履歴、シード、モデル版、データセット版を記録して再現可能にする。

## 12. 最初の実装チェックリスト

- [ ] 権利・出典を追跡できるMIDIを用意
- [ ] MIDIパーサーでNote/Tempo/TimeSignature/Programを取得
- [ ] 不正データとドラムを検出
- [ ] フォルダ名からSceneを仮付与
- [ ] songs.csvとnotes.csvを生成
- [ ] 曲単位でtrain/validation/testを分割
- [ ] 4〜8小節の単旋律をトークン化
- [ ] GRUで条件付き生成のベースラインを作成
- [ ] 同条件でTransformerと比較
- [ ] 試聴・類似度・構造の評価を追加
- [ ] MusicSpecと自然言語入力を追加

---

**推奨:** まず「権利を確認したMIDI → 自動タグ付きCSV → 短いフレーズの条件付き生成」を確実に動かす。その後、自然言語・複数トラック・曲全体生成へ拡張する。
