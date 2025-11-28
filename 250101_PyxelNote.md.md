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

Grok3で復刻したVbrixの日記を戻しました．

### 2025-07-04

5月頃に見かけたツイート(現在は削除されている模様)に創発されて，ギャラクシアンのドット絵を描きました．
pyxelの回転機能で廻してみたら面白いかなと思い，デモを作ってみました．
プログランマ氏の「
[Pyxelの画像の回転、拡大縮小を使って雪の結晶を降らす](https://qiita.com/pro_gramma/items/ffe6c287e491f20cc7e5)
」を参考にしています．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/galaxian/screenshots/galaxian01.gif" width="256">

### 2025-07-11

Grok3で復刻したVbrixの日記を
[ここ](https://github.com/jay-kumogata/PyxelChip8/blob/main/pyxel/doc/220424_PyxelNote.md)
に移動しました．

### 2025-07-29

Tea for TwoからのTennis for Twoへのコンボです．
「Tennis for Two（二人でテニスを）」のタイトルは，アメリカの楽曲および映画「二人でお茶を」に由来すると思われます
（なお『～大全』及び『～時代』では名前はなかったとしています）．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/tennis/screenshots/tennis01.gif" width="256">

### 2025-09-02

ビデオゲームを作る技法で，すでに化石になってしまった「疑似3D」に興味を持ちました．
「[疑似3Dでかんたんアウトラン](https://zenn.dev/sdkfz181tiger/articles/5b96fc307510a3)」
という記事を見つけたので，Grok4でJavascriptからPyxelに変換してみました．
Grok4は，Grok3よりも変換に時間を要しますが，正確なコードを出力します．
我々が数十年歩んできた「コードを書く楽しい時代」が，ほぼ正確に終わろうとしています．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/outrun/screenshots/outrun01.gif" width="240">

### 2025-09-04

今度，Grok3でだめだった変換を，Grok4でやってみる．

### 2025-09-05

背景を黒から青に変えました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/outrun/screenshots/outrun02.gif" width="240">

### 2025-09-07

お盆前に，ビデオゲームを作る技法で，すでに化石となってしまった「疑似3D」に興味を持ちました．「疑似3Dでかんたんアウトラン」 という記事を見つけたので，Grok4でPyxelに変換してみました． Grok4は，Grok3よりも正確なコードを出力するようです．

### 2025-11-08

プログラミングなどは，AIか，文系管理職に任せておけばよいのでしょう．

### 2025-11-09

地上波でスノードーム博物館をやっていました．
前回作った物理エンジンミニを使うと，スノードームデモができるかもしれません．
重力加速度を極端に小さくすれば，水中での動きを疑似れる気がします．時間がある時にやってみようかなと思います．

### 2025-11-10

まじ寒いですが，ちょっと出かけようと思います．
最後に，野球とか，ゴルフとか，のゲーム作ろうかなと思います．
コロナ禍の時，アマビエという新型ウィルスと闘うゲーム作ったから，次は市街地で熊を倒すゲームを作ろうかなと思います．

### 2025-11-27

今年は生成AIを使って，Chip8のコードをPyxelコードに変換して遊びました．色を塗ったりして，レトロゲームっぽく仕上げてみました．JavaScriptの実装は容易にPyxel化できます．プログラム変換が容易になることを考えると，ゲームの進化樹で絶滅した実装を容易に復刻できるかもしれません．とは言え，その領域は，無論技術的には模擬器で占められているわけですが，絶滅したビデオゲームをさらに進化させるには、生成AIの力を借りるのがいいでしょう．Chip8からPyxelへの例では，単に色を塗っているだけですが，キャラクタやサウンドを変更してしまえば，世界観を変えることもできるでしょう．

以上