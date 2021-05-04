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

### 2021-04-30

Atari社Asteroidsのhaskell実装．点数ロジックを追加，隕石を分裂させたら100点，消滅させたら500点にしてみた．何もないよりも，点数が増える方がやる気が出ることが分かった．IOモナドを使わなと副作用が書けなくて，結局同じことを2度も3度も書くことに．haskellには，IOモナドが必須かなと．

### 2021-05-01

純粋関数型で状態遷移を記載しようとすると，

	next_state1,...,n = now_state1,...,n
	where
	  next_state1 = update_state1 ( now_state1 )
	  ...
	  next_staten = update_staten ( now_staten )

みたいになって，同じよう更新処理(update_state1,...,n)を何度も書かないといけない．

具体的には，

- 次の状態での隕石を計算するロジック
- 次の状態での点数を計算するロジック

が，ほぼ同じなのだが，一緒には記載できなかった．計算を
- ラムダ計算と捉えるか，
- チューリング機械と捉えるかで，

直感的な記述が違うのだろうなといつも思うわけです．数式で考える人にいいのかな．

Atari Asteroids 参考
- [Golden age of arcade video games](https://en.wikipedia.org/wiki/Golden_age_of_arcade_video_games)
- [Atari Asteroids](https://t-lcarchive.org/atari-asteroids/)
- [Atari Asteroids: Creating a Vector Arcade Classic](https://arcadeblogger.com/2018/10/24/atari-asteroids-creating-a-vector-arcade-classic/)

### 2021-05-02

真夜中に目が覚めてしまったので，少しウォーキング．9月まではコードを書くのをやることに（禁コーディング）．ということで，ここまでの[成果](https://github.com/jay-kumogata/Nostalgia/tree/main/asteroids)をgithubに上げました．[開発記](https://github.com/jay-kumogata/Nostalgia/wiki/210427_AsteroidsNote)もwikiに上げました．そして，ステイホーム連休もDAY2に．

### 2021-05-03

ステイホーム連休DAY3．昨日は1日中寝てしまった．1990年代後半に，NY観光したことがあり，1日だけ大雪が嵐のようになって，仕方ないのでホテルで1日寝てたことを思い出した．1泊200ドルぐらいだったから，もったいなかったけど，いい思い出かも．その時も疲れたんだけど，1日寝たら元気になった．

### 2021-05-04

ステイホーム連休DAY4．動かし方を書いておきますね．

	> (gitの方から適当にdownload / cloneします)
	> stack install gloss
	> stack ghc Asteroids.hs
	> ./Asteroids.exe

左クリックで弾を撃って，隕石を分裂させていきましょう．小さな隕石は消滅させられます．隕石にあたるとゲームオーバー．右クリックでリプレイです．

___
Copyright (c) 2021 Kumogata Jay. All Rights Reserved.