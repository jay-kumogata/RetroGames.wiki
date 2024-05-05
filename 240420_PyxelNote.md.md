## Pyxelによるゲーム開発記（2024年編）

### はじめに

レトロゲームエンジン [Pyxel](https://github.com/kitao/pyxel) によるゲーム開発の記録です．

### 2024-04-20

チョコボの不思議なダンジョン2をクリアしてから，何度かローグライクを作ろうとしましたが，その都度，挫折しました．
tcodライブラリを使った[ローグライクチュートリアル](https://rogueliketutorials.com/tutorials/tcod/v2/)を発見したので，
pyxelライブラリに移植しながら，勉強していくことにしました．

今日は，[Part0](https://rogueliketutorials.com/tutorials/tcod/v2/part-0/)と[Part1](https://rogueliketutorials.com/tutorials/tcod/v2/part-1/)を移植しました．
画面表示とキー入力については，tcodからpyxelに移植しました．
tcodでは，キャラクタ('@')が表示されますが，pyxelでは，暫定的にピクセルを表示しています．

![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/roguelike/screenshots/roguelike01.gif)

### 2024-04-21

今日は，[Part2](https://rogueliketutorials.com/tutorials/tcod/v2/part-2/)を移植しました．
壁にぶつかると先に進めないように実装しました．

![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/roguelike/screenshots/roguelike02.gif)

### 2024-04-27

今日は，[Part3](https://rogueliketutorials.com/tutorials/tcod/v2/part-3/)を移植しました．
ダンジョンを作成するのに，tcodライブラリが必要になったので，そこはそのままにしました．
ブレゼンハムのアルゴリズム(近似的な直線を引くアルゴリズム)を使って，部屋間の通路を描いています．

![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/roguelike/screenshots/roguelike03.gif)

### 2024-04-28

今日は，[Part4](https://rogueliketutorials.com/tutorials/tcod/v2/part-4/)を移植しました．
自分の周辺だけが明るくなり，よく見えるという演出を追加しています．
これも，tcodライブラリに含まれている機能を使っています．
tcodライブラリには，ローグライクを作る上で便利な機能が揃っているようです．

![](https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/roguelike/screenshots/roguelike04.gif)

以上