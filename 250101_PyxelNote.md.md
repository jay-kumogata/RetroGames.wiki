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

なんかドット絵は，もっとpico8みを出さないと駄目かもしれません．

### 2025-01-26

Pyxelの公式本が，我が家にも着弾しました．
Pyxel界隈に貢献してるから，献本いただけたのかと勘違いしたら，楽天ブックスからでした．
無意識のうちに，予約していたみたいです．

### 2025-02-07

去年の夏頃に，今度は麻雀を作ろうと思い，ドットを置きました． 完成が遠いので，とりあえず，麻雀牌を表示するデモを作ってみました． 
まぐち氏作の「[mahjong! #アイロンビーズ #ドット絵 #麻雀 #mahjong](https://x.com/maguchi_tweet/status/876398803732934657)」を参考にしました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/mahjong/screenshots/mahjong01.png" width="192">

### 2025-02-19

頭の中で，できるなって，わかって，できるから作るのやめようと思うのですが，時間がある時に作っちゃって，できて持て余すことが多いです．そして，githubにあげたり，Xでポストしたりしています．

### 2025-05-18

chip8アセンブラからpyxelへの変換ですが，1.8KLだと難しいみたい．grok3の場合．もう少し進化したら，また試そう．仕方ないから，散歩に．

### 2025-05-21

Chip8からPyxelへの変換は，限界が見えてきたので，視点を変えて，古いBASICをターゲットに．
検索する中で，古いゲームをJavaScriptで実装している
[サイト](https://gist.github.com/straker/)
を発見．BASICで書かれているのではなく，基本的な構造のみ(basic)という意味．

Grok3で
[Frogger](https://gist.github.com/straker/82a4368849cbd441b05bd6a044f2b2d3)
をPyxelに変換．また動いてしまう．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/frogger/screenshots/frogger01.gif" width="208">

以上