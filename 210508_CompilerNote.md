## 関数型言語の翻訳系研究記

### 2021-05-08

project案
- chip8命令(octo記法)への射影(関数型言語の簡単な翻訳系を，chip8命令に変換 / 面白くないので放置)

### 2021-05-09

昨日の夜，昔読んだプログラミングhaskellという本の17章に説明されていた簡単な翻訳系を思い出す．githubに[コード片](https://github.com/singleheart/programming-in-haskell/blob/master/ch17/compiler.hs)があったので，動かしてみることに．

例えば，

	> stack ghci
	> :l compiler.hs
	> eval (Val 1)
	1

とか．(続く) evalは評価系なので，(Val 1) :: Exprを渡すと，1を返す．

	> eval (Add (Val 1) (Val 3))
	4

加算もできる．1+3=4．ここでは，Expr型の木構造から開始しているが，前処理として構文解析系が存在して，

	1 + 3

を

	(Add (Val 1) (Val 3)) :: Expr

には変換する前提とのこと(東北大学住井先生曰く)．

いよいよ本題．これを翻訳系に喰わせてみると，

	> comp  (Add (Val 1) (Val 3))
	PUSH 1 (PUSH 3 (ADD HALT))

という機械語が生成される．PUSHはスタックに値を積む命令，ADDはスタックから2つ値をPOPして加算してスタックに積む命令，HALTは終了する命令．(続く) 

つまり，スタックは，

	[]	PUSH 1
	[1]	PUSH 3
	[3 1]	ADD
	[4]	HALT

という風に変化する想定(スタックの説明をするときに，必ずカフェテリアのトレイの話が出てくるが，今でも同じ説明なのかな)．

最後に実行系で機械語を動かしてみると，

	> exec (PUSH 1 (PUSH 3 (ADD HALT))) []
	[4]

となり，めでたしめでたし．関数型言語を実用するかはともかく，仮想マシンを理解するサンプルとしては結構よいと思う．スタックマシンを想定だが，レジスタマシンの場合は，後処理でスタックトップをレジスタに割り付けると高速化できる．バローズB5000と同様に．

(眠いので休みます．)

### 2021-05-10

夜になり，Chip8命令への変換系を書きました．コードはgithubの方に後日あげますが，宣言としては下記の通り．

	octo :: Code -> Int -> OctoCode

スタックマシン用コード(Code)と利用可能な先頭のレジスタno.を渡すと，Chip8用コードを出力する．例えば，

	> octo (PUSH 1 (PUSH 3 (ADD HALT))) 0
	LDR (Reg 0) (Imm 1) (LDR (Reg 1) (Imm 3) (ADR (Reg 0) (Reg 1) (EXIT (Reg 0))))

というように変換される．LDRはロード(レジスタ)命令，ADRは加算(レジスタ)命令．(Reg 0)は，レジスタv0，(Imm 1)は，直値(1)を表しています．

最終的には，octo記法を出力するコードを書けば，

	v0 := 1
	v1 := 3
	v0 += v1
	exit (計算結果はv0に)

を出力できる(はず)です．

【補足】Chip8にはスタックはあるのですが，リターンアドレスだけです(データスタックは存在しない)．ここでは，スタックをレジスタ(v0~ve)で代用しました．

### 2021-05-11

関数型言語の翻訳系と，Chip8命令(Octo記法)への変換系について，いろいろつぶやきましたが，tweetの方は消して，[wiki](https://github.com/jay-kumogata/Nostalgia/wiki/210508_CompilerNote)にまとめました．

変換系コードも載せておきました．コーディングは運動不足になるので，しばらくお休み．

【参考】変換系コード(compiler.hsに追記)

	-- Chip8命令(Octo記法)への変換系
	  
	data Op
	  = Imm Int
	  | Reg Int
	  deriving (Show)
	
	data OctoCode
	  = EXIT Op
	  | LDR Op Op OctoCode
	  | ADR Op Op OctoCode
	  deriving (Show)

	octo :: Code -> Int -> OctoCode
	octo HALT r = EXIT (Reg (r-1))
	octo (PUSH n c) r = (LDR (Reg r) (Imm n) (octo c (r+1)))
	octo (ADD c) r = (ADR (Reg (r-2)) (Reg (r-1)) (octo c (r-1)))

### 2021-05-12

昨日の夜(今日の朝)に，Chip8コードをOcto記法で出力する系を書きました．コードはgithubの方に後日あげますが，宣言としては下記の通り．

	octostr :: OctoCode -> [String]

Chip8コードを入力すると，Octa記法でのStringリストで返却します．例えば，(続く)

	> octostr (LDR (Reg 0) (Imm 1) (LDR (Reg 1) (Imm 3) (ADR (Reg 0) (Reg 1) (EXIT (Reg 0)))))
	["v0 := 1","v1 := 3","v0 += v1","exit"]

というように変換されます．Octo記法では，":="は代入を，"+="は加算をそれぞれ表しています．そして，最後に，(続く)

	> mapM_ putStrLn ["v0 := 1","v1 := 3","v0 += v1","exit"]
	v0 := 1
	v1 := 3
	v0 += v1
	exit

というようにOctoアセンブリ言語のコードが出力されます．ちなみに，putStrLnの型は，

	> :t putStrLn
	putStrLn :: String -> IO ()

なので，mapではなくて，mapM_を使います(haskell，よくわからない)．

これまでの成果をまとめると，

	> mapM_ putStrLn (octostr (octo (comp (Add (Val 3) (Val 1))) 0))
	v0 := 3
	v1 := 1
	v0 += v1
	exit

という翻訳系が作れます．ただ，octoの宣言を，

	octo ::  Int -> Code -> OctoCode

にすると，関数連接(.)でもう少しエレガントにかけるかもしれないです．

【参考】出力系コード(compiler.hsに追記)

	-- Octoアセンブリ言語の出力系
	
	tostr :: Op -> String
	tostr (Imm n) = show n
	tostr (Reg n) = "v" ++ (show n)
	
	octostr :: OctoCode -> [String]
	octostr (EXIT op) = [ "exit" ]
	octostr (LDR op1 op2 oc)
	  = [ (tostr op1) ++ " := " ++ (tostr op2) ] ++ (octostr oc)
	octostr (ADR op1 op2 oc)
	  = [ (tostr op1) ++ " += " ++ (tostr op2) ] ++ (octostr oc)

### 2021-05-13

昨日，関数合成(.)を使うとエレガントに書けるといいましたので，少しやってみました．まず，

	octo' :: Code -> OctoCode
	octo' c = octo c 0

という関数を定義します．すると，

	> ((mapM_ putStrLn) . octostr . octo' . comp) (Add (Val 3) (Val 1))
	v0 := 3
	v1 := 1
	v0 += v1
	exit

というような書き方もできます．unixのpipe(|)のように使えます．また，

	> mario = (mapM_ putStrLn) . octostr . octo' . comp
	> mario (Add (Val 3) (Val 1))
	v0 := 3
	v1 := 1
	v0 += v1
	exit

というように，1関数(関数名に意味はありません)として定義もできます．

haskell言語のさして広くはない応用分野として，今回紹介した言語処理系があります．私が楽しみで書いているような仮想機械を書くのには，あまり適さないです．チューリング機械もラムダ代数も，計算できることに違いはなので，あとは書きやすい言語を選べばいいんでしょうけど(原理原則としては)．ただ，自然言語と同様にプログラミング言語にも習得コストがかかるので，既存の言語に似た記法で新しい概念を詰め込んで，生産性を高めることを，言語開発者の方々はされているのだろうと想像します．そういった意味では，言語開発者の方々を，とても尊敬します．

以上