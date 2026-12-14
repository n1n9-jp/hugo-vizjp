+++
draft = false
author = "矢崎裕一"
title = "歪みは誤りではなく、視点だった──Viégas と Wattenberg「Artistic Data Visualization」"
slug = "viegas-wattenberg-artistic-data-visualization"
date = "2026-12-14"
description = "データアートの歪みは、誤りではなく視点を示す選択です。Viégas と Wattenberg は2007年、4つの作品からそう読み、中立な可視化を目指す研究者に問いを返しました。"
categories = [
    "principle"
]
tags = [
    "データアート",
    "Fernanda Viégas",
    "Martin Wattenberg",
    "論文"
]
image = "images/fig1-homes-for-sale.jpg"
+++

データを素材にしたアート作品は、分析の作法からみれば「罪」を犯しています。細部が読めない、手で位置を合わせる、像をゆがめる、偏ったデータを使う。Fernanda Viégas（フェルナンダ・ヴィエガス）と Martin Wattenberg（マーティン・ワッテンバーグ）は2007年、それらは誤りではなく、視点を示すための選択だと読みました。そのうえで、中立な可視化はそもそも作れないのではないか、説得も可視化の仕事ではないか、と研究者の側に問いを返しています。

出典は "Artistic Data Visualization: Beyond Visual Analytics" です。2007年の国際会議 HCI International 2007 の併設会議、Online Communities and Social Computing の論文集（LNCS 4564、pp. 182–191）に載った10ページの論文です。二人は当時、IBM Research の Visual Communication Lab に所属していました。「アーティストがアートを作る意図で行うデータの可視化」という定義は、この論文から引かれています。以下は、論文の節の順に沿って読みます。

<!--more-->

## 2007年、可視化は中立な分析の道具だった

論文は、可視化がどう見られてきたかから始まります。

> Data visualization is usually viewed as a tool to support analytic reasoning.

データの可視化は、ふつう分析的な推論を支える道具とみなされている、という一文です。論文はその根を、Playfair の経済のグラフに始まる科学の伝統に見ます。

当時の研究の中心は、visual analytics でした。大量で刻々と変わる情報から、可視化と数理的な推論でパターンを引き出す研究です。論文は、そこで重んじられたのが「冷静な分析（dispassionate analysis）」の道具としての可視化だった、と書きます。可視化に偏りがあれば、それは望遠鏡の色収差のような技術的な問題に見える、とも書いています。

一方で、もう一つの流れが育っていました。データにもとづくアートです。論文は、ホイットニー美術館やアルス・エレクトロニカでの展示を挙げ、技法は研究者になじみのものでも、動機と作品は新しいと見ます。

### 定義の二つの条件

論文は「アートとは何か」という問いを避け、作業上の定義を置きます。

> artistic visualizations are visualizations of data done by artists with the intent of making art.

アーティストが、アートを作る意図で行うデータの可視化、という定義です。同語反復に見えても、まとまった作品群を指せる、と論文は続けます。この定義には二つの条件が含まれています。

| 条件 | 内容 | 論文の例 |
|---|---|---|
| 実際のデータにもとづく | 図の見た目や比喩を借りるだけでは含めない | 地下鉄路線図の駅名を書き換えた Simon Patterson（サイモン・パターソン）の作品は、データと像の対応がないので除く |
| 美しさを問わない | 美しい科学の図が自動的にアートになるわけではなく、アートが美しい必要もない | 実験の顕微鏡写真は、色が美しくても、アートの意図がないので含めない |

こうした作品が出てきた理由として、論文は二つを挙げます。Flash や Processing のような道具で、スーパーコンピューターも C++ の腕もいらなくなったこと。そして、政府や企業のデータが市民の暮らしを左右し、文化の話題になったことです。アーティストがデータの持つ支配の力に取り組むのは自然だ、と論文は書きます。

## 平均した色が語るもの──Jason Salavon

最初の作家は Jason Salavon（ジェイソン・サラヴォン）です。論文は、可視化が「予想外のパターン」を見せるのに対し、Salavon の作品は日常に広くある「逃れられないパターン」を突きつける、と対比します。

![Jason Salavon「Homes for Sale」。シアトル、シカゴ、ニューヨーク、ロサンゼルス、ダラス、マイアミの6都市で、売り出し中の住宅写真100枚あまりを画素ごとに平均した6枚の像が並ぶ。どれも輪郭はぼやけ、空と地面の色だけが都市ごとに違う](images/fig1-homes-for-sale.jpg)

Fernanda B. Viégas, Martin Wattenberg "Artistic Data Visualization: Beyond Visual Analytics"（2007）Fig. 1 より引用。作品は Jason Salavon「Homes for Sale」

「Homes for Sale」は、米国の都市圏ごとに、不動産業者が載せた戸建ての写真を集めた作品です。その地域の価格帯の中央にある物件だけを選び、写真の色を画素ごとに平均します。出来上がるのは、ぼやけた家の影と、その土地の天気です。論文によれば、マイアミは空がいちばん青く、ダラスは芝生がいちばん緑です。シアトルは、陰気な灰色に覆われています。

同じ手法は、高校の卒業アルバムや、成人誌の見開き写真を年代ごとに平均した作品にも使われています。

画素の平均は、画像処理では顔認識の入力として使われてきた手法です。Salavon はその目的を裏返した、と論文は書きます。

> The artist exposes the technique as the output of his piece

手法を、作品の出力そのものとして見せている、という指摘です。個々の画像は溶けて、意味を持つ色の場になります。

## 数、時計、役員の網──科学の道具立てを借りる

二つ目は Golan Levin（ゴラン・レヴィン）らの「The Secret Lives of Numbers」です。0から100,000までの整数それぞれが、どれだけ「人気」かを見せる対話型の作品です。データは、1997年から2002年にかけて、ある検索エンジンから集めた件数です。

論文は、この作品が科学的な可視化の語彙を大きく借りていると書きます。複数の連動したパネルが並び、ダッシュボードのように問い合わせができます。中央のパネルはヒストグラムに近い表示で、右のパネルは同じ情報の行列です。行列では、1画素が一つの整数を表し、明るいほど人気があります。

0〜1,000の帯は明るく、1212 や 4545 のように同じ数字が繰り返す数は斜めの線になり、年を表す数は白い帯として浮かびます。

論文が「ひねり」と呼ぶのは、データの選び方です。一見なんの意味もない数の集まりを、なめらかな遷移やブラッシングを備えた、典型的な可視化の画面に置く。その道具立てが中立で科学的な印象を強めるほど、どんな恣意的なデータにも文化の意味が宿ることが見えてくる、という読みです。

なお、論文の文献表では、この作品の制作者に Wattenberg 自身が入っています。本文はその点に触れていません。

三つ目は、Jussi Ängeslevä（ユッシ・アンゲスレヴァ）と Ross Cooper（ロス・クーパー）の「Last Clock」です。秒・分・時の針が同心円に並び、それぞれライブ映像の細い切れ端でできています。針は回るにつれて、カメラの前の出来事を跡として残します。

論文は、数時間動かすと、時計はその場所の固有の紋章になると書きます。

> Not useful for either surveillance or video watching, the visualization succeeds in creating a powerful record of time and place.

監視にも、映像の視聴にも役立たない。それでも、時間と場所の強い記録になっている、という評価です。

四つ目は、Josh On（ジョシュ・オン）の「They Rule」（2001年）です。米国の有力企業の取締役会を、ノードとリンクのグラフで描くウェブサイトです。同じ人物が複数の会社の取締役を兼ねていることが、線の網として現れます。利用者は検索し、作った地図を保存して、メールで送れます。

論文は、金の流れを手描きのネットワーク図にした画家 Mark Lombardi（マーク・ロンバルディ）を先行者に挙げ、They Rule はそこに更新できるデータと対話の機能を加えた、と位置づけます。

## 4つの「罪」と、中立という前提

結論の節で、論文は4作品の共通点を一つに絞ります。

> Each embodies a forceful point of view.

どの作品も、強い視点を体現している。そして作品の力は、visual analytics の「さまざまな罪」を犯していることから来ている、と続けます。論文が挙げる罪を、作品ごとに並べます。

| 作品 | 分析の作法からみた「罪」 | 論文が読む効果 |
|---|---|---|
| They Rule | ノードと線が多すぎて、図が絡まる | 細部は読めなくなるが、権力の輪のあいだの結びつきの密度が読める |
| Salavon の作品 | 画像を手で位置合わせしている。定量的な結論は引き出せない | 輪郭のなさが「典型の像」になり、手作業で強調する特徴を選べる |
| Last Clock | 極座標への投影で映像がゆがみ、監視には向かない | 時計の像として成り立つ |
| The Secret Lives of Numbers | 検索件数のデータは不正確で、偏っている | 数が文化で果たす役割を考えさせる、という作品の意図が見える |

They Rule を人材紹介に使ったら要点を外す、とも書いています。作品は、資本主義の権力構造について特定の結論へ導くものだからです。

論文の結論は、次の文にまとまっています。

> These distortions are not mistakes on the part of the artists.

歪みはアーティストの誤りではない。作品の価値は、作り手が可視化に視点を表す力があると分かっていることにある、という主張です。対して、分析のための道具は、冷静な分析を妨げないよう歪みを減らそうとしてきました。

### 研究者への問い

ここから論文は、研究の側に問いを向けます。視点を減らすことに力を注ぐのは、見当違いではないか。

根拠は地図です。地球の表面を、距離をゆがめずに平らな地図にすることはできません。同じように、本当に中立な可視化を作ることも一般にできない、と論文は書きます。地図の作り手は、歪みを無視できないことを昔から認めてきました。そこで論文は、**目の前の分析の作業にとってどの視点が正しいかを選ぶ**という態度を、より現実的なものとして示します。

もう一歩進んだ提案もあります。可視化は分析にも説得にも使える、と受け入れることです。論文は、説得が Edward Tufte（エドワード・タフティ）の批判した「売り込み文化」と結びつけられやすいことを認めます。それでも、人の考え方を変えたい正当な理由はよくある、と書きます。手がかりとして挙がるのは、説得のための技術を扱う captology と、古典的な修辞学・弁論術です。

論文は、問いの形で終わります。

> Should data visualization researchers investigate ways to support making a point, as well as disinterested analysis?

利害を離れた分析だけでなく、主張を伝えることを支える方法も、研究者は探るべきではないか、という問いです。

## 第三者はこの論文をどう見たか

後続の研究の引き方は分かれます。論点の違う三つを挙げます。

一つ目は、定義として引く研究です。Xingyu Lan（シンユー・ラン）らは2025年、データアート220作品を分析した論文の冒頭で、この論文の定義を引きました。

> In 2007, Viégas and Wattenberg [80] proposed artistic data visualization and defined it as "visualizations of data done by artists with the intent of making art", viewing it as an enchanting domain beyond visual analytics.

2007年に二人がこの分野を提案し、visual analytics の先にある魅力的な領域とみなした、という紹介です。同じ論文は、データアートは実際のデータにもとづく実践でなければならない、という合意の出典にもこの論文を挙げています。引かれているのは、定義の二つの条件の一つ目です。

二つ目は、装飾の議論の中で引く研究です。Tiffany Andry（ティファニー・アンドリ）らは2021年、グラフの装飾が理解にどう効くかを調べた論文で、こう書きました。

> Others argue that embellishment has added value, e.g., in memorization and recall [6, 14, 16, 49] and in engaging users to study and understand the infographic [24, 58, 102].

装飾には価値がある、という立場の文献として、この論文（[102]）が挙がっています。見る人を引き込む、という効果の根拠です。ここでは、視点や説得という論文の中心の論点は扱われていません。

三つ目は、「罪」をそのまま引き、さらに先へ進める文章です。Alexandra Georgescu Paquin（アレクサンドラ・ジョルジェスク・パカン）は2019年、公共空間のデータアートを論じた論文で、Kosara の言葉に続けてこう書きました。

> Accuracy is therefore not required; it raises questions rather than answering them [...] As a matter of fact, Viégas & Wattenberg (2007) consider that "they are committing various sins of visual analytics" (p. 190).

正確さは求められない、作品は答えるより問いを立てる、という読みです。ただ、Viégas と Wattenberg の論文は、正確さを手放してよいとは書いていません。歪みを強調のために引き受けていること、そして作り手がそれを分かっていることに価値を見ています。研究者への提案も、どの視点が分析の作業に合うかを選ぶことでした。この引用は、論文より一歩踏み込んでいると読めます。

三つを並べると、定義と「罪」は受け継がれ、最後の問いは引かれていないと読めます。確かめたのはこの三つだけです。

## 使い道

この論文から可視化の仕事に持ち帰れるのは、歪みを避けるべき誤差としてだけでなく、選ぶものとして扱う考え方です。以下は筆者の読みです。

1. 何を読ませ、何を捨てるかを先に決める。They Rule は、個々の取締役の名前を読ませることを捨て、結びつきの密度を読ませました。ネットワーク図が絡まったとき、それが失敗かどうかは、何を読ませたいかで決まります。

2. 投影を、作業に合わせて選ぶ。地図の例えのとおり、どの図法にも歪みがあります。棒グラフか、地図か、ネットワークかの選択も、どの比較を正しく見せ、どれを犠牲にするかの選択です。

3. 歪みを自覚し、必要なら明かす。Salavon の手作業の位置合わせは、作品なら表現の一部です。同じことを分析の図でやるなら、どこに手を入れたかを書き添える必要があります。

4. データの偏りを、意図と照らし合わせる。検索件数の偏りは、数の文化的な役割を問う作品なら価値を損ないません。同じデータで正確な使用頻度を主張すれば、話は変わります。

5. 説得するなら、説得していると分かる形にする。見る人が「これは主張だ」と分かれば、分析の図と取り違えられにくくなります。

限界もあります。取り上げた作品は4つで、論文自身も網羅的な調査ではないと書いています。作家への聞き取りもしていません。

## 参考・出典

**一次情報**

- Fernanda B. Viégas and Martin Wattenberg, "Artistic Data Visualization: Beyond Visual Analytics," in D. Schuler (Ed.), *Online Communities and Social Computing (OCSC 2007), HCII 2007*, LNCS 4564, Springer, 2007, pp. 182–191. [doi:10.1007/978-3-540-73257-0_21](https://doi.org/10.1007/978-3-540-73257-0_21)
- 著者による公開版：[PDF（hint.fm）](http://hint.fm/papers/artistic-infovis.pdf)
- Jason Salavon の作品：[salavon.com](https://salavon.com/work/)
- Golan Levin, Martin Wattenberg, Jonathan Feinberg, David Becker, David Elashoff, and Shelly Wynecoop, *The Secret Lives of Numbers*, 2002. [作者による解説（flong.com）](https://flong.com/archive/projects/slon/index.html)
- Jussi Ängeslevä and Ross Cooper, *Last Clock*, 2002. [作者による解説](https://angesleva.iki.fi/art/last-clock/)
- Josh On, *They Rule*, 2001. [theyrule.net](https://www.theyrule.net/)
- 論文が挙げる関連研究：Matthew Turk and Alex Pentland, "Face Recognition Using Eigenfaces," *CVPR 1991*, pp. 586–591. [doi:10.1109/CVPR.1991.139758](https://doi.org/10.1109/CVPR.1991.139758)
- 論文が挙げる関連研究：B. J. Fogg, *Persuasive Technology: Using Computers to Change What We Think and Do*, Morgan Kaufmann, 2002. [doi:10.1016/B978-1-55860-643-2.X5000-8](https://doi.org/10.1016/B978-1-55860-643-2.X5000-8)

**第三者評価**

- Xingyu Lan, Yifan Wang, Lingyu Peng, and Xiaofan Ma, "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization," *IEEE PacificVis 2025*, pp. 329–339. [doi:10.1109/PacificVis64226.2025.00039](https://doi.org/10.1109/PacificVis64226.2025.00039) / [arXiv:2502.04940](https://arxiv.org/abs/2502.04940)（この論文の解説：[「美しい」では足りない](/artistic-data-visualization-more-than-beautiful/)）
- Tiffany Andry, Christophe Hurter, François Lambotte, Pierre Fastrez, and Alexandru Telea, "Interpreting the Effect of Embellishment on Chart Visualizations," *CHI '21*, 2021. [doi:10.1145/3411764.3445739](https://doi.org/10.1145/3411764.3445739)
- Alexandra Georgescu Paquin, "Public data art's potential for digital placemaking," *Tourism and Heritage Journal*, 1, 2019, pp. 32–48. [doi:10.1344/THJ.2019.1.3](https://doi.org/10.1344/THJ.2019.1.3)
