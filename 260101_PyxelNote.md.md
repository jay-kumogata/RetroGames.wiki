## Pyxelによるゲーム開発記（2026年編）

### はじめに

レトロゲームエンジン [Pyxel](https://github.com/kitao/pyxel) によるゲーム開発の記録です．

### 2026-01-01

過去のPyxelによるゲーム開発記は，以下にあります．

- [Pyxelによるゲーム開発記（2022年編）](220217_PyxelNote.md)
- [Pyxelによるゲーム開発記（2023年編）](230409_PyxelNote.md)
- [Pyxelによるゲーム開発記（2024年編）](240420_PyxelNote.md)
- [Pyxelによるゲーム開発記（2025年編）](250101_PyxelNote.md)

### 2026-01-02

新年なので，新しいフォントでも作ろうかな．
ロシア🇷🇺の[8セグメント](https://imgur.com/gallery/russian-8-segment-display-ebIgmsB)を参考にしてみようかな．

<img src="https://i.imgur.com/ebIgmsB.png" width=400 />

### 2026-01-03

2011年頃から，ビデオゲーム🕹️の復刻について考えてみた．最初，誰も知らないChip8という通訳系を使って，ウイルスと闘うアマビエというゲームを作ってみた．それから，Pyxelを使って，昔のゲームを手動で変換してみたり．ただBASICとか機械語のゲームは，構造化もオブジェクト化もされておらず，Pythonに移すのは結構面倒ということだった．翻訳系を書くことも考えたが，構造化もオブジェクト化もされていないソースができるだけなので，躊躇していた．そんな時に，生成AIでコード変換できることを知り，目星いのは変換してみる．復刻というテーマもある程度完了してしまう．ということで，新年を迎えるにあたり，新しいテーマを設定した方がいいのかもしれない．年末に向けて，「記憶の復刻」をしていて，結構まとまりつつある．しばらくはこのテーマでいいかな．そのなかで，象徴的な実装を復刻するのが楽しいかも．LSIゲームとかは何もできてないし．スクランブルとかもありかも．

### 2026-01-09

年末に，アーケードアーカイブスで「スペースインベーダー」が配信されたのを見て，Pyxelでの実装を探しました．
[1]に存在はしていたのですが，古くて動かなかったので，ソースコードを少しいじって，キャラクタは新しく作ることにしました．
昔ドットを置いたギャラクシアンを縮小させて，使うことにしました．
そして，[2]を参考にして，ショット音と爆発音を追加して，完成としました．

![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/invaders/screenshots/invaders01.gif)
![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/invaders/screenshots/invaders02.gif)

また，[ここ](https://kitao.github.io/pyxel/wasm/launcher/?run=jay-kumogata.RetroGames.pyxel.invaders.invaders&packages=numpy)
から，ブラウザでも遊べます．

参考文献

- [1] [Python(Pyxel)でインベーダーゲームを作ってみた](https://tiratom.hatenablog.com/entry/2019/01/01/Pyxelでインベーダーゲームを作ってみた).
- [2] [Pyxel BGMの再生](https://kinutani.hateblo.jp/entry/2023/02/05/215337).

### 2026-01-10

年始に作っていた「ロシア製8セグメントLED」を，少し作りました．
AからLまでは，表示できるようになったので，Githubの方にあげておきます．
Dが間違えていますね．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/russian8seg/screenshots/russian8seg01.png" width=300 />

時間がある時に，残りのアルファベットと数字を作ります．

参考文献

- [1] [ロシア語 8 セグメントディスプレイのデザイン](https://www.reddit.com/r/worldbuilding/comments/8887km/russian_8_segment_display_design/?tl=ja).

### 2026-01-11

MからXまで，表示できるようになりました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/russian8seg/screenshots/russian8seg02.png" width=300 />

### 2026-01-13

Yから0まで，表示できるようになりました．
とりあえず，完成にしようかなと考えてます．
今日は，眠いので，これでおしまいです．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/russian8seg/screenshots/russian8seg03.png" width=300 />

### 2026-01-14

帰宅して，昨日の続きをしました．
[ここ](https://kitao.github.io/pyxel/wasm/launcher/?run=jay-kumogata.RetroGames.pyxel.russian8seg.russian8seg)から，表示できます．

### 2026-02-08

年末に，アーケードアーカイブスで「スペースインベーダー」が配信されたので，Pyxelでの実装を探しました．
[存在](https://tiratom.hatenablog.com/entry/2019/01/01/Pyxelでインベーダーゲームを作ってみた)
はしていたのですが，古くて動かなかったので，コードを少しいじり，キャラクタは，昔ドットを置いたギャラクシアンを縮小させました．

![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/invaders/screenshots/invaders01.gif)

そして，[リンク](https://kinutani.hateblo.jp/entry/2023/02/05/215337)
を参考にして，ショット音と爆発音を追加して，完成としました．「スペースインベーダー」は，今遊んでも面白いです．

![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/invaders/screenshots/invaders02.gif)

また，[リンク](https://kitao.github.io/pyxel/web/launcher/?run=jay-kumogata.RetroGames.pyxel.invaders.invaders&packages=numpy)
から，ブラウザでも遊べます．

### 2026-05-31

懐かしいゲームとデモの[作品リスト](https://github.com/jay-kumogata/RetroGames/)を整理しました．
①PICO-8/Luaから移植(Ported from PICO-8/Lua)，②BASICから移植(Ported from BASIC)，③Pythonから移植(Ported from Python)，④Haskellから移植(Ported from Haskell)，⑤JavaScriptから移植(Ported from JavaScript)，⑥その他(Miscellaneous)の6種類に分類しました．

### 2026-11-14

懐かしいゲームとデモの[作品リスト](https://github.com/jay-kumogata/RetroGames/)を再整理しました．
これまで通りのゲームとデモに再分類しました．

以上