+++
author = "矢崎裕一"
title = "実用と芸術は、一本の軸の両端にある──Kosara「Visualization Criticism」"
slug = "kosara-visualization-criticism"
date = "2026-12-14"
description = "実用の可視化と芸術の可視化は別物ではありません。Kosara は2007年、両者を「崇高さ」という一本の軸の両端に置き、読めるか、可視化だと分かるかで位置が決まると書きました。"
categories = [
    "principle"
]
tags = [
    "Kosara",
    "批評",
    "データアート"
]
image = "images/figure1-gamut.png"
+++

分析のための可視化と、データを素材にしたアートは、別の種類のものではありません。同じ一本の軸の両端にあります。Robert Kosara（ロバート・コサラ）は2007年の論文で、その軸を「崇高さ（the sublime）」と呼びました。軸の上の位置は、二つの問いで決まります。図からデータを読めるか。それが可視化だと分かるか。

出典は "Visualization Criticism – The Missing Link Between Information Visualization and Art" です。2007年7月4〜6日にチューリッヒで開かれた国際会議 Information Visualisation（IV '07）の論文集に載った、6ページの論文です。題は批評を掲げていますが、紙幅の半分近くは可視化の分類に使われています。以下は、論文の節の順に沿って読みます。

<!--more-->

## 2007年、可視化には二つの文化があった

論文は、次の一文で始まります。

> Two cultures exist in visualization: very technical, analysis-oriented work on the one, and artistic pieces on the other hand.

可視化には二つの文化がある。一方は技術的で分析志向の仕事、もう一方は芸術的な作品だ、という書き出しです。

コサラは2005年から2012年まで、ノースカロライナ大学シャーロット校で計算機科学を教えていました。前者を担うのは主に、アートやデザインの素養を持たない計算機科学の人たちだと書いています。ある学生の言葉も引いています。「コンピュータ・グラフィックスは、ほとんどコンピュータで、グラフィックスは少ししかない」。アーティストやデザイナーの側も、計算機科学の成果をよく知らないまま可視化を作っている、と続けます。

従来の分類の多くは技術の基準によるもので、芸術的な可視化を取りこぼしていました。論文の第2節が挙げる先行研究の大半は、処理の工程やデータの型で可視化を分けています。

そこでコサラは、**技術ではなく美学の基準で分類する**ことを提案します。分析のための可視化を pragmatic visualization（実用の可視化）と名づけます。芸術的なものは artistic visualization（芸術の可視化）です。二つを、同じ基準の上に並べます。この記事では、以下「実用の可視化」「芸術の可視化」と書きます。

## 読めること、それと分かること

基準を当てる前に、コサラは何を可視化と呼ぶのかを決めます。第3節は、可視化と呼ばれることのあるものを並べるところから始まります。建築の可視化、医用ボリュームの可視化、情報ダッシュボード、音楽の可視化、交通標識、手話、アイコン、フラクタルの描画。このうち何が可視化で、何がそうでないのか。場当たりでない線引きとして、最低限の条件を三つ挙げます。

| 条件 | 論文の説明 |
|---|---|
| （視覚的でない）データに基づく | データはプログラムの外から来る。別のデータセットにも使える。画像を画像のまま使う写真や画像処理は含めない |
| 画像を作る | 視覚がデータを伝える主な手段である。ほかのメディアを伴ってもよいが、画像だけで成り立つ |
| 結果が読めて、それと分かる | 訓練が要るとしても、見る人がデータを読める。可視化の画像だと分かり、別のものに見えない |

コサラが重いと見るのは三つ目です。Lev Manovich（レフ・マノヴィッチ）は2002年の文章で、可視化を「それ自体は視覚的でない定量データを、視覚表現に変換すること」と定義しました。コサラは、これは必要条件だが十分条件ではない、と書きます。データを形に変えただけでは、読めるとは限らないからです。

読めない例として挙がるのが、音楽プレーヤーの視覚エフェクト MilkDrop です。音というデータから絵を作りますが、絵から音の中身は読み取れません。

読めるのに、それと分からない例もあります。Skog、Ljungblad、Holmquist が2003年に発表した「informative art」です。モンドリアンの絵画のように見えるディスプレイが、バスの時刻表を示します。Skog らの論文によれば、置かれたのはヨーテボリの大学の出口近くで、四角の一つひとつが16番線のバスです。四角は発車が近づくほど小さくなります。青は余裕がある、黄は支度をして歩き出す、赤は急ぐ、という意味です。読み方を知る人には読めますが、知らない人には絵にしか見えません。

著者の一人 Lars Erik Holmquist（ラーシュ・エリク・ホルムクヴィスト）は、その後、こうした表示が理解されるまでを三段階に分けました。データが可視化されている「こと」に気づく。「何が」可視化されているかを知る。「どう」読むかを知る。三段階目に届いて、はじめて表示を使えます。

ここからコサラは、一つの見方を引き出します。多くの可視化が実用一点張りの見た目をしていることには、役割がある。その見た目が、最初の一段を上がる助けになっている、というものです。

## 崇高という一本の軸に並べる

三つの例を並べたのが、論文の Figure 1 です。

![Kosara 2007 の Figure 1。左に Parallel Sets、中央にモンドリアン風の informative art、右に MilkDrop の画面があり、下の矢印が左端を実用、右端を崇高として三つを一本の軸に並べている](images/figure1-gamut.png)

Robert Kosara／"Visualization Criticism – The Missing Link Between Information Visualization and Art" より引用（Figure 1）。中央の画像は Lars Erik Holmquist の提供（論文の謝辞による）

| 位置 | 例 | 読める | それと分かる |
|---|---|---|---|
| 左端（実用） | Parallel Sets：タイタニック号の乗員乗客のデータ | ○ | ○ |
| 中間 | informative art：バスの時刻表 | ○ | × |
| 右端（崇高） | MilkDrop：音楽の可視化 | × | × |

軸の名前は「崇高（the sublime）」です。コサラは崇高を、畏怖や壮大さを感じさせ、深い感情的・知的な反応を呼び起こすもの、と説明します。芸術作品はふつうこの性質を持ち、謎めいていながら人を引きつけます。

反対の極には名前があります。Warren Sack（ウォーレン・サック）は、反・崇高（anti-sublime）を「ユーザーフレンドリーであること」と同じものと見ました。コサラはこれを引いて、こう書きます。主要な学会や論文誌に載る可視化の技法は、ふつうユーザー実験での評価を求められる。つまり、崇高さを取り除き、すぐ分かるように設計されている。

「読める」「それと分かる」の二つの条件は、この軸にまとめられます。作品が崇高であるためには、簡単に読めてはいけないからです。観客の関心をつなぐだけの謎が要ります。分析の道具には、その逆が求められます。

両端の違いを、論文の 4.2節と 4.3節から表にします。

| | 実用の可視化 | 芸術の可視化 |
|---|---|---|
| 目的 | データを探索・分析・提示し、徹底的に理解させる | データを見せるより、ある懸念（concern）を伝える |
| 視覚的な効率 | 鍵となる基準。速さと正確さをユーザー実験で測る | 問われない。むしろ逆を向く |
| データの役割 | 分析の対象 | 素材であり、懸念が現実だという証拠 |
| データとの関わり | データセットの性質が、新しい手法を作る動機になる。技法は汎用で、別のデータにも使える | データ収集そのものが作品の一部になることが多い |

芸術の側の例として、コサラは Radical Software Group の Carnivore を挙げます。2002年の Prix Ars Electronica で、Net Vision 部門のゴールデン・ニカを受けた作品です。名前は、FBI の電子メール監視プログラムから取られました。作品は、ネットワークを流れる通信を傍受し、可視化のモジュールに渡します。画面に出るのは、通信の小さな断片です。見る人はそれが Web ページやメールの一部だと気づき、自分の通信がどれほど簡単に読まれうるかを知ります。

ここで伝わるのは、通信量の数字ではありません。論文の言う「懸念」は、この作品では監視への懸念だと読めます。ブログの投稿を集めた The Dumpster と We Feel Fine も、同じ側の例として挙がります。全体の画面から得られる情報は多くありませんが、投稿を表す円をクリックすれば、一つひとつを読めます。

## 両端のあいだを行き来する

二つの可視化は、軸の反対の端にあります。コサラは、理屈の上では両立しない、と認めます。それでも試みをやめる理由にはならない、と続けます。

手がかりは、インタラクションです。見る人が、どちらの側を見るかを選べるようにする。We Feel Fine には、投稿を並べ替えるモードがあります。たとえば、男女の書き手の相対的な多さを読み取れます。もう一つの例は、Fernanda Viégas（フェルナンダ・ヴィエガス）らの Artifacts of the Presence Era です。あるミュージアムが以前使っていた建物の記念に撮られた画像を、地層が積もるように重ねます。見た目は崇高ですが、操作すればパターンや特定の画像を探せます。

もう一つの手がかりが、題にある批評（criticism）です。コサラは、美術の理論とは美術批評のことだ、と書きます。批評家は作品について書くために、語彙と理論の枠組みを作らなければなりませんでした。可視化にはその両方がほとんど欠けている。論文は見た目を記述するが、それが使う人にとって何を意味するかを書かない、という指摘です。

コサラは、批評を研究の営みにするためのルールを四つ挙げます。

- 中立な語り口：事実を、できるだけ公平に述べる。論じる対象は仕事であり、研究者ではない。
- 事実：どの主張も、他人が確かめられる事実で裏づける。
- 自己宣伝をしない：批評者自身の仕事を、模範として持ち出さない。
- 明確な目的：欠点の指摘で終えず、次の研究の土台になる代替案を示す。

論文の序論は、批評は実用の可視化にも芸術の可視化にも適用できる、と書いています。コサラが批評を「欠けた環（missing link）」と呼ぶのは、軸のどこにある仕事も同じ言葉で論じられるからだ、と読めます。

## 第三者はこの論文をどう見たか

後続の研究が引くのは、主に二つの点です。実用と芸術を一本の軸に並べたことと、批評を可視化の研究に持ち込んだことです。後者では、コサラが翌2008年に Fritz Drury、Holmquist、David Laidlaw と書いた同名の小論もよく引かれます。論点の違う三つを挙げます。

一つ目は、軸をそのまま受け取った研究です。Xingyu Lan（シンユー・ラン）らは2025年、芸術的なデータ可視化の作品群を分析した論文で、コサラの軸を先行研究に置きました。

> Kosara drew a spectrum of visualization design, positioning artistic visualization and pragmatic visualization at opposite ends of this spectrum to demonstrate that the goals of these two types of design often diverge.

コサラは二つを軸の両端に置き、両者の目的がしばしば食い違うことを示した、という紹介です。同じ論文は、芸術の側を扱う研究がいまも少ない、と書いています。そこで引かれるのが、コサラの「分類は技術的な基準に偏りがちで、芸術的な可視化を取りこぼしている」という一文です。Lan は2023年に発表した別の論文でも、**感情に訴える可視化**を研究する根拠の一つとして、この論文を挙げました。データアートでは実用より崇高さが重んじられる、という議論としてです。

二つ目は、批評の担い手を広げた研究です。Jessica Hullman（ジェシカ・ハルマン）らは2015年、The Economist のグラフィック・ブログに付いた読者コメントを分析しました。文献表に挙がるのは、2008年の小論のほうです。

> Commenters on the GD seem to naturally engage in what has been termed "visualization criticism": a practice in which the shortcomings of visualization designs are discussed with reference to aesthetic criteria. In this case, however, the most common criteria appeared to be an expected journalistic ethic.

読者は、可視化批評と呼ばれてきたものを自然に行っている。ただし、そこで最もよく使われた基準は美学ではなく、報道に期待される倫理だった、という報告です。コサラは批評者を研究者と想定しましたが、批評は研究の外でも起きていました。

三つ目は、足りないところの指摘です。Jonathan Roberts（ジョナサン・ロバーツ）らは、可視化のデザインを段階を踏んで点検する手法を提案した論文で、コサラをこう位置づけます。

> Kosara explains that critical inspection is a useful form of evaluating visualisations [...] but does not offer a formal structure.

批判的な点検が評価として役に立つことは説明したが、形式的な構造は示していない、という評です。四つのルールは批評の書き方の約束であり、何をどの順に見るかの手順ではありません。

## 使い道

この論文から可視化の仕事に持ち帰れるのは、「アートか、実用か」という二択を、位置の問いに置き換えることです。

作る前に、二つを問います。見る人は、この図からデータを読めるか。これがデータの図だと気づくか。両方に「はい」と答えられるなら、軸の実用の端にいます。どちらかが「いいえ」なら、その分だけ崇高の側へ動いています。

動くこと自体は、誤りではありません。伝えたいのが数値ではなく懸念なら、Carnivore のように、読みにくさを引き受ける設計に筋が通ります。確かめたいのは、位置を自分で選んだかどうかです。分析の道具を頼まれて崇高の側へ寄っていないか。展示を頼まれて、ダッシュボードの見た目で済ませていないか。

位置が決まれば、評価の基準も決まります。実用の端なら、速さと正確さを測れます。崇高の端で同じ測り方をしても、作品のねらいは測れません。

informative art の例は、もう一つのことを教えます。飾り気のない軸や目盛りには、「これはデータの図だ」と知らせる働きがあります。見た目を整えて目盛りを外すときは、最初の一段、つまり可視化だと気づく段を、別の手段で補う必要があります。

両方がほしいときは、インタラクションに分担させられます。最初の画面は見た目で引きつけ、並べ替えや絞り込みの操作で、読める表示に切り替えられるようにする。We Feel Fine がとった方法です。

他人の仕事を評するときも、まず位置を見ます。その図が軸のどこをねらったのかを確かめてから、事実を挙げ、代替案を添える。コサラの四つのルールは、その先で使えます。

## 参考・出典

**一次情報**

- Robert Kosara, "Visualization Criticism – The Missing Link Between Information Visualization and Art," *Proceedings of the 11th International Conference Information Visualization (IV '07)*, IEEE, 2007, pp. 631–636. [doi:10.1109/IV.2007.130](https://doi.org/10.1109/IV.2007.130)
- 著者による公開版：[論文ページ](https://eagereyes.org/publications/Kosara-IV-2007) / [PDF](https://media.eagereyes.org/papers/2007/Kosara-IV-2007.pdf)
- Robert Kosara の経歴：[eagereyes "About"](https://eagereyes.org/about)
- Robert Kosara, Fritz Drury, Lars Erik Holmquist, and David H. Laidlaw, "Visualization Criticism," *IEEE Computer Graphics and Applications*, 28(3), 2008, pp. 13–15. [doi:10.1109/MCG.2008.63](https://doi.org/10.1109/MCG.2008.63)
- Tobias Skog, Sara Ljungblad, and Lars Erik Holmquist, "Between Aesthetics and Utility: Designing Ambient Information Visualizations," *IEEE Symposium on Information Visualization 2003*, pp. 233–240. [doi:10.1109/INFVIS.2003.1249031](https://doi.org/10.1109/INFVIS.2003.1249031)（informative art。Kosara の文献表はページを 30–37 としていますが、Crossref の登録は 233–240 です）
- Lars Erik Holmquist, "Evaluating the Comprehension of Ambient Displays," *CHI '04 Extended Abstracts*, 2004, p. 1545. [doi:10.1145/985921.986121](https://doi.org/10.1145/985921.986121)
- Lev Manovich, "Data Visualisation as New Abstraction and Anti-Sublime," 2002. [著者サイト](http://manovich.net/index.php/projects/data-visualisation-as-new-abstraction-and-anti-sublime)
- Warren Sack, "Aesthetics of Information Visualization," in *Context Providers: Conditions of Meaning in Media Arts*, Intellect, 2011, pp. 123–150. [doi:10.2307/j.ctv36xvqqx.9](https://doi.org/10.2307/j.ctv36xvqqx.9)（Kosara の文献表は刊行前の情報で、University of Minnesota Press, 2007 としています）
- Radical Software Group, *Carnivore*. [作品ページ](http://r-s-g.org/carnivore/) / [Prix Ars Electronica 2002 の発表](https://webarchive.ars.electronica.art/festival2002/press/presseartikel_english.asp%3Fpresseid=4270.html)
- Golan Levin, Kamal Nigam, and Jonathan Feinberg, *The Dumpster*, 2006. [作品](https://artport.whitney.org/commissions/thedumpster/) / [作者による解説](https://www.flong.com/archive/projects/dumpster/index.html)
- Jonathan Harris and Sep Kamvar, *We Feel Fine*, 2006. [wefeelfine.org](http://wefeelfine.org/)（2026年12月時点でつながりにくくなっています）
- Fernanda B. Viégas, Ethan Perry, Ethan Howe, and Judith Donath, "Artifacts of the Presence Era: Using Information Visualization to Create an Evocative Souvenir," *IEEE Symposium on Information Visualization 2004*, pp. 105–111. [doi:10.1109/INFVIS.2004.8](https://doi.org/10.1109/INFVIS.2004.8)
- Ryan Geiss, *MilkDrop*. [作者による解説](https://geisswerks.com/about_milkdrop.html)

**第三者評価**

- Xingyu Lan, Yifan Wang, Lingyu Peng, and Xiaofan Ma, "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization," *IEEE PacificVis 2025*, pp. 329–339. [doi:10.1109/PacificVis64226.2025.00039](https://doi.org/10.1109/PacificVis64226.2025.00039) / [arXiv:2502.04940](https://arxiv.org/abs/2502.04940)
- Xingyu Lan, Yanqiu Wu, and Nan Cao, "Affective Visualization Design: Leveraging the Emotional Impact of Data," *IEEE Transactions on Visualization and Computer Graphics*, 30(1), 2024, pp. 1–11（IEEE VIS 2023 で発表）. [doi:10.1109/TVCG.2023.3327385](https://doi.org/10.1109/TVCG.2023.3327385) / [arXiv:2308.02831](https://arxiv.org/abs/2308.02831)
- Jessica Hullman, Nicholas Diakopoulos, Elaheh Momeni, and Eytan Adar, "Content, Context, and Critique: Commenting on a Data Visualization Blog," *CSCW '15*, 2015, pp. 1170–1175. [doi:10.1145/2675133.2675207](https://doi.org/10.1145/2675133.2675207)（文献表に挙がるのは Kosara ほか 2008 です）
- Jonathan C. Roberts, Hanan R. Alnjar, Aron E. Owen, and Panagiotis D. Ritsos, "Critical Design Strategy: A Method for Heuristically Evaluating Visualisation Designs," *IEEE Transactions on Visualization and Computer Graphics*, 32(1), 2026, pp. 1383–1393. [doi:10.1109/TVCG.2025.3634783](https://doi.org/10.1109/TVCG.2025.3634783) / [arXiv:2508.05325](https://arxiv.org/abs/2508.05325)
