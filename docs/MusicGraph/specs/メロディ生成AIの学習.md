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
