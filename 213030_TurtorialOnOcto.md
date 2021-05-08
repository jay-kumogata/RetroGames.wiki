___

## Octoで学ぶChip8アセンブリ言語

### はじめに

小学生向けにアセンブラを教えていく企画です．
Z80を題材にしてもよいのですが，結構複雑なので，超簡単なアセンブリ言語を題材にしましょう．
世界中で何人このチュートリアルを必要としているかは不明ですが，もしいるとしたら将来はIT長者かもしれません．

### chip8とは

1977年に設計された仮想マシンです．
ゲームを作るのに適しており，現在でもマニアがゲームを作り続けられています．
octoは，chip8を開発するための環境で，エディタやアセンブラなどが一緒になっています．
だから，とても簡単にゲームが作れます．

### chip8入門

chip8についての説明は避けて通れません．
さまざまな言語で開発されたchip8エミュレータの記事
[[1]](https://qiita.com/yukinarit/items/4bdc821f1e46b0688d0d)
[[2]](https://qiita.com/whisper0077/items/b87f9a346fdf522a40fa)
があります．

これらの記事を読めば，概ね理解できると思います．
特に，命令セットの説明があるので，どんな命令があるかは理解しておいてください．

### octo入門

chip8は非常に古いので，昔のアセンブリ言語の記法を使ってプログラミングされています．
octoはalgol系の記法を用いて，アセンブリ言語を記述しやすくしています．
それでは，簡単な例を見ながら，octoについて説明していきます．

まず，pongのサンプルを開いてみましょう．
cf. https://johnearnest.github.io/Octo/index.html?key=oHPV39w-

![](https://raw.githubusercontent.com/jay-kumogata/Nostalgia/main/octo/screenshots/pong04.png)

pongという古いゲームが動き出すので，左上の×を押してください．
謎のカラフルなコードが表示されましたか．
中身は説明せずに，動かしてみましょう．（リストよりランです．）
左上にRunというボタンがありますので，それをクリックしてみてください．
ボールが動き出しますね．
[1][Q][4][R]キーで左右のパドルを動かして，ボールを跳ね返します．
跳ね返せないと相手に点数が入ります．
そして，左上の×を押すと，元の画面に戻ります．
はい．それだけのコードです．

次に，コードを説明していきます．

	61 : main
	62   va := 2  # Set left player X coord.
	63   vb := 12 # Set left player Y coord.
	64   vc := 63 # Set right player X coord.
	65   vd := 12 # Set right player Y coord.

octoでは，mainは特別なラベルです．
コードは，ここを起点にして動作します．
レジスタvaには，左のプレイヤのX座標を保存します．
レジスタvbには，左のプレイヤのY座標を保存します．
レジスタvcには，右のプレイヤのX座標を保存します．
レジスタvdには，右のプレイヤのY座標を保存します．

	67   i := paddle    # Get address of paddle sprite
	68   sprite va vb 6 # Draw left paddle
	69   sprite vc vd 6 # Draw right paddle

レジスタiに，パドルのスプライトのアドレスを設定します．
レジスタva,vbの位置に縦6ピクセル分(左パドル)を表示します．
レジスタvc,vdの位置に縦6ピクセル分(右パドル)を表示します．

	71  ve := 0    # Set score to 00
	72  draw_score # Draw score

レジスタveに，初期スコア(00)をセットして，表示します．
左のプレイヤが1の位で，右のプレイヤが10の位に保存されます．

	74   v6 := 3 # Set X coord. of ball to 3
	75   v8 := 2 # Set ball X direction to right

レジスタv6に，ボールのX座標(3)をセットします．
レジスタv8に，ボールのX方向(右)をセットします．

	77 : big_loop
	78   v0 := 0x60  # Set V0=delay before ball launch
	79   delay := v0 # Set delay timer to V0

big_loopは，このゲームのメインループです．
レジスタv0に，ボール発射までの待ち時間(60)をセットします．
ディレイタイマーに，v0の値(60)をセットします．
ディレイタイマーは，1/60秒毎に1減じられます．

	81 :dt_loop
	82   v0 := delay                  # Read delay timer into V0
	83   if v0 != 0 then jump dt_loop # Read again delay timer if not 0

次に，v0にディレイタイマーの値を読み込みます．
v0が0でなければ，dt_loopに戻ります．
したがって，ディレイタイマーが0になるまで，待ちを発生されることができます．
ちなみに，1/60秒 x 60回 = 1秒間の待ちが発生します．
このような待ち方のことを，ビジーウェイト(busy wait)と呼びます．
何度もチェックするので，忙しい(busy)という意味です．

(続く)

___

Copyright (c) 2021 Kumogata Jay. All Rights Reserved.