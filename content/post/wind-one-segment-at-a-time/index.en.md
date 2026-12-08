+++
author = "Yuichi Yazaki"
title = "Wind, One Segment at a Time"
description = "Follow one particle through a fixed wind field, then watch 4,760 particle trails reveal the swirl."
slug = "wind-one-segment-at-a-time"
date = "2026-12-08"
categories = ["principle"]
tags = ["interactive"]
series = ["interactive-explainers"]
series_weight = 60
work_id = "wind-one-segment-at-a-time"
image = "images/wind.jpg"
+++

The clock stays at noon while the wind appears to swirl. The gray arrows show wind direction and strength at a single instant. Follow one particle across those arrows to see how a wind map gets its curved lines.

**[Open Wind, One Segment at a Time](https://wind-one-segment-at-a-time.visualizing.jp/)** (Japanese interface).

<!--more-->

Press **1フレーム進める** (advance one frame). The particle draws a short line in the direction of the wind at its starting point. Press again and it follows the wind at its new position. Move the slider back and forth to find where the trail starts to bend.

Choose **4,760個** (4,760 particles) to run the same experiment across the whole field. Older segments fade as fresh ones appear, tracing out the swirl. Press **止める** (stop) and compare a curved trail with the fixed arrows underneath it.

![Trails from 4,760 particles curve around the vortex, following the gray wind arrows.](images/wind.jpg)

The interactive uses a simulated wind field to demonstrate the particle animation in Cameron Beccario’s wind map *earth*. [Original earth.js implementation](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js)
