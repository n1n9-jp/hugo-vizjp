+++
draft = false
author = "矢崎裕一"
title = "「美しい」では足りない──220作品と作り手12人から読むデータアートの設計"
slug = "artistic-data-visualization-more-than-beautiful"
date = "2026-12-14"
description = "データアートで最も多い設計意図は「実験」でした。220作品と作り手12人を調べた論文は、実務の可視化との違いを、美しさではなく伝え方に見ます。"
categories = [
    "principle"
]
tags = [
    "データアート",
    "Xingyu Lan",
    "IEEE VISAP",
    "論文"
]
+++

データアートと実務の可視化を分けるのは、見た目の美しさではありません。Xingyu Lan（シンユー・ラン）らが220作品を調べると、最も多い設計意図は「実験」（49件）で、「情報を伝える」（39件）を上回りました。聞き取りに応じた作り手12人のうち5人は、値を正確に読ませるのとは別の仕組みで伝えるのだと語ります。違いは、伝え方の仕組みにあります。

出典は、復旦大学の Lan ら4人による論文 "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization" です。2025年2月に arXiv で公開され、同年4月の国際会議 IEEE PacificVis 2025 の論文集に収録されました。作品コーパスの分析と、作り手への聞き取りの二本立てで書かれています。以下は、この論文の節の順に沿って読みます。

<!--more-->

## 2007年に名前が付き、評価は割れたままだった

論文が扱うのは artistic data visualization です。data art、information art とも呼ばれます。この記事では「データアート」と書きます。

名前が付いたのは2007年です。Fernanda Viégas（フェルナンダ・ヴィエガス）と Martin Wattenberg（マーティン・ワッテンバーグ）が、次のように定義しました。

> visualizations of data done by artists with the intent of making art

アーティストが、アートを作る意図で行うデータの可視化、という定義です。

論文は、その前後の出来事を次のように並べています。

| 年 | 出来事 |
|---|---|
| 1970 | ニューヨーク近代美術館（MoMA）で Kynaston McShine（キナストン・マクシャイン）の企画展「Information」 |
| 2007 | Viégas と Wattenberg が artistic data visualization を定義 |
| 2008 | Google に Data Arts Team が発足 |
| 2012 | Viégas と Wattenberg の「Wind Map」（ウィンド・マップ）公開。ウェブ作品として初めて MoMA の収蔵品になる |
| 2013 | 国際会議 IEEE VIS で Arts Program（IEEE VISAP）が始まる |

実践は広がりましたが、研究は少ないままでした。既存の研究はエネルギー消費や環境汚染など個別の応用が中心です。美しさを扱う研究も、「きれい」「好ましい」といった快の尺度に絞られてきました。

評価も割れています。論文は Stephen Few（スティーブン・フュー）の批判を引きます。データアートがデータビジュアライゼーションに「なりすます」と、読み取りにくい図が広がる、という趣旨です。Ben Willers（ベン・ウィラーズ）は、**素早い意思決定が目的なら、アートの手法は評価されにくい**と書きました。

## 220作品を集め、技法を数える

作品は、まず IEEE VISAP の公式サイトから集められました。採択作品は重複を除いて231件。現在ウェブで見られない36件を除き、2013〜2023年の195件が残ります。ここに、文献をたどって見つけた25件を足して、合計220件です。最も古い作品は1996年のものです。

作者は重複を除いて516人、所属は188機関にわたります。共同制作の135作品のうち、87作品（64.44%）は分野をまたぐチームでした。

分析はオープンコーディングです。著者2人が、作者自身の解説を読みながら、独立にコードを付けました。4回の協議を経て、分類は三つの次元にまとまります。設計パラダイム、設計意図、設計技法です。

技法は32種類が見つかり、四つのカテゴリーに分けられました。

| カテゴリー | 内容 | 件数の多い技法 |
|---|---|---|
| Sensation（感覚） | 視覚・聴覚・嗅覚などに訴える | 色 76、画像 58、形・パターン 58、音・音楽 54、アニメーション 53 |
| Interaction（インタラクション） | 鑑賞者の操作や身体を取り込む | GUI 44、身体 12、AR/VR/MR 11、表情 9 |
| Narrative（ナラティブ） | 語りの方法 | メタファー・アナロジー 51、筋書き 20、コラージュ 15、視点の転換 14 |
| Physicality（物理性） | 物理的な体験を足す | 物理素材 39、大型没入スクリーン 16、設置場所の環境 8、人間以外のエージェント 8 |

![論文の図4。左に32の設計技法と件数、右に作品例15点が並ぶ](images/design-techniques.jpg)

Lan ほか "More Than Beautiful"（2025）Figure 4 より引用

件数の少ない行にも、目を引くものがあります。匂い2件、温度2件、味1件です。図の D にあたる「Bitter Data」（ビター・データ）は、SNS の悩みの投稿10万件を、お茶の苦さと色に置き換えました。

技術の面で最も近いのは、感情を扱う可視化（affective visualization design）だと著者たちは書きます。それと比べた違いは二つです。一つは、身体・表情・ジェスチャーを使うインタラクションの多さです。もう一つは**素材の幅**で、金属、毛皮、食べ物、微生物までがデータの符号化に使われていました。

## 最も多い意図は「実験」だった

設計パラダイムは、作者が制作の根本に置く考え方です。明示的な言及は37件ありました。最多は generative art（ジェネラティブ・アート）の12件です。アルゴリズムや自律的なシステムに作品を生成させる考え方です。

設計意図は、感情を扱う可視化についての著者たちの先行研究を土台にコードが付けられました。コーパスからは、新しい意図が5種類見つかります。下の表で * を付けたものです。

| 設計意図 | 件数 |
|---|---|
| experiment（実験する） | 49 |
| inform（情報を伝える） | 39 |
| engage（引き込む） | 36 |
| re-present *（捉え直して示す） | 36 |
| provoke（考えさせる） | 30 |
| criticize *（批評する） | 19 |
| equip *（道具を与える） | 13 |
| analyze *（分析する） | 12 |
| advocate（主張する） | 10 |
| socialize（交流を生む） | 7 |
| witness *（立ち会わせる） | 6 |
| archive（記録する） | 5 |
| commemorate（記念・追悼する） | 3 |
| empower（力づける） | 3 |

首位は experiment です。論文によれば、その核は従来の可視化の考え方に挑み、型にはまらない表現を探ることです。

re-present は、represent とは区別して使われています。見えないものを捉えて示しつつ、作り手自身の解釈を織り込む、という意図です。

witness の例は、図の N の作品です。米軍のドローン攻撃で亡くなった民間人の数を示すため、作者は砂漠で夜明けから日暮れまでパフォーマンスを続けました。一人ひとりを、土の山、白い布、石、祈りで弔いました。鑑賞者は、中継でその儀式に立ち会います。

著者たちは、強い意見を伝える advocate が10件にとどまる点にも注目します。上位の意図は、より暗黙的で、考えを促すものです。**解釈を鑑賞者に委ねる**現代アートの性格と合う、というのが論文の見立てです。

## 作り手12人は、批判にどう答えたか

聞き取りの相手は12人です。女性5人、男性7人で、20代から40代です。半構造化インタビューで、1人あたり約1時間でした。

制作の動機は四つに分かれました。価値観（value-driven）、個人の関心（interest-driven）、現実の課題（reality-driven）、依頼（client-driven）です。

工程は二つに分かれます。input-driven は、データを得て、分析し、形にします。情報可視化の標準的な流れです。output-driven は逆で、仕上がりの像を先に決め、データをその実現の媒体として使います。12人の間では、後者のほうが多く語られました。

データアートをどう理解しているか。発言から頻出語を数えた結果は、次のとおりです。

| 語のまとまり | 回数 |
|---|---|
| express / convey / communicate（表現する・伝える） | 24 |
| emotion / feeling / subjectivity（感情・主観） | 24 |
| story / narrative（物語） | 11 |
| reflection / critical thinking（省察・批判的思考） | 10 |

読みにくい、効率が悪い、という批判にはどう答えたのでしょう。5人は、**伝達の仕組みが別なのだ**と答えました。アートスタジオを率いる参加者 P4 の言葉です。

> If our goal is to see precisely what a data point's value is, artistic data visualization is indeed inefficient...but in reality, the audience is probably not professional data analysts and they don't care about data precision. Instead, they care about what the data conveys and expresses.

値を正確に読むのが目的なら、たしかに非効率だ。ただ、鑑賞者の多くは分析の専門家ではない。気にしているのは、データが何を伝え、何を表すかだ、という答えです。

別の参加者 P5 は、統計グラフを「ボトムアップ」、データアートを「トップダウン」と呼び分けました。前者はデータを読み解いて洞察に至ります。後者は先にメッセージを渡し、惹かれた人がデータを探ります。

7人は、明快さや効率を捨てているわけではない、と述べました。P5 は、スクレイピングと前処理にデータサイエンスと同じ手間をかけると言います。P3 のチームは、美術館の展示の前にユーザーインタビューや A/B テストをします。P4 は線引きも示しています。

> If a work is completely unreadable, it might indicate poor design.

まったく読めない作品は、設計がまずいのかもしれない、という言葉です。美しさと新しさを保ちながら凡例や読み方の案内を付ければ、データアートも読めるものになる、と続きます。

課題も語られました。7人は、大規模データの扱い、物語の組み立て、新しい着想で行き詰まると言います。6人は分野をまたぐ協働の不足を、6人は実践と研究の溝を挙げました。後者からは、作品を論文の形にする方法がわからない、という声が出ました。

## 第三者はこの論点をどう見てきたか

この論文そのものを論評した第三者の文章は、2026年12月時点の検索では見つかりませんでした。そこで、論文が引く二つの先行する議論を原文で読み、聞き取りの結果と並べます。

一つ目は、Few が2012年5月に書いたブログ記事です。Few はデータアートを否定していません。うまく作られ、目的に合っていれば、どちらにも価値があると書きます。問題にするのは混同です。

> How in particular is data art—visualizations that strive to entertain or to create aesthetic experiences with little concern for informing—harmful when it masquerades as data visualization?

データアートがデータビジュアライゼーションになりすますと、何が害になるのか、という問いです。Few の答えは四つあります。グラフィックの訓練がなければデータは可視化できない、という誤解を生む。効果の薄いやり方が手本になる。きれいだからという理由で、読み取りにくい見せ方が広まる。可視化の実践が過去の失敗から進めなくなる。

聞き取りの5人が語った「別の伝達の仕組み」は、Few の区別と両立すると読めます。**目的が違うなら、違うものとして示す**という点です。ただし P4 は、文脈に没入させて伝えられるという意味でデータアートは効率的だ、とも述べています。ここは Few より踏み込んだ主張です。

二つ目は、Robert Kosara（ロバート・コサラ）の2007年の論文です。Kosara は、分析のための可視化を pragmatic visualization、アートの側を artistic visualization と呼び、両端に置きました。分ける基準は the sublime（崇高）です。

> for a work of art to be sublime, it cannot be easily readable (or user friendly).

作品が崇高であるためには、簡単に読めてはならない、という主張です。

ここは、聞き取りの結果と食い違います。P4 は、まったく読めない作品を設計の失敗と見ました。展示の前にユーザーテストをする参加者もいます。2025年の作り手は、Kosara が描いた端よりも、実務の側に寄った位置にいると読めます。もっとも Kosara 自身も、データは読めなくても作品の関心事はすぐ理解できなければならないと書き、両端の間を探る作品を挙げています。

Kosara は同じ論文で、両者をつなぐ手段として visualization criticism（可視化の批評）を提案しました。実装の細部から、可視化の意味へ目を向けさせるためです。Lan らの論文は、美学の捉え直しの根拠に Richard Shusterman（リチャード・シュスターマン）のプラグマティズム美学を引きます。経路は違いますが、向かう先は Kosara の提案と近いと読めます。

## 使い道

論文は最後に、可視化の研究への示唆を七つ（L1〜L7）挙げます。実務に持ち帰りやすいものを、筆者の読みを交えて四つにまとめます。

1. 設計意図を、14語の中から選んで言葉にする。企画の最初に、表の14語から目的を選べます。inform なのか、provoke なのか、witness なのか。意図が違えば、読み取りの速さで測るべきかどうかも変わる、と読めます。

2. 出来上がりの像から始める工程を、選択肢に入れる。output-driven は、作り手の間では多数派でした。体験が先に決まる展示の仕事では、こちらが自然な場合もありそうです。その場合も、P4 の線引きは残ります。データに裏付けがあり、読み方の案内があることです。

3. 視覚以外のチャネルを検討する。論文は L5 で、音、触覚、匂い、味による符号化を、アクセシビリティ研究にも関わる先行例として挙げます。音・音楽は54件、物理素材は39件ありました。

4. 借りた表現は、検証してから使う。L4 は、アートの配色や様式を可視化に移す試みを紹介します。Mondrian（モンドリアン）の抽象画を借りた天気予報やバスの発車案内では、読みやすさを保つための反復が何度も必要でした。論文は、移すときには厳密なテストと評価を勧めています。

評価の物差しにも示唆があります。L1 と L2 は、美学を「美しさ」と「快」に絞らず、批評性や反抗まで含めて捉え直すことを求めます。方法には、インタビュー、ユーザー日記、長期の調査が挙がっています。

限界も、論文自身が書いています。コーパスは IEEE VISAP 周辺の作品が中心で、非西洋圏の作品と初期の作品は少数です。聞き取りは12人です。数字は、データアート全体の比率ではなく、この220作品の傾向として読むのが安全です。

## 参考・出典

**一次情報**

- Xingyu Lan, Yifan Wang, Lingyu Peng, Xiaofan Ma, "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization," *2025 IEEE 18th Pacific Visualization Conference (PacificVis)*, 2025, pp. 329–339. [doi:10.1109/PacificVis64226.2025.00039](https://doi.org/10.1109/PacificVis64226.2025.00039) / [arXiv:2502.04940](https://arxiv.org/abs/2502.04940)
- 論文が公開している作品コーパスの閲覧サイト：[artisticvis.github.io](https://artisticvis.github.io/)
- IEEE VIS Arts Program（VISAP）：[visap.net](https://visap.net/)
- Fernanda B. Viégas and Martin Wattenberg, "Artistic Data Visualization: Beyond Visual Analytics," *Online Communities and Social Computing (OCSC 2007)*, LNCS 4564, Springer, 2007, pp. 182–191. [doi:10.1007/978-3-540-73257-0_21](https://doi.org/10.1007/978-3-540-73257-0_21)（定義の引用は Lan ほかの論文による）
- Ben Willers, "Show, Don't Tell," in *New Challenges for Data Design*, Springer, 2014, pp. 3–22. [doi:10.1007/978-1-4471-6596-5_1](https://doi.org/10.1007/978-1-4471-6596-5_1)（Lan ほかの論文での引用による）

**第三者評価**

- Stephen Few, "Data Art vs. Data Visualization: Why Does a Distinction Matter?," *Visual Business Intelligence*, 2012-05-18. [perceptualedge.com](https://perceptualedge.com/blog/?p=1245)
- Robert Kosara, "Visualization Criticism – The Missing Link Between Information Visualization and Art," *11th International Conference on Information Visualisation (IV 2007)*, 2007, pp. 631–636. [doi:10.1109/IV.2007.130](https://doi.org/10.1109/IV.2007.130) / [著者公開 PDF](https://kosara.net/papers/2007/Kosara-IV-2007.pdf)
