## Pyxelによるゲーム開発記（2024年編）

### はじめに

レトロゲームエンジン [Pyxel](https://github.com/kitao/pyxel) によるゲーム開発の記録です．

### 2024-04-20

チョコボの不思議なダンジョン2をクリアしてから，何度かローグライクを作ろうとしましたが，その都度，挫折しました．
TCODライブラリを使った[ローグライクチュートリアル](https://rogueliketutorials.com/tutorials/tcod/v2/)を発見したので，
Pyxelライブラリに移植しながら，勉強していくことにしました．

今日は，ローグライクチュートリアルの[Part0](https://rogueliketutorials.com/tutorials/tcod/v2/part-0/)と[Part1](https://rogueliketutorials.com/tutorials/tcod/v2/part-1/)を移植しました．
画面上でプレイヤーを動かせるようになりました．

画面表示とキー入力以外は，TCOD版のコードを流用することにしました．
画面表示について，TCOD版では，キャラクタ('@')が表示されますが，Pyxel版では，暫定的にピクセルを表示しています．
また，キー入力について，TCOD版では，イベントキューを使って処理していますが，Pyxel版では，直接キー入力を検出して処理しています．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue01.gif" width="360">

### 2024-04-21

今日は，ローグライクチュートリアルの[Part2](https://rogueliketutorials.com/tutorials/tcod/v2/part-2/)を移植しました．
壁と床を使って，マップを実装しました．
プレイヤー(白色)は，床(水色)の上は歩けるのですが，壁(青色)にぶつかると先に進めません．
次は，ダンジョンを自動生成していきます．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue02.gif" width="360">

### 2024-04-27

今日は，[Part3](https://rogueliketutorials.com/tutorials/tcod/v2/part-3/)を移植しました．
ダンジョンが自動生成されるようになりました．
ダンジョンを作成するのに，TCODライブラリが必要になったので，そこはそのままにしました．
ブレゼンハムのアルゴリズム(近似的な直線を引くアルゴリズム)を使って，部屋間の通路を描いています．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue03.gif" width="360">

### 2024-04-28

今日は，[Part4](https://rogueliketutorials.com/tutorials/tcod/v2/part-4/)を移植しました．
自分の周辺だけが明るくなり，よく見えるという演出を追加しています．
これも，TCODライブラリに含まれている機能を使っています．
TCODライブラリには，ローグライクを作る上で便利な機能が揃っているようです．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue04.gif" width="360">

### 2024-05-04

今日は，[Part5](https://rogueliketutorials.com/tutorials/tcod/v2/part-5/)を移植しました．
ダミーの敵(オークとトロール)が登場します．登場するだけで，まだ動きません．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue05.gif" width="360">

### 2024-05-05

今日は，[Part6](https://rogueliketutorials.com/tutorials/tcod/v2/part-6/)を移植しました．
ダミーの敵(オークとトロール)が登場します．
敵が移動して，近接攻撃すると，敵が死ぬようになりました．
自分のHPがなくなると，自分も死ぬようになりました．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue06.gif" width="360">

### 2024-05-11

今日は，[Part7](https://rogueliketutorials.com/tutorials/tcod/v2/part-7/)を移植しました．
メッセージログを表示する必要が出てきたので，ピクセル表示から，キャラクタ表示(4x5ピクセル)に変更しました．
画面の下の方に，HPとメッセージが表示されるようになりました．
ローグライクっぽい画面になってきました．
また，メッセージログの窓を開くことで，過去のメッセージも確認できます．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue07.gif" width="360">

### 2024-05-12

今日は，[Part8](https://rogueliketutorials.com/tutorials/tcod/v2/part-8/)を移植しました．
アイテムが登場して，拾ったり，捨てたりできるようになりました．
アイテムの窓を開いて，使うこともできます．
ポーションを拾って，使うとHPが回復します．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue08.gif" width="360">

### 2024-05-18

今日は，[Part9](https://rogueliketutorials.com/tutorials/tcod/v2/part-9/)を移植しました．
アイテムとして，巻物が使えるようになりました．
混乱する巻物，光の巻物，火の玉の巻物が追加されました．
火の玉の巻物を使うと，指定した範囲内の敵にダメージを与えることができます．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue09.gif" width="360">

### 2024-05-19

今日は，[Part10](https://rogueliketutorials.com/tutorials/tcod/v2/part-10/)を移植しました．
セーブ機能とロード機能を実装しました．
ゲームを途中で終了させると，自動的にセーブされます．
タイトル画面で，「続きからはじめる」を選択すると，ゲームがロードされて，続きから遊べます．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue10.gif" width="360">

### 2024-05-24

最近ローグライクのソースリストを読んでますが，何度も設計を繰り返したんだろうなという感じがします．
欧州の古い建造物を見たような，なんか尊さすら感じるレベルです．
おそらく，最初のローグの設計が良かったんだろうなとも考えています．
月まで言っていたのですから，70年代の米国のレベルは高かったんでしょう．

私は学校には通ったのですが，プログラミングはほぼ独学でした．
プログラミングの学習で，最も役立ったのは，他の人が書いたソースを読むことでした．
フレンチのシェフが，皿に残ったソースを舐めて，味を学ぶという話がありますが，
プログラミングでも，そういうことがあるかもしれません．
ただ，今は，正しく教育がされているのでしょう．
当時は，Turbo Pascalでした．

### 2024-05-25

今日は，[Part11](https://rogueliketutorials.com/tutorials/tcod/v2/part-11/)を移植しました．
ダンジョンに階段（'>'）を追加しました．
階段を降りると，新しいダンジョンが現れます．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue11.gif" width="360">

### 2024-05-26

今日は，[Part12](https://rogueliketutorials.com/tutorials/tcod/v2/part-12/)を移植しました．
ダンジョンの下の階に行くほど，難しくなるように調整しました．
具体的には，アイテムが少なくなり，敵がたくさん出てきます．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue12.gif" width="360">

### 2024-06-01

今日は，[Part13](https://rogueliketutorials.com/tutorials/tcod/v2/part-13/)を移植しました．
ダンジョンに剣と鎧が配置されるようになりました．
剣と鎧を装備すると，攻撃と防御が上昇するようになりました．
チュートリアルもこれで完了ですが，引き続き改造していこうと思います．

<img src="https://github.com/jay-kumogata/RetroGames/blob/main/pyxel/pyxelrogue/screenshots/pyxelrogue13.gif" width="360">

### 2024-06-07

タイトルをPyxelRogueに変更しました．
[github](https://github.com/jay-kumogata/RetroGames/tree/main/pyxel/pyxelrogue)の方にも反映しました．
元々の計画では，ここからキャラクタのサイズや色を変更して，かっこよくする予定でした．
が，飽きてしまったので，多分別のことをはじめてしまうと思います．

以上