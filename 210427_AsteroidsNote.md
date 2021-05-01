___

## アステロイド開発記

つぶやきながら，アステロイドを開発する記録．

### 2021-04-27

数式でゲームが作れるのか，という不思議な問いを思いつく．そういえば，過去にアステロイドという古いゲームのhaskell実装を調査したことが．隕石の形を少し改良して，そのまま放置．今週は，この話題を，privateではやろうかな．そして，また飽きたら放置．

### 2021-04-28

自機が円だったので三角形に変更．ミサイル発射と同時に向きを変えるように改造．prelude.atan2を使うとなぜかうまくいく．点数はダミーで表示．monadchip8と違いmonadを使わないpureなasteroid実装．数式というか，経過時間に応じて状態が変化するシミュレータという感じかな．

![](https://github.com/jay-kumogata/Nostalgia/blob/main/asteroids/screenshots/asteroids01.png)

### 2021-04-29

emacs環境を整えて，haskell modeを最新化．.emacs.d/init.elにいろいろ書いて使いやすく．これで結構時間を使ったので，続きはまた明日かな．ダミー表示だった点数はちゃんと表示するように．ただ，ミサイルを撃つ度に点数が増えるロジックにしたので，どんどん点数が増える変なゲームに．

![](https://github.com/jay-kumogata/Nostalgia/blob/main/asteroids/screenshots/asteroids02.png)

### 2021-05-01

Atari Asteroids 参考
- [Golden age of arcade video games](https://en.wikipedia.org/wiki/Golden_age_of_arcade_video_games)
- [Atari Asteroids](https://t-lcarchive.org/atari-asteroids/)
- [Atari Asteroids: Creating a Vector Arcade Classic](https://arcadeblogger.com/2018/10/24/atari-asteroids-creating-a-vector-arcade-classic/)

___
Copyright (c) 2021 Kumogata Jay. All Rights Reserved.