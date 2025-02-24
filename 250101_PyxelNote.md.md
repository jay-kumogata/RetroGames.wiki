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

### 2025-01-15

なんかドット絵は，もっとpico8みを出さないと駄目かも．

### 2025-01-26

Pyxelの公式本が，我が家にも着弾しました．
Pyxel界隈に貢献してるから，献本いただけたのかと勘違いしたら，楽天ブックスからでした．
無意識のうちに，予約していたみたいです．

### 2025-02-01

コロナ禍時代に，Chip8でMastermindを[復刻](https://github.com/jay-kumogata/PyxelChip8/tree/main/games/mastermind)しました．
数字の代わりに麻雀牌を使うことを試してみたのですが，4x5ピクセルでは上手に表現できませんでした．
その後に，Pyxelで遊ぶようになったので，Pyxelで麻雀牌を描いて，PythonでMastermindを動かせないか，考えてみました．

### 2025-02-07

去年の夏頃に，今度は麻雀を作ろうと思い，ドットを置きました． 完成が遠いので，とりあえず，麻雀牌を表示するデモを作ってみました． 
まぐち氏作の「[mahjong! #アイロンビーズ #ドット絵 #麻雀 #mahjong](https://x.com/maguchi_tweet/status/876398803732934657)」を参考にしました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/mahjong/screenshots/mahjong01.png" width="192">

### 2025-02-24

Pyxelでも，MasterMindを作ってみることにしました．
新型コロナの自粛期間(いわゆる，ステイホーム)に，Octoという開発環境で，Chip8向けのゲームを作っていました．
2021年11月頃には，[MasterMind](https://github.com/jay-kumogata/PyxelChip8/tree/main/games/mastermind)を作りました．
もう少し正確に言うと，元々バイナリが存在していたので，それをOcto環境で逆アセンブルして，Octoアセンブラのソースコード(.o8)を作成しました．
そのソースコードに，昔の雑誌に掲載されていたコメントを転記して完成したのが，[Octo版](https://johnearnest.github.io/Octo/index.html?key=ZcpKkcEl)でした．

今回は，深く考えずに，Octo版のロジックを，ほぼそのままPythonに移植しました．
そして，ロジックの方は，ほぼ完成しました．
ドットバー(位置と数字共に一致)とホワイトバー(数字のみ一致)を調べるアルゴリズムに，少し手間取ったのです．
が，分かってしまえば，簡単でした．

以上