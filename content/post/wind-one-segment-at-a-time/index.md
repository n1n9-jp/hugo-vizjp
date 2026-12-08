+++
author = "矢崎裕一"
title = "風の粒子は、止まったデータの上を1区間ずつ進む"
description = "風の矢印を固定したまま粒子を1個から4,760個に増やし、短い線が渦を描く過程をたどります。"
slug = "wind-one-segment-at-a-time"
date = "2026-12-08"
categories = ["principle"]
tags = ["インタラクティブ"]
series = ["interactive-explainers"]
series_weight = 60
work_id = "wind-one-segment-at-a-time"
image = "images/wind.jpg"
+++

時計は12:00のままなのに、風は渦を巻いて見えます。灰色の矢印は、ある一時点の風向きと強さを表しています。その上で粒子を一つ動かすと、風の地図に見える曲線がどう描かれるかを追えます。

**[風の粒子は、止まったデータの上を1区間ずつ進む](https://wind-one-segment-at-a-time.visualizing.jp/)**

<!--more-->

「1フレーム進める」を押すと、粒子が足元の矢印に沿って短い線を引きます。もう一度押すと、移動先の風向きに沿って次の線を引きます。スライダーを戻したり進めたりして、短い線がどこで曲がり始めるか見てみてください。

「4,760個」を選ぶと、画面のあちこちで同じ動きが始まります。新しい線が加わるたびに古い線が薄れ、渦の形が浮かびます。「止める」を押すと、曲線と、その下で最初から同じ向きを指していた矢印を見比べられます。

![4,760個の粒子が通った跡が、灰色の矢印に沿って渦を描いている](images/wind.jpg)

この作品は、Cameron Beccarioの風の地図 *earth* で使われた粒子の描画方法を、模擬的な風の場で試せるようにしたものです。[earth.js の元の実装](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js)
