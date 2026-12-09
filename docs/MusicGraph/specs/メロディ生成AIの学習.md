1位 Nottingham
2位 POP909
3位 Wikifonia

KMusicGraphで


コード進行
↓
メロディ生成
を行うなら、コード情報とメロディ情報の両方を持っているデータセットだけに絞ると、実質的には次のものがおすすめです。
データセット	コード	メロディ	曲数	おすすめ
Nottingham	○	○	約1,000曲	★★★★★
Wikifonia	○	○	約6,000曲	★★★★★
POP909	○	○	909曲	★★★★★
HookTheory	○	○	数万フレーズ	★★★★☆
McGill Billboard	○	○	約900曲	★★★★☆
Weimar Jazz Database	○	○	約450曲	★★★☆☆
1. Nottingham Dataset
最もおすすめです。
データ例


Chord:
C G Am F
 
Melody:
E G C G
B D G B
A C E C
A C F A
学習用途


入力
コード進行
 
出力
メロディ
がそのまま作れます。
KMusicGraph向け


AI Melody Generator
のプロトタイプならまずこれです。
2. Wikifonia
かなり優秀です。
内容


Lead Sheet
=
コード
+
メロディ
形式


MusicXML
曲数


約6,000曲
データ例


Code:
C | Am | F | G
 
Melody:
E G A G
A C E C
Nottinghamより曲数が多いです。
3. POP909
近年の音楽AIで非常によく使われます。
構成


メロディ
コード
ベース
ドラム
が分離済み。
例


Chord:
C G Am F
 
Melody:
E G C G
特徴


J-POP
C-POP
現代ポップス
寄りです。
ゲームBGMにも相性が良いです。
4. HookTheory
作曲理論寄りです。
内容


コード進行
+
メロディ
を分析済み。
例


I V vi IV
 
↓
 
E G C A
学習というより


コード進行辞書
として使いやすいです。
5. McGill Billboard
ポップス研究では有名です。
内容


コード進行
メロディ
付き。
収録例


Beatles
Queen
など
のアノテーションデータ。
コード進行予測にも向いています。
6. Weimar Jazz Database
ジャズ特化。
内容


コード
+
メロディ
+
ソロ
向いているもの


Jazz
Fusion
向いていないもの


RPG
ゲーム音楽
KMusicGraphなら
私なら次の順番です。
Phase1


Nottingham
だけで実装。
Phase2


Nottingham
+
POP909
へ拡張。
Phase3


Nottingham
+
POP909
+
Wikifonia
へ拡張。
Phase4
生成したゲーム曲を追加学習。
個人的なおすすめ順位は


1位 Nottingham
2位 POP909
3位 Wikifonia
です。
特に POP909 は「コード・メロディ・伴奏パート」が整理されているため、将来 KMusicGraph で Melody Generator だけでなく Bass Generator や Drum Generator も作る予定なら非常に価値の高いデータセット です。






あります。むしろ メロディ生成AIの学習では MIDI データセットが主流 です。
KMusicGraph のようなツール開発であれば、まずは MIDI ベースの学習データを使うのがおすすめです。
有名な公開データセット
MAESTRO
Google Magenta が公開。
約200時間
約1,200曲
ピアノ演奏
MIDIと演奏音声の両方あり
用途
メロディ生成
演奏表現学習
Transformer学習
Lakh MIDI Dataset
最も有名な MIDI データセットの一つ。
約17万曲
MIDI形式
ジャンル多数
用途
コード進行学習
メロディ生成
スタイル学習
注意
品質にばらつきがあります。
GiantMIDI-Piano
約1万曲
クラシック中心
高品質
用途
美しいメロディ生成
ピアノ曲生成
Wikifonia
リードシート集。
含まれるもの
メロディ
コード進行
用途
コード
 ↓
メロディ

の学習に最適です。
Nottingham Dataset
非常に有名。
フォークソング
数千曲
構成
メロディ
+
コード

用途
マルコフ連鎖
LSTM
Transformer
初心者向けです。
学習データをどう使うか
例えば MIDI は
Time  Note  Length
0     C4    480
480   E4    240
720   G4    480
 
のようになっています。
これを
C4 → E4 → G4 → A4
 
という音符列に変換して学習させます。
KMusicGraph に向いている学習方法
個人的には次の順番がおすすめです。
Step1
学習なし
Chord Generator
↓
Rule Melody Generator
音楽理論ルールだけで生成。
Step2
Nottingham などを使う
コード進行
↓
Transformer
↓
メロディ
を学習。
Step3
スタイル学習
RPG Town
Battle
Boss
Field
のタグを付与。
入力
Style = RPG Town
Chord = C G Am F
出力
メロディ
Step4
LLM的な生成
入力
明るい町のBGM
↓
Tempo = 120
Scale = C Major
Instrument = Flute
Chord = C G Am F
Melody = ...
 
を生成。
ゲームBGMなら重要な学習データ
実はゲームBGMの場合、
メロディ単体
コード単体
よりも
メロディ
+
コード
+
セクション
+
ループ構造
を持つデータの方が価値があります。
KMusicGraphなら、学習済みAIが直接WAVを出力するより、
Chord Progression AI
↓
Melody AI
↓
Arrangement AI
↓
MIDI
↓
SoundFont/VST
という構成の方が実装しやすく、編集もしやすく、ゲーム向けにも相性が良いと思います。特に最初は Nottingham + Lakh MIDI Dataset を使って「コード進行からメロディ生成」を作るのが現実的なスタートになります。


データセット	学習利用	商用モデル	備考
Nottingham	○	概ね○	ライセンス確認推奨
MAESTRO	○	要確認	Google公開
GiantMIDI-Piano	○	要確認	研究用途中心
Lakh MIDI Dataset	○	注意	元楽曲との関係に注意
自作MIDI	◎	◎	最も安全
Nottingham Dataset
おすすめ度


★★★★★
学習用途


○
理由
古くから研究用途で利用されている
メロディ＋コード情報がある
データ数が適度
KMusicGraphの最初の学習には非常に向いています。
MAESTRO
おすすめ度


★★★★★
学習用途


○
構成


MIDI
+
演奏音声
が含まれます。
特徴


高品質
ノイズが少ない
用途


メロディ
リズム
ベロシティ
の学習。
GiantMIDI-Piano
学習用途


○
特徴


クラシック中心
約1万曲
です。
向いているもの


幻想的
静か
壮大
なBGM。
向いていないもの


JRPG戦闘曲
ロック調
現代ゲーム
Lakh MIDI Dataset
最も注意が必要です。
学習用途


○
ですが、


17万曲以上
の中には


ポップス
ロック
有名楽曲
に対応するものがあります。
技術的には学習可能ですが、


学習済みモデルを公開する
場合はライセンスや利用条件の確認が必要です。
ゲーム用なら実は不足している
ここが重要です。
NottinghamもMAESTROも


一般音楽
です。
ゲームBGMで欲しいのは


町
戦闘
ボス
ダンジョン
イベント
です。
しかし公開データセットには


STYLE_RPG_TOWN
のような情報はありません。
KMusicGraphでおすすめ
私なら次の構成にします。
Phase 1
基礎学習


Nottingham
+
MAESTRO
学習内容


コード
↓
メロディ
 
Phase 2
自作データ追加
例えば自分で


Town
Battle
Boss
Field
タグ付きMIDIを作る。


{
  "Style":"Battle",
  "Chord":"Dm",
  "Note":"A4"
}
 
のようなレコードを蓄積。
Phase 3
ユーザーデータ学習
KMusicGraph利用者が作った


MIDI
↓
編集
↓
保存
を学習データへ追加。
私のおすすめ
KMusicGraphなら、


Nottingham
だけでまず1号機を作る
↓


MAESTRO
でリズムや演奏表現を追加
↓


自作ゲームBGMデータ
で独自モデル化
が最も現実的です。
特に Nottingham はコード進行とメロディの対応を学習する用途に非常に優秀 なので、「コード進行を入力してメロディを生成する」最初のAI Melody Generatorを作るには最適なデータセットです。



学習データからCSVを出力して、ONNXファイルを作成して、それ使用してMIDIを生成するの？
Copilot
はい、その理解でほぼ合っています。
KMusicGraph向けに整理すると、


1. データセット取得
    ↓
2. 学習レコード(CSV)生成
    ↓
3. モデル学習
    ↓
4. ONNX出力
    ↓
5. Rust/TauriでONNX推論
    ↓
6. MIDI生成
 
になります。
全体像
例えば Nottingham Dataset から


Chord: C
Melody: E G C G
を取得します。
Step1 学習レコード生成
まずCSV化します。


current,prev,next,beat,note
 
C,F,G,1,E4
C,F,G,2,G4
C,F,G,3,C5
C,F,G,4,G4
 
G,C,Am,1,B4
G,C,Am,2,D5
これが教師データです。
Step2 モデル学習
CSVを読み込みます。


X = [
    [current, prev, next, beat]
]
 
Y = [
    note
]
例えば


入力
 
Current=C
Prev=F
Next=G
Beat=1
↓


正解
 
E4
を学習します。
学習後


model.pt
ができます。
Step3 ONNXへ変換
PyTorchモデル


torch.onnx.export(
    model,
    sample_input,
    "melody.onnx"
)
↓


melody.onnx
完成
Step4 Rustで推論
ゲーム側では学習不要です。
必要なのは


melody.onnx
だけです。
入力


{
  "CurrentChord":"C",
  "PreviousChord":"F",
  "NextChord":"G",
  "Beat":1
}
出力


E4
Step5 音符列生成
推論を繰り返します。


Beat1
↓
E4
 
Beat2
↓
G4
 
Beat3
↓
C5
 
Beat4
↓
G4
生成結果


E4 G4 C5 G4
Step6 MIDI化
生成結果をMIDIに変換


E4
G4
C5
G4
↓


NOTE_ON 64
NOTE_ON 67
NOTE_ON 72
NOTE_ON 67
↓


melody.mid
実際にはCSVは中間形式
実は学習後の実行時にCSVは不要です。


CSV
↓
学習
↓
ONNX
 
まで行ったら、
ゲームで必要なのは


melody.onnx
だけです。
KMusicGraphでおすすめ
私なら学習用に次の3ファイルを作ります。


dataset.csv
 
model.pt
 
model.onnx
実行時は


model.onnx
だけを配布します。
KMusicGraph


AI Melody Generator Node
 
入力
  Style
  Key
  Chord Progression
  Tempo
 
内部
  ONNX推論
 
出力
  MidiTrack
という構成です。
つまり、


Nottingham Dataset
↓
CSV
↓
PyTorch学習
↓
ONNX
↓
Rust推論
↓
MIDI生成
が、現在の KMusicGraph に最も実装しやすく保守しやすい方法だと思います。さらに発展させるなら、メロディだけでなく「音の長さ(Duration)」や「Velocity」も予測して、より自然なBGMを生成できるようになります。


