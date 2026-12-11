Transformer
学習方法（前処理が大切）
CC0のMIDI配布先

学習データからMIDIを生成する場合、多くのプロジェクトで問題になるのは「モデル」よりも「データ表現」と「後処理」です。
実際には、
良い学習データ × 良いトークン化 × 音楽知識による制約
の方が、モデルの巨大化より効果があります。
1. MIDIそのまま学習は避ける
悪い例
NoteOn C4
NoteOff C4
NoteOn E4
NoteOff E4
...
MIDIイベントをそのままTransformerに入力する方法です。
問題
シーケンスが長い
小節構造を理解しにくい
コード進行を学習しにくい
改善
Music Transformer や REMI 形式のような
Bar
Position_1
Chord_Cmaj
Note_C4
Duration_4
 
Position_5
Note_E4
Duration_2
のような表現を使います。
これだけで生成品質がかなり上がります。
2. コード情報を追加する
MIDIにはコード情報が存在しません。
そのため学習前に
Cmaj
Am
Fmaj
Gmaj
を推定して埋め込みます。
生成時
Chord
↓
Melody
↓
Bass
↓
Drum
とすると安定します。
最近の音楽生成モデルも
Chord Conditioning
Style Conditioning
Genre Conditioning
をよく使っています。
3. フレーズ単位で学習
悪い例
曲全体
↓
学習
改善
4小節
8小節
16小節
へ分割します。
理由
人間も
モチーフ
フレーズ
セクション
で考えているためです。
KMusicGraphなら
Phrase Generator
↓
Phrase Variation
↓
Song Assembler
の方が作りやすいです。
4. データ拡張
画像と同じようにAugmentationを行います。
転調
C Major
↓
D Major
↓
E Major
へ変換
学習データを12倍近く増やせます。
テンポ変更
90 BPM
120 BPM
140 BPM
へ変換
ベロシティ変更
±10%
程度の揺らぎ
かなり有効です。
5. ドラムを別学習
よくある失敗
Melody
Bass
Drum
Piano
Strings
全部同一モデル
ドラムのパターンが破綻しやすいです。
改善
Chord Model
 
Melody Model
 
Drum Model
に分割します。
特にゲームBGMでは効果があります。
6. Humanizeを後段に入れる
AI生成直後
Velocity=100
が大量発生します。
生成後に
Timing +5ms
Velocity -7
などを加えます。
これは学習させるより後処理の方が簡単です。
7. ルールベースを併用する
生成AIだけに任せない。
例えば
AI
↓
MIDI生成
 
Rule Engine
↓
スケール外の音修正
↓
コード外の音修正
↓
音域修正
↓
重複音削除
を追加します。
音楽生成ではかなり一般的な手法です。
8. 階層生成が最も効果的
現在の音楽生成AIは
Song
 ↓
Section
 ↓
Phrase
 ↓
Note
の階層構造を使うことが多いです。
例えば
Intro
Verse
Chorus
Verse
Chorus
Outro
を先に生成。
次に
Chord
を生成。
最後に
Melody
Bass
Drum
を生成。
この方が長い曲でも破綻しにくくなります。
KMusicGraph向けなら、単純な「MIDI→Transformer→MIDI」ではなく、
Structure Generator
    ↓
Chord Generator
    ↓
Phrase Generator
    ↓
Variation Generator
    ↓
Humanizer
    ↓
Rule Corrector
    ↓
MIDI Export
という多段構成がおすすめです。
特に 「コード進行を条件としてメロディを生成する方式」 と 「生成後のルール補正」 の組み合わせは、モデルサイズを大きくするよりも品質向上効果が高いことが多いです。



Transformer（トランスフォーマー）は、現在の ChatGPT、GitHub Copilot、Claude、Gemini、音楽生成AI の多くで使われている機械学習モデルです。
音楽生成で考えると、
「今までの音を見て、次に来る音を予測する仕組み」
と理解すると分かりやすいです。
従来の手法との違い
昔は
RNN
LSTM
GRU
が主流でした。
例えば
ド
↓
レ
↓
ミ
↓
次は？
を順番に覚えます。
しかし長い曲になると、
イントロ
 
↓
Aメロ
 
↓
Bメロ
 
↓
サビ
の頃にはイントロの内容を忘れやすい問題がありました。
Transformerの仕組み
Transformerは
今の音
 
だけでなく
今までの全ての音
を参照できます。
例えば
C
E
G
C
E
？
 
を見たとき
Gが来そう
と予測できます。
Attention（注意機構）
Transformerの最大の特徴です。
例えば
C
E
G
C
E
？
を生成するとき
最後の E が
前の C
前の E
前の G
を参照します。
これを
Self-Attention
と呼びます。
MIDI生成の場合
例えばMIDIを
Bar
Position
Note
Duration
Velocity
へ変換します。
学習データ
Bar1
C4
E4
G4
 
Bar2
D4
F4
A4
Transformerは
今までの並び
を学習します。
生成時は
Bar1
C4
E4
G4
↓
次の音
を予測していきます。
音楽生成AIで有名な例
Music Transformer
Google
特徴
長い曲を扱える
メロディの繰り返しを学習
MuseNet
OpenAI
特徴
クラシック
ジャズ
ロック
など複数ジャンル学習
MusicLM
Google
特徴
明るいゲーム音楽
のような文章から生成
MusicGen
Meta
特徴
オープンソース
学習しやすい
KMusicGraphで使うなら
単純な
MIDI
↓
Transformer
↓
MIDI
よりも
Structure
↓
Chord
↓
Transformer
↓
Post Process
がおすすめです。
例えば
Verse
 
Chord:
C
Am
F
G
を先に決定し、
Transformerには
コード情報
+
過去の音
を入力します。
すると
メロディ
ベース
伴奏
の品質が上がります。
KMusicGraphのようなツールを作るなら、いきなり大規模なMusic Transformerを作るより、
コード進行生成
↓
Transformerでフレーズ生成
↓
Humanize
↓
ルール補正
の構成が現実的です。学習データが数千～数万曲程度でもそれなりに音楽らしいMIDIを生成できるようになります。



学習方法


VGMusicからDLしたMIDファイルがあれば、学習できるの？
<br aria-hidden="true">
Copilot
はい、技術的には学習できます。
ただし、
MIDファイルをそのまま学習する
よりも、
MIDファイルを解析して前処理したデータを学習する
方が圧倒的に品質が良くなります。
最低限ならそのまま学習可能
例えば


Track1
 
Note C4
Note E4
Note G4
 
Note D4
Note F4
Note A4
を


60
64
67
62
65
69
のような音高列へ変換し、
GRUやTransformerへ入力できます。
これだけでも


次の音を予測
するモデルは作れます。
しかし生成結果は


それっぽい
程度です。
実際は前処理が重要
例えばVGMusicのMIDIには
メロディ
ベース
ドラム
効果音
パーカッション
コード
が混在しています。
そのまま学習すると


メロディ生成中に
突然ドラムが混ざる
などが起こります。
おすすめ前処理
① 小節区切りを追加


Bar1
 
C4
E4
G4
 
Bar2
 
D4
F4
A4
② コード推定
例えば


C
E
G
↓


Cmaj
を追加


{
  "chord": "Cmaj",
  "notes": ["C4","E4","G4"]
}
③ 楽器分類
MIDIチャンネルから


Melody
Bass
Chord
Drum
へ分類
④ フレーズ分割
例えば


64小節
の曲を


8小節
ごとに分割


Phrase001
Phrase002
Phrase003
にします。
ゲームBGMではかなり有効です。
VGMusicはゲームBGM学習向き
例えば


DQ3
FF6
Chrono Trigger
Pokemon
Zelda
などのMIDIは
RPG
冒険
戦闘
ダンジョン
のパターンが豊富です。
特にKMusicGraphで


フィールド曲生成
戦闘曲生成
町曲生成
を目指すなら相性が良いです。
注意点
VGMusicのMIDIは多くがファンによる耳コピ・アレンジ版です。
そのため
品質にばらつきがある
著作権が存在する可能性がある
再配布や商用利用は慎重に確認が必要
という点には注意してください。
KMusicGraphで最初に作るなら
私は次の構成がおすすめです。


VGMusic MIDI
↓
MIDI Parser
↓
楽器分離
↓
コード解析
↓
8小節分割
↓
Dataset
↓
GRU学習
↓
MIDI生成
500〜1000曲程度のRPG系MIDIが集まれば、まずは「それっぽいフィールド曲や戦闘曲のフレーズ生成」を試せるレベルになります。その後、データ量が増えたらGRUからTransformerへ移行すると良いでしょう。






CC0のMIDI配布先を具体的に教えて
Copilot
CC0のMIDIは意外と少なく、「MIDIそのものがCC0」と明記されている配布先は限られます。ゲームBGM向けの学習データを集めるなら、以下のようなソースを組み合わせるのがおすすめです。
1. Free Music Archive (FMA)
CC0作品が存在します。
探し方


site:freemusicarchive.org CC0 MIDI
ただし大半は音声ファイル（MP3/WAV）で、MIDIは少なめです。
2. OpenGameArt
ゲーム開発向け素材サイト。
ライセンスで


CC0
 
を指定して検索できます。
特に
Chiptune
RPG Music
Fantasy Music
などがあります。
注意点
MIDIではなくOGG/WAVが多い
MIDIがある場合もある
作者ごとにライセンスを確認
ゲームBGM用途との相性は非常に良いです。
3. Classical Archives系のパブリックドメイン曲
作曲家が著作権切れでも、


MIDI化した人
の権利は別です。
そのため


CC0
Public Domain
と明記されたものだけ利用します。
おすすめ作曲家


Bach
Mozart
Beethoven
Chopin
4. GitHub
実はおすすめです。
検索例


midi dataset cc0
midi files cc0
public domain midi
GitHubには
AI研究用
音楽解析用
のデータセットが公開されています。
必ず


LICENSE
README
を確認してください。
5. Hugging Face Datasets
検索


MIDI
Music
Symbolic Music
研究用データセットが多数あります。
ただし


CC0
MIT
Apache-2.0
などライセンスは個別確認が必要です。
6. 一番安全な方法
KMusicGraph向けなら、
自作MIDI
例えば


Field
Battle
Town
Boss
Dungeon
をテーマに100曲作る。
その後、
±12半音転調
テンポ変更
ベロシティ変更
を行うと、


100曲
↓
1000〜2000学習サンプル
程度まで増やせます。
実務的なおすすめ
ゲームBGM生成なら、私は次の順番をおすすめします。
プロトタイプ


VGMusic
↓
学習パイプライン構築
本番


OpenGameArt(CC0)
+
自作MIDI
+
利用許諾済みMIDI
↓
再学習
実はゲームBGM向けでは、「完全CC0のMIDIを数万曲集める」よりも、「500曲程度の良質なRPG系MIDIに Battle / Town / Field などのタグを付ける」方が生成品質に効きます。
KMusicGraph向けなら、次は「AI学習に使いやすいCC0/商用可データセットを100〜1000曲規模で集める具体的なリスト（GitHub・Hugging Face含む）」を整理すると良いと思います。
