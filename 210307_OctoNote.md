## Octo研究記

### はじめに

ファミコン向けに雪合戦ゲームを作っている人がいたので，僕もchip8向けに新作ゲームを作ってみることに．

### 2021-03-07

私もchip8で新作ゲーム作りはじめないと．とか，100周遅れぐらいかな．
octoというchip8開発環境を発見して，最近遊んでる．まず，pongを移植(記法変換)しているとこ．
cf. https://johnearnest.github.io/Octo/

### 2021-03-08

pongの移植(記法変換)ができた．アセンブリ言語をocto記法に変更しただけ．リファクタリングすると見通しがよくなると想像するが，疲れたので，ここまで．octo記法にも習熟したので，オリジナルゲームを検討するか．

![](https://github.com/jay-kumogata/Nostalgia/blob/main/octo/screenshots/pong02.png)

このurlでつながるみたい．
cf. https://johnearnest.github.io/Octo/index.html?key=jI2EPcN9

### 2021-03-11

octoアセンブリ言語のサンプルdeep8のキャラクタとタイトルを変更しただけの新作ゲームができました．アマビエがお札で疫病を退散させるゲームです．疫病の日本上陸を阻止してください．A/S/Dキーか，←/↓/→キーで操作できます．#chip8 #レトロゲーム #RetroGaming 
cf. https://johnearnest.github.io/Octo/index.html?key=yGBhxexA

### 2021-03-12

Octoアセンブリ言語のサンプルゲームDeep8のキャラクタとタイトルを変更した新作ゲームが完成しました．アマビエがお札を投げて疫病を退散させるゲームです．疫病の日本上陸を阻止してください．A/S/Dキーか，←/↓/→キーで操作できます．#chip8 #octo #アマビエ 
cf. https://johnearnest.github.io/Octo/index.html?key=yGBhxexA

### 2021-03-13

キャラクタ変更だけでゲームを作るのは結構簡単．ゲームロジックとキャラクタを組み合わせることで，新作ゲームは完成．

### 2021-03-14

なんか外国の方にcodeというリストに加えていただいた．おそらくcodeを書く人というリストなんだろうけど．しかし，最近書いてるのは，謎のoctoアセンブリ言語だし，アマビエゲーム作ってるだけだし．

### 2021-03-15

A new game has been completed by changing characters  of a sample game of the Octo language. It is a game in which Amabie throws Ofuda to disperse the plagues. Stop them from landing in Japan. It can be operated with the A / S / D keys. #chip8 #octo 
cf. https://johnearnest.github.io/Octo/index.html?key=rW3O5zrM

Please refer to the following URLs for Amabie(*1) and Ofuda(*2). Now in Japan, Amabie has been a character to overcome the COVID-19. I hope it will subside and the Tokyo Olympics will be held.
- (*1) https://en.wikipedia.org/wiki/Amabie
- (*2) https://en.wikipedia.org/wiki/Ofuda

### 2021-03-16

ドット絵を描いたのいつぶりだろう．アマビエのお墓は結構うまく描けたかな．1984年頃に，SHARP PC-1245でマンホールライクなゲームを作った時以来かな．

### 2021-03-17

The pong was ported (notation conversion). I just changed the assembly language to octo notation. Refactoring will improve the readability, but I'm tired, so that's it. I'm also familiar with octo notation, so I will consider an original game. #chip8 
cf. https://johnearnest.github.io/Octo/index.html?key=973uE4zV

![](https://github.com/jay-kumogata/Nostalgia/blob/main/octo/screenshots/pong03.png)

### 2021-03-20

タイトルは80年代ナムコ風に，波キャラは伝統的な青海波模様風に，煙幕キャラはアニメーション風に，それぞれ修正しました．はじめてでも上手に描ける 入門！ドット絵道場（2021年・ナツメ社刊）という本を参考にしました．#アマビエ #amabie #chip8 #octo cf. https://johnearnest.github.io/Octo/index.html?key=cXOhX6AA

そして，最後にスクリーンショット．

![](https://github.com/jay-kumogata/Nostalgia/blob/main/octo/screenshots/amabie11.png)
![](https://github.com/jay-kumogata/Nostalgia/blob/main/octo/screenshots/amabie15.png)
![](https://github.com/jay-kumogata/Nostalgia/blob/main/octo/screenshots/amabie14.png)

### 2021-03-21

新しいものを作ると学ぶことが多い．35年ぶりにドット絵を作ってみたが，以前よりはうまくなった．
昔懐かしいゲームのキャラクタだけ，作ってみた．8ピクセル×8ピクセル×2色で，どこまでできるか．

### 2021-03-22

【まとめ】
- キャラクタ変更を使うと簡単に新しいゲームができあがる(いわゆるリノベーションに近い)
- キャラクタの出来具合でゲームの印象が変わる(日本のゲームの優位性は，現時点でもここにあると推認)
- ナムコのキャラデザインへのこだわりはぜくう氏論文(ゲームラボ2021年1月号)でも指摘
- キャラクタ変更の繰り返しは，新しいゲーム(いわゆるイノベーション)を生みづらく
- テトリスやマイクラのような新ジャンルを開拓するゲームは海外発が多い(日本ゲーム界の課題で，漫画やアニメを超越できない理由)
- 漫画には少年ジャンプといったシリコンバレーモデル(イノベーション生産工場)が存在
- アニメやゲームには存在しないため，将来的にゲームは漫画の下流工程に(鬼滅の刃ゲームが早晩ローンチ)

### 2021-04-04

chip8向けの垂直型ブロック崩し
[vbirx](https://github.com/badlogic/chip8/blob/master/roms/sources/VBRIX.SRC)
をoctoに移植(記法変換)しはじめる．
chip8のアセンブリ言語とocto言語の対応(一部)は，次の通り．

| アセンブリ言語 | octo言語 |
|---------------|----------|
| mov v0, v1 | v0 := v1 |
| add v2, v3 | v2 += v3 |
| skne v4, v5 | if v4 == v5 then |
| skeq v6,v7 | if v6 != v7 then |
| jmp label | jump label |
| jsr label | label |

chip8のアセンブリ言語も複数の記法あるようで，ソースコードで微妙に異なる．

### 2021-04-07

octo版vbrixが完成した．
cf. https://johnearnest.github.io/Octo/index.html?key=drtrCk7o

特に，下記の処理は興味深い．
- ボールとブロックの衝突を検知すると，どのブロックに衝突したかをXY座標を3で割り論理的な座標を求める（192行から199行まで）
- さらに論理的な座標を3倍して物理的な座標を求めて，その座標のブロックを消している（200行から209行まで）

そして，最後にスクリーンショット．

![](https://github.com/jay-kumogata/Nostalgia/blob/main/octo/screenshots/vbrix01.png)
![](https://github.com/jay-kumogata/Nostalgia/blob/main/octo/screenshots/vbrix04.png)

### 2021-04-09

SuperChip8って，よくわかってなかったけど，hires命令で，高解像度(128x64)に切り替わって，16x16スプライトが使えるみたい．
なんかShootingとか作れるかな．

以上