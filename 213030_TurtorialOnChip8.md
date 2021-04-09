## octoで学ぶchip8アセンブリ言語

小学生向けにアセンブラを教えていく企画です。
Z80を題材にしてもよいのですが、結構複雑なので、超簡単なアセンブリ言語を題材にしましょう。
世界中で何人このチュートリアルを必要としているかは不明ですが、もしいるとしたら将来はIT長者かもしれません。

### chip8とは

1977年に設計された仮想マシンです。
ゲームを作るのに適しており、現在でもマニアがゲームを作り続けられています。
octoは、chip8を開発するための環境で、エディタやアセンブラなどが一緒になっています。
だから、とても簡単にゲームが作れます。

### chip8入門

chip8についての説明は避けて通れません。
さまざまな言語で開発されたchip8エミュレータの記事があります。

- [RustでつくるChip8エミュレータ](https://qiita.com/yukinarit/items/4bdc821f1e46b0688d0d)
- [CHIP-8 & Golang でエミュレータ作成入門してみた](https://qiita.com/whisper0077/items/b87f9a346fdf522a40fa)
- [JavaScriptでCHIP-8をプログラミング](https://hajimete-program.com/blog/2017/05/04/javascript%e3%81%a7chip-8%e3%82%92%e3%83%97%e3%83%ad%e3%82%b0%e3%83%a9%e3%83%9f%e3%83%b3%e3%82%b0/)

これらの解説を読めば、概ね理解できると思います。
命令セットの説明があるので、どんな命令があるかは理解しておいてください。

### octo入門

chip8は非常に古いので、昔のアセンブリ言語の記法を使ってプログラミングされています。
octoはalgol系の記法を用いて、アセンブリ言語を記述しやすくしています。
それでは、簡単な例を見ながら、octoについて説明していきます。

まず、pongのサンプルを開いてみましょう。
cf. https://johnearnest.github.io/Octo/index.html?key=jI2EPcN9

![](https://raw.githubusercontent.com/jay-kumogata/Nostalgia/main/octo/screenshots/pong04.png)

pongという古いゲームが動き出すので、左上の×を押してください。
謎のカラフルなコードが表示されましたか。
中身は説明せずに、動かしてみましょう。（リストよりランです。）
左上にRunというボタンがありますので、それをクリックしてみてください。
ボールが動き出しますね。
[1][4][C][D]キーで左右のパドルを動かして、ボールを跳ね返します。
跳ね返せないと相手に点数が入ります。
そして、左上の×を押すと、元の画面に戻ります。
はい。それだけのコードです。

次に、コードを説明していきます。

	61 : main
	62   va := 2  # Set left player X coord.
	63   vb := 12 # Set left player Y coord.
	64   vc := 63 # Set right player X coord.
	65   vd := 12 # Set right player Y coord.

octoでは、mainは特別なラベルです。
コードは、ここを起点にして動作します。