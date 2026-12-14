+++
draft = true
author = "Yuichi Yazaki"
title = "\"Beautiful\" Is Not Enough: Reading the Design of Data Art from 220 Works and 12 Makers"
slug = "artistic-data-visualization-more-than-beautiful"
date = "2026-12-14"
description = "The most common design intent in data art is \"experiment.\" A paper that studied 220 works and 12 makers locates the difference from practical visualization not in beauty but in how the work communicates."
categories = [
    "principle"
]
tags = [
    "data art",
    "Xingyu Lan",
    "IEEE VISAP",
    "research paper"
]
+++

What separates data art from practical visualization is not visual beauty. When Xingyu Lan and colleagues examined 220 works, the most common design intent was "experiment" (49), ahead of "inform" (39). Of the 12 makers they interviewed, five say they communicate through a mechanism other than letting viewers read values precisely. The difference lies in how the work communicates.

The source is the paper "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization" by four authors led by Lan of Fudan University. It was posted to arXiv in February 2025 and included in the proceedings of the IEEE PacificVis 2025 conference that April. It has two parts: an analysis of a corpus of works and interviews with makers. Below, I read the paper in the order of its sections.

<!--more-->

## Named in 2007, and Still Divided on Evaluation

The paper deals with artistic data visualization, also called data art or information art. In this article I write "data art."

The name dates from 2007. Fernanda Viégas and Martin Wattenberg defined it as follows.

> visualizations of data done by artists with the intent of making art

In short, it is data visualization done by artists with the intent of making art.

The paper lays out the events before and after as follows.

| Year | Event |
|---|---|
| 1970 | "Information," an exhibition curated by Kynaston McShine at the Museum of Modern Art (MoMA) in New York |
| 2007 | Viégas and Wattenberg define artistic data visualization |
| 2008 | Google launches its Data Arts Team |
| 2012 | Viégas and Wattenberg release "Wind Map," which becomes the first web-based artwork in MoMA's collection |
| 2013 | The Arts Program (IEEE VISAP) begins at the IEEE VIS conference |

Practice has grown, but research has stayed thin. Existing studies center on specific applications such as energy use and environmental pollution. Studies of beauty have also been narrowed to scales of pleasure, such as "pretty" and "likable."

Evaluation is divided as well. The paper cites Stephen Few's criticism: when data art "masquerades" as data visualization, hard-to-read figures spread. Ben Willers wrote that **artistic methods are unlikely to be valued when the goal is quick decision-making**.

## Collecting 220 Works and Counting Techniques

The works were first collected from the official IEEE VISAP site. After removing duplicates there were 231 accepted works. Excluding 36 that are no longer accessible on the web left 195 works from 2013 to 2023. Adding 25 works found by following the literature gives a total of 220. The oldest work dates from 1996.

The works involve 516 distinct authors from 188 institutions. Of the 135 collaborative works, 87 (64.44%) came from teams that cross disciplines.

The analysis was open coding. Two authors coded independently while reading each creator's own description. After four rounds of discussion, the classification settled into three dimensions: design paradigm, design intent, and design technique.

They found 32 techniques, grouped into four categories.

| Category | What it covers | Most frequent techniques |
|---|---|---|
| Sensation | Appeals to sight, hearing, smell, and so on | color 76, image 58, shape/pattern 58, sound/music 54, animation 53 |
| Interaction | Brings in the viewer's actions or body | GUI 44, body 12, AR/VR/MR 11, facial expression 9 |
| Narrative | Ways of telling | metaphor/analogy 51, plot 20, collage 15, change of viewpoint 14 |
| Physicality | Adds physical experience | physical material 39, large immersive screen 16, situated environment 8, non-human agent 8 |

![Figure 4 of the paper. The 32 design techniques and their counts on the left, 15 example works on the right](images/design-techniques.jpg)

Quoted from Lan et al., "More Than Beautiful" (2025), Figure 4

Even the rows with small counts hold striking cases: smell 2, temperature 2, taste 1. "Bitter Data," marked D in the figure, turns 100,000 social-media posts about people's troubles into the bitterness and color of tea.

The authors write that the field closest in technique is affective visualization design. Compared with it, two differences stand out. One is the large share of interaction using body, facial expression, and gesture. The other is **the range of materials**: metal, fur, food, and even microorganisms were used to encode data.

## The Most Common Intent Was "Experiment"

A design paradigm is the underlying way of thinking that a creator places at the root of making. There were 37 explicit mentions. The most frequent was generative art, with 12: the idea of letting algorithms or autonomous systems generate the work.

Design intents were coded on the basis of the authors' earlier work on affective visualization design. The corpus yielded 5 new types, marked * in the table below.

| Design intent | Count |
|---|---|
| experiment (try something out) | 49 |
| inform (convey information) | 39 |
| engage (draw people in) | 36 |
| re-present * (recapture and show) | 36 |
| provoke (prompt thought) | 30 |
| criticize * (offer critique) | 19 |
| equip * (give people tools) | 13 |
| analyze * (support analysis) | 12 |
| advocate (argue a position) | 10 |
| socialize (create interaction among people) | 7 |
| witness * (let people be present) | 6 |
| archive (record) | 5 |
| commemorate (remember and mourn) | 3 |
| empower (give people strength) | 3 |

experiment comes first. According to the paper, its core is to challenge conventional ideas of visualization and explore unconventional forms of expression.

re-present is used in distinction from represent. It is the intent to capture and show something invisible while weaving in the maker's own interpretation.

An example of witness is the work marked N in the figure. To show the number of civilians killed by US military drone strikes, the artist carried out a performance in the desert from dawn to dusk. Each person was commemorated with a mound of earth, a white cloth, a stone, and a prayer. Viewers witnessed the ceremony through live streams.

The authors also note that advocate, which conveys a strong opinion, stays at 10. The leading intents are more implicit and prompt thought. The paper's view is that this fits contemporary art, which **leaves interpretation to the viewer**.

## How Did the 12 Makers Answer the Criticism?

The interviewees numbered 12: five women and seven men, in their twenties to forties. The interviews were semi-structured and lasted about an hour each.

Their motivations for making fell into four types: values (value-driven), personal interest (interest-driven), real-world problems (reality-driven), and commissions (client-driven).

Their processes fell into two types. input-driven means getting data, analyzing it, and giving it form, which is the standard flow in information visualization. output-driven is the reverse: the maker decides the finished image first and uses data as a medium to realize it. Among the 12, the latter was described more often.

How do they understand data art? Counting frequent words in their remarks gives the following.

| Word group | Count |
|---|---|
| express / convey / communicate | 24 |
| emotion / feeling / subjectivity | 24 |
| story / narrative | 11 |
| reflection / critical thinking | 10 |

How did they answer the criticism that the work is hard to read and inefficient? Five said that **the mechanism of communication is simply different**. Here is P4, who leads an art studio.

> If our goal is to see precisely what a data point's value is, artistic data visualization is indeed inefficient...but in reality, the audience is probably not professional data analysts and they don't care about data precision. Instead, they care about what the data conveys and expresses.

Put simply, it is inefficient if the goal is to read values exactly, but most viewers are not analysts, and what they care about is what the data says and expresses.

Another participant, P5, called statistical graphics "bottom-up" and data art "top-down." The former reads the data and arrives at insight. The latter hands over the message first, and people who are drawn in then explore the data.

Seven said they have not given up clarity or efficiency. P5 says scraping and preprocessing take the same effort as in data science. P3's team runs user interviews and A/B tests before a museum exhibition. P4 also drew a line.

> If a work is completely unreadable, it might indicate poor design.

A work that cannot be read at all may be badly designed. P4 went on to say that adding legends and reading guidance, while keeping aesthetics and novelty, makes data art readable too.

Difficulties came up as well. Seven said they get stuck on handling large data, building a narrative, and coming up with novel ideas. Six cited a lack of cross-disciplinary collaboration, and six a gap between practice and research. Among the latter, some said they do not know how to turn a work into a paper.

## How Have Third Parties Seen This Issue?

I could not find any third-party writing that comments on this paper itself in a search as of December 2026. So I read two earlier arguments that the paper cites, in the original, and set them beside the interview results.

The first is a blog post Few wrote in May 2012. Few does not reject data art. He writes that both have value when done well and fitted to the task. What he objects to is the confusion between them.

> How in particular is data art—visualizations that strive to entertain or to create aesthetic experiences with little concern for informing—harmful when it masquerades as data visualization?

The question is what harm comes when data art masquerades as data visualization. Few gives four answers. It suggests that data cannot be visualized without training in the graphic arts. Ineffective practices become exemplars. Hard-to-read presentations spread simply because they are prettier. And visualization practice becomes unable to move on from past failures.

The "different mechanism of communication" that five interviewees described can be read as compatible with Few's distinction, on this point: **if the purposes differ, present them as different things**. P4, however, also says that data art is efficient in the sense that it can immerse viewers in a context and convey a message. That claim goes a step beyond Few.

The second is Robert Kosara's 2007 paper. Kosara called visualization for analysis pragmatic visualization and the art side artistic visualization, and placed them at the two ends. The dividing criterion is the sublime.

> for a work of art to be sublime, it cannot be easily readable (or user friendly).

His claim is that for a work to be sublime it must not be easy to read.

Here the interview results differ. P4 saw a completely unreadable work as a design failure. Some participants run user tests before an exhibition. I read the makers of 2025 as standing closer to the practical side than the end Kosara described. Kosara himself, though, also writes that even if the data is not readable, the concern of the work must still be readily understood, and he gives examples of works that explore the space between the two ends.

In the same paper, Kosara proposed visualization criticism as a means of connecting the two sides, to turn attention from implementation details to the meaning of visualization. Lan et al. ground their call to rethink aesthetics in Richard Shusterman's pragmatist aesthetics. The route differs, but I read the destination as close to Kosara's proposal.

## Putting It to Use

At the end, the paper lists seven implications for visualization research (L1 to L7). Mixing in my own reading, I group four that are easy to carry into practice.

1. Put the design intent into words by choosing from the 14 terms. At the start of a project, you can choose the purpose from the 14 terms in the table. Is it inform, provoke, or witness? Different intents may also change whether reading speed is the right measure, as I read it.

2. Keep a process that starts from the finished image as an option. output-driven was the majority among the makers. For exhibition work, where the experience is decided first, it may be the natural choice. Even then, P4's line remains: the data has backing, and there is guidance on how to read it.

3. Consider channels other than vision. In L5 the paper cites encoding through sound, touch, smell, and taste as precedents that also bear on accessibility research. Sound/music was counted 54 times and physical material 39 times.

4. Test borrowed expression before using it. L4 introduces attempts to carry an art style or color scheme into visualization. A weather forecast and a bus departure board that borrowed Mondrian's abstract paintings needed many rounds of iteration to stay readable. The paper recommends rigorous testing and evaluation when transferring.

There are implications for the yardstick of evaluation too. L1 and L2 call for rethinking aesthetics beyond "beauty" and "pleasure," to include criticality and even defiance. The methods named are interviews, user diaries, and long-term studies.

The paper itself states its limits. The corpus centers on works around IEEE VISAP, with few non-Western and early works. The interviews cover 12 people. The safe reading is that the numbers show trends in these 220 works, not proportions in data art as a whole.

## References

**Primary sources**

- Xingyu Lan, Yifan Wang, Lingyu Peng, Xiaofan Ma, "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization," *2025 IEEE 18th Pacific Visualization Conference (PacificVis)*, 2025, pp. 329–339. [doi:10.1109/PacificVis64226.2025.00039](https://doi.org/10.1109/PacificVis64226.2025.00039) / [arXiv:2502.04940](https://arxiv.org/abs/2502.04940)
- Site for browsing the corpus of works released with the paper: [artisticvis.github.io](https://artisticvis.github.io/)
- IEEE VIS Arts Program (VISAP): [visap.net](https://visap.net/)
- Fernanda B. Viégas and Martin Wattenberg, "Artistic Data Visualization: Beyond Visual Analytics," *Online Communities and Social Computing (OCSC 2007)*, LNCS 4564, Springer, 2007, pp. 182–191. [doi:10.1007/978-3-540-73257-0_21](https://doi.org/10.1007/978-3-540-73257-0_21) (The definition is quoted via Lan et al.)
- Ben Willers, "Show, Don't Tell," in *New Challenges for Data Design*, Springer, 2014, pp. 3–22. [doi:10.1007/978-1-4471-6596-5_1](https://doi.org/10.1007/978-1-4471-6596-5_1) (Cited via Lan et al.)

**Secondary sources**

- Stephen Few, "Data Art vs. Data Visualization: Why Does a Distinction Matter?," *Visual Business Intelligence*, 2012-05-18. [perceptualedge.com](https://perceptualedge.com/blog/?p=1245)
- Robert Kosara, "Visualization Criticism – The Missing Link Between Information Visualization and Art," *11th International Conference on Information Visualisation (IV 2007)*, 2007, pp. 631–636. [doi:10.1109/IV.2007.130](https://doi.org/10.1109/IV.2007.130) / [author's PDF](https://kosara.net/papers/2007/Kosara-IV-2007.pdf)
