## Pyxelによるゲーム開発記（2025年編）

### はじめに

レトロゲームエンジン [Pyxel](https://github.com/kitao/pyxel) によるゲーム開発の記録です．

### 2025-01-01

過去のゲーム開発記は，以下にあります．

- [アステロイド開発記（2021年編）](https://github.com/jay-kumogata/RetroGames/blob/main/haskell/doc/210427_AsteroidsNote.md)
- [Octo記法によるゲーム開発記（2021年編）](https://github.com/jay-kumogata/PyxelChip8/blob/main/games/doc/210307_OctoNote.md)
- [ローグライク開発記（2021年編）](https://github.com/jay-kumogata/RetroGames/blob/main/research/01_01_RoguelikeNote.md)
- [Octo記法によるゲーム開発記（2022年編）](https://github.com/jay-kumogata/PyxelChip8/blob/main/games/doc/220116_OctoNote.md)
- [Pyxelによるゲーム開発記（2022年編）](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/doc/220217_PyxelNote.md)
- [ピンボール開発記（2022年編）](https://github.com/jay-kumogata/RetroGames/blob/main/research/01_02_PinballNote.md)
- [Pyxelによるゲーム開発記（2023年編）](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/doc/230409_PyxelNote.md)
- [Pyxelによるゲーム開発記（2024年編）](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/doc/240420_PyxelNote.md)
- [アステロイド開発記（2024年編）](https://github.com/jay-kumogata/RetroGames/blob/main/research/01_03_AsteroidsNote.md)
- [ビデオゲーム復刻記](https://github.com/jay-kumogata/RetroGames/blob/main/research/01_04_VideoGameReprinting.md)

### 2025-01-15

なんかドット絵は，もっとPico8みを出さないと駄目かもしれません．

### 2025-01-26

Pyxelの公式本が，我が家にも着弾しました．
Pyxel界隈に貢献してるから，献本いただけたのかと勘違いしたら，楽天ブックスからでした．
無意識のうちに，予約していたみたいです．

### 2025-02-07

去年の夏頃に，今度は麻雀を作ろうと思い，ドットを置きました． 完成が遠いので，とりあえず，麻雀牌を表示するデモを作ってみました． 
まぐち氏作の「[mahjong! #アイロンビーズ #ドット絵 #麻雀 #mahjong](https://x.com/maguchi_tweet/status/876398803732934657)」を参考にしました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/mahjong/screenshots/mahjong01.png" width="192">

### 2025-02-19

頭の中で，できるなって，わかって，できるから作るのやめようと思うのですが，時間がある時に作っちゃって，できて持て余すことが多いです．そして，Githubにあげたり，Xでポストしたりしています．

### 2025-04-15

[Stix](https://www.lexaloffle.com/bbs/?pid=66179)というQixモドキがあり，試しにGrok3(beta)で変換してみたのですが，うまくいきませんでした．
仕方がないので，手で変換していくことにします．

### 2025-04-22

Grok君，なんでも知っていますね．怖いです．

### 2025-04-24

Grok君の変換シリーズです．
少し前に，「円の喧伝」というProcessingデモを，Grok君で移植しました．

<img src="https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/circle/screenshots/circle01.gif" width="250" />

### 2025-05-18

[GarlicScape](https://internet-janitor.itch.io/into-the-garlicscape)というXO-ChipスクリプトからPyxelへの変換を試みました．
Grok3の場合，1.8KL規模あると難しいみたいです．
生成AIがもう少し進化したら，また試そうと思います．
仕方ないから，散歩にいくことにします．

### 2025-05-19

今後を考えて，Pyxelはまだしも、MSX Basicはどうなんだろう。

### 2025-05-21

Chip8からPyxelへの変換は，限界が見えてきたので，視点を変えることにしました．
今度は，古いBASICをターゲットにして，Pyxelへ変換していくことにしました．
色々と検索する中で，古いゲームをJavaScriptで実装している
[サイト](https://gist.github.com/straker/)
を発見しました．
ただ，このサイトのゲームは，JavaScriptで書かれており，基本的な構造のみ(Basic)という意味でした．

そこで，Grok3で
[Frogger](https://gist.github.com/straker/82a4368849cbd441b05bd6a044f2b2d3)
をPyxelに変換してみました．
また，ほぼ修正なく，動いてしまいました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/frogger/screenshots/frogger01.gif" width="208">

### 2025-05-22

色を修正してみました．本物の色に近づけました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/frogger/screenshots/frogger02.gif" width="208">

### 2025-05-29

週末に，Chip8のOctoアセンブラで書いた
[Vbrix](https://github.com/jay-kumogata/PyxelChip8/tree/main/pyxel/vbrix)
を，Grok3(beta)に食わせて，Pyxel/Pythonに変換してみました．
Grok3で復刻したVbrixですが，Atari社Breakout風の色付けをしました．

<img src="https://github.com/jay-kumogata/PyxelChip8/blob/main/pyxel/vbrix/screenshots/vbrix01.gif" width="256">

### 2025-05-30

Grok3で復刻したVbrixですが，パドルの色を青に変更しました．
反射角度にバリエーションを追加しました．
[Github](https://github.com/jay-kumogata/PyxelChip8/tree/main/pyxel/vbrix)の方にもあげています．

<img src="https://github.com/jay-kumogata/PyxelChip8/blob/main/pyxel/vbrix/screenshots/vbrix02.gif" width="256">

### 2025-05-31

Grok3で復刻したVbrixですが，昨日の夕方にバグを修正しました．
パドルの移動が2ピクセル単位になっていたので，1ピクセル単位に修正しています．
Taito社Arkanoid 風の色付けに変更しました．

<img src="https://github.com/jay-kumogata/PyxelChip8/blob/main/pyxel/vbrix/screenshots/vbrix03.gif" width="256">

### 2025-06-08

Chip8アセンブラをPyxel/Pythonに変換したゲームとデモを，
[ここ](https://github.com/jay-kumogata/PyxelChip8/tree/main/pyxel)に移動させました．

### 2025-06-14

世界初のビデオゲーム(*1)である[Tennis for Two](https://ja.wikipedia.org/wiki/Tennis_for_Two)をPyxel/Pythonに
[移植](https://github.com/jay-kumogata/RetroGames/tree/main/pyxel/tennis)
しました．
Processingの[ソース](https://openprocessing.org/sketch/9892/)を，Grok3で変換しました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/tennis/screenshots/tennis01.gif" width="256">

_(2025-06-14) (*1) 諸説あります．_

### 2025-06-20

Xに投稿しました．ビデオゲームの歴史を逆にたどる旅もいよいよ終着です．
[#pyxel](https://x.com/hashtag/pyxel?src=hashtag_click) 
[#pixelart](https://x.com/hashtag/pixelart?src=hashtag_click)

### 2025-06-28

Grok3で復刻したVbrixの記述を戻しました．

### 2025-07-04

5月頃に見かけたツイート(現在は削除されている模様)に創発されて，ギャラクシアンのドット絵を描きました．
pyxelの回転機能で廻してみたら面白いかなと思い，デモを作ってみました．
プログランマ氏の「
[Pyxelの画像の回転、拡大縮小を使って雪の結晶を降らす](https://qiita.com/pro_gramma/items/ffe6c287e491f20cc7e5)
」を参考にしています．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/galaxian/screenshots/galaxian01.gif" width="256">

以上