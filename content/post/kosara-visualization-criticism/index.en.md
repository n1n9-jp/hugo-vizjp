+++
author = "Yuichi Yazaki"
title = "Pragmatic and Artistic Visualization Sit at Opposite Ends of One Axis: Kosara's \"Visualization Criticism\""
slug = "kosara-visualization-criticism"
date = "2026-12-14"
description = "Pragmatic visualization and artistic visualization are not different species. In 2007, Kosara placed them at the two ends of a single axis, the sublime, and wrote that a work's position is set by whether it is readable and whether it is recognizable as a visualization."
categories = [
    "principle"
]
tags = [
    "Kosara",
    "criticism",
    "data art"
]
image = "images/figure1-gamut.png"
+++

Visualization for analysis and art made from data are not different kinds of things. They sit at the two ends of the same axis. In a 2007 paper, Robert Kosara called that axis "the sublime." A work's position on it is settled by two questions. Can you read the data from the picture? Do you recognize it as a visualization?

The source is "Visualization Criticism – The Missing Link Between Information Visualization and Art," a six-page paper in the proceedings of the international conference Information Visualisation (IV '07), held in Zurich on July 4-6, 2007. The title promises criticism, but nearly half the paper's space goes to classifying visualization. What follows reads the paper in the order of its sections.

<!--more-->

## 2007: Visualization Had Two Cultures

The paper opens with this sentence.

> Two cultures exist in visualization: very technical, analysis-oriented work on the one, and artistic pieces on the other hand.

In other words, visualization splits into a technical camp devoted to analysis and an artistic camp, and the paper starts from that divide.

Kosara taught computer science at the University of North Carolina at Charlotte from 2005 to 2012. He writes that the first camp is mostly made up of computer scientists with no background in art or design, and he quotes a student: "Computer graphics is mostly computers, but little graphics." Artists and designers, he continues, often build visualizations without much knowledge of what computer science has produced.

Most existing classifications were based on technical criteria and left artistic visualization out. Most of the prior work cited in Section 2 divides visualization by processing stages or by data types.

So Kosara proposes **classifying by aesthetic criteria rather than technical ones**. He names visualization for analysis pragmatic visualization. The artistic kind is artistic visualization. He lines the two up against the same criterion.

## Readable and Recognizable

Before applying that criterion, Kosara settles what counts as a visualization. Section 3 begins by listing things that are sometimes called visualization: architectural visualization, medical volume rendering, information dashboards, music visualization, traffic signs, sign language, icons, fractal rendering. Which of these are visualization, and which are not? To draw the line on principle rather than ad hoc, he gives three minimum conditions.

| Condition | The paper's explanation |
|---|---|
| Based on (non-visual) data | The data come from outside the program. The technique can be used with other datasets. Photography and image processing, which use images as images, are excluded |
| Produces an image | Vision is the main means of conveying the data. Other media may accompany it, but the image stands on its own |
| The result is readable and recognizable | Even if training is needed, the viewer can read the data. The image is recognizable as a visualization and does not look like something else |

Kosara treats the third as the weighty one. Lev Manovich, in a 2002 essay, defined visualization as "situations when quantified data which by itself is not visual [...] is transformed into a visual representation." Kosara writes that this is necessary but not sufficient, because turning data into a shape does not guarantee that it can be read.

His example of something unreadable is MilkDrop, the visual effect in music players. It makes pictures from sound data, but you cannot read the content of the sound from the pictures.

There are also things that are readable but not recognizable. One is the "informative art" that Skog, Ljungblad, and Holmquist published in 2003: a display that looks like a Mondrian painting and shows a bus timetable. According to Skog et al., it was placed near the exit of a university in Gothenburg, and each rectangle is a number 16 bus. A rectangle shrinks as departure approaches. Blue means there is time to spare, yellow means get ready and start walking, red means hurry. Someone who knows how to read it can read it; to someone who does not, it is just a picture.

One of the authors, Lars Erik Holmquist, later split the process by which people come to understand such displays into three stages. First, you notice *that* data is being visualized. Second, you learn *what* is being visualized. Third, you learn *how* to read it. Only when you reach the third stage can you use the display.

From this Kosara draws a view. The plain, utilitarian look of many visualizations has a role: it helps the viewer climb the first step.

## Lining Them Up on One Axis, the Sublime

The paper's Figure 1 lines up the three examples.

![Figure 1 from Kosara 2007. Parallel Sets on the left, a Mondrian-style informative art piece in the center, and a MilkDrop screen on the right. An arrow below arranges the three on one axis, with pragmatic at the left end and the sublime at the right end](images/figure1-gamut.png)

Quoted from Robert Kosara, "Visualization Criticism – The Missing Link Between Information Visualization and Art" (Figure 1). The center image is courtesy of Lars Erik Holmquist (per the paper's acknowledgments)

| Position | Example | Readable | Recognizable |
|---|---|---|---|
| Left end (pragmatic) | Parallel Sets: data on the passengers and crew of the Titanic | Yes | Yes |
| Middle | Informative art: a bus timetable | Yes | No |
| Right end (the sublime) | MilkDrop: music visualization | No | No |

The axis is named "the sublime." Kosara describes the sublime as that which inspires awe and a sense of grandeur and provokes a deep emotional and intellectual response. Works of art generally possess this quality, and they are enigmatic yet hold people's attention.

The opposite pole has a name too. Warren Sack equated the anti-sublime with being "user friendly." Kosara cites this and writes that visualization techniques published at the major conferences and journals are generally required to be evaluated in user studies. That is, they are designed to remove the sublime and be understood at once.

The two conditions, readable and recognizable, fold into this axis, because for a work to be sublime it cannot be easily readable. It needs enough of an enigma to keep an audience interested. A tool for analysis is asked for the opposite.

The differences between the two ends, from Sections 4.2 and 4.3 of the paper, can be tabulated.

| | Pragmatic visualization | Artistic visualization |
|---|---|---|
| Purpose | To explore, analyze, or present data so that it is thoroughly understood | To communicate a concern rather than to show data |
| Visual efficiency | A key criterion. Speed and accuracy are measured in user studies | Not at issue. If anything, it points the other way |
| Role of the data | The object of analysis | Raw material, and evidence that the concern is real |
| Relationship to data | The characteristics of a dataset motivate new methods. Techniques are general and can be used on other data | Collecting the data is often itself part of the work |

For the artistic side, Kosara cites Carnivore by the Radical Software Group. It won the Golden Nica in the Net Vision category at the 2002 Prix Ars Electronica. The name comes from the FBI's e-mail surveillance program. The work intercepts communication flowing through a network and hands it to visualization modules. What appears on screen is small fragments of traffic. Viewers recognize them as parts of web pages and e-mails, and learn how easily their own communication could be read.

What comes across here is not a number for traffic volume. I read the paper's "concern" as, in this work, a concern about surveillance. The Dumpster and We Feel Fine, which collect blog posts, are cited as examples on the same side. The overall screen does not yield much information, but clicking a circle that represents a post lets you read each one.

## Moving Between the Two Ends

The two kinds of visualization sit at opposite ends of the axis. Kosara admits that, in theory, they cannot be reconciled. He goes on to say that this is no reason to stop trying.

The clue is interaction: let the viewer choose which side to look at. We Feel Fine has a mode that rearranges the posts. You can then read, for example, the relative numbers of male and female authors. Another example is Artifacts of the Presence Era by Fernanda Viégas and colleagues. It layers images, taken as a memento of a museum's former building, the way sediment builds up. It looks sublime, but you can interact with it to look for patterns or particular images.

The other clue is the criticism of the title. Kosara writes that art theory is art criticism. To write about works, critics had to build a vocabulary and a theoretical framework. Visualization largely lacks both. His point is that papers describe how something looks but not what it means for the people who use it.

Kosara lists four rules for making criticism a research practice.

- Neutral voice: State the facts in the most balanced light possible. The subject of discussion is the work, not the researcher.
- Facts: Back every claim with facts that others can check.
- No self-promotion: Do not hold up the critic's own work as a model.
- Clear goal: Do not stop at pointing out flaws; offer an alternative that can serve as a foundation for the next piece of research.

The paper's introduction says that criticism can be applied to both artistic and pragmatic visualization. I read Kosara's "missing link" in this sense: work anywhere on the axis can be discussed in the same terms.

## How Third Parties Saw the Paper

Later research draws mainly on two points: that Kosara placed pragmatic and artistic visualization on one axis, and that he brought criticism into visualization research. For the second, the short article of the same name that Kosara wrote the following year, 2008, with Fritz Drury, Holmquist, and David Laidlaw is also often cited. Here are three citations with different points.

The first is a study that took the axis as it stands. In 2025, Xingyu Lan and colleagues, in a paper analyzing a body of artistic data visualization works, placed Kosara's axis in their prior work.

> Kosara drew a spectrum of visualization design, positioning artistic visualization and pragmatic visualization at opposite ends of this spectrum to demonstrate that the goals of these two types of design often diverge.

The summary is that Kosara put the two at opposite ends of a spectrum to show that their goals often diverge. The same paper notes that research on the artistic side is still scarce. There it quotes Kosara's sentence that classifications are often based on technical criteria and leave out artistic visualization. In another paper presented in 2023, Lan also cited this paper as one of the grounds for studying **visualization that appeals to emotion**, in the argument that data art values the sublime over the pragmatic.

The second is a study that widened who does criticism. In 2015, Jessica Hullman and colleagues analyzed reader comments on The Economist's Graphic Detail blog. The work in their reference list is the 2008 article.

> Commenters on the GD seem to naturally engage in what has been termed "visualization criticism": a practice in which the shortcomings of visualization designs are discussed with reference to aesthetic criteria. In this case, however, the most common criteria appeared to be an expected journalistic ethic.

The report is that readers naturally do what has been called visualization criticism, but the criteria they used most often were not aesthetic ones but the ethics expected of journalism. Kosara assumed the critics would be researchers, but criticism was also happening outside research.

The third points out what is missing. Jonathan Roberts and colleagues, in a paper proposing a method for inspecting visualization designs step by step, place Kosara this way.

> Kosara explains that critical inspection is a useful form of evaluating visualisations [...] but does not offer a formal structure.

The assessment is that he explained that critical inspection is useful as evaluation but offered no formal structure. The four rules are conventions for how to write criticism, not a procedure for what to look at in what order.

## Putting It to Use

What a visualization practitioner can take from this paper is a way to replace the either-or of "art or pragmatic" with a question of position.

Before you build, ask two questions. Can the viewer read the data from this figure? Will they notice that it is a figure of data? If you can answer yes to both, you are at the pragmatic end of the axis. If either is no, you have moved toward the sublime by that much.

Moving is not in itself a mistake. If what you want to convey is not numbers but a concern, a design that accepts being hard to read, like Carnivore, makes sense. What to check is whether you chose the position yourself. Have you drifted toward the sublime when you were asked for an analysis tool? Have you settled for a dashboard look when you were asked for an exhibit?

Once the position is set, so is the criterion for evaluation. At the pragmatic end, you can measure speed and accuracy. Measuring the same way at the sublime end will not capture what the work aims for.

The informative art example teaches one more thing. Plain axes and tick marks signal that this is a figure of data. When you polish the look and remove the ticks, you need to make up the first step, noticing that it is a visualization, by other means.

When you want both, you can hand the division to interaction. Let the first screen draw people in with its look, and let them switch to a readable display with operations such as sorting and filtering. That is the approach We Feel Fine took.

When you assess someone else's work, look first at position. Confirm where on the axis the figure was aiming, then state the facts and add an alternative. Kosara's four rules come in after that.

## References

**Primary sources**

- Robert Kosara, "Visualization Criticism – The Missing Link Between Information Visualization and Art," *Proceedings of the 11th International Conference Information Visualization (IV '07)*, IEEE, 2007, pp. 631–636. [doi:10.1109/IV.2007.130](https://doi.org/10.1109/IV.2007.130)
- Author's public version: [Paper page](https://eagereyes.org/publications/Kosara-IV-2007) / [PDF](https://media.eagereyes.org/papers/2007/Kosara-IV-2007.pdf)
- Robert Kosara's background: [eagereyes "About"](https://eagereyes.org/about)
- Robert Kosara, Fritz Drury, Lars Erik Holmquist, and David H. Laidlaw, "Visualization Criticism," *IEEE Computer Graphics and Applications*, 28(3), 2008, pp. 13–15. [doi:10.1109/MCG.2008.63](https://doi.org/10.1109/MCG.2008.63)
- Tobias Skog, Sara Ljungblad, and Lars Erik Holmquist, "Between Aesthetics and Utility: Designing Ambient Information Visualizations," *IEEE Symposium on Information Visualization 2003*, pp. 233–240. [doi:10.1109/INFVIS.2003.1249031](https://doi.org/10.1109/INFVIS.2003.1249031) (Informative art. Kosara's bibliography gives the pages as 30–37, but the Crossref record says 233–240.)
- Lars Erik Holmquist, "Evaluating the Comprehension of Ambient Displays," *CHI '04 Extended Abstracts*, 2004, p. 1545. [doi:10.1145/985921.986121](https://doi.org/10.1145/985921.986121)
- Lev Manovich, "Data Visualisation as New Abstraction and Anti-Sublime," 2002. [Author's site](http://manovich.net/index.php/projects/data-visualisation-as-new-abstraction-and-anti-sublime)
- Warren Sack, "Aesthetics of Information Visualization," in *Context Providers: Conditions of Meaning in Media Arts*, Intellect, 2011, pp. 123–150. [doi:10.2307/j.ctv36xvqqx.9](https://doi.org/10.2307/j.ctv36xvqqx.9) (Kosara's bibliography uses pre-publication information and gives University of Minnesota Press, 2007.)
- Radical Software Group, *Carnivore*. [Project page](http://r-s-g.org/carnivore/) / [Prix Ars Electronica 2002 announcement](https://webarchive.ars.electronica.art/festival2002/press/presseartikel_english.asp%3Fpresseid=4270.html)
- Golan Levin, Kamal Nigam, and Jonathan Feinberg, *The Dumpster*, 2006. [Work](https://artport.whitney.org/commissions/thedumpster/) / [Author's commentary](https://www.flong.com/archive/projects/dumpster/index.html)
- Jonathan Harris and Sep Kamvar, *We Feel Fine*, 2006. [wefeelfine.org](http://wefeelfine.org/) (hard to reach as of December 2026)
- Fernanda B. Viégas, Ethan Perry, Ethan Howe, and Judith Donath, "Artifacts of the Presence Era: Using Information Visualization to Create an Evocative Souvenir," *IEEE Symposium on Information Visualization 2004*, pp. 105–111. [doi:10.1109/INFVIS.2004.8](https://doi.org/10.1109/INFVIS.2004.8)
- Ryan Geiss, *MilkDrop*. [Author's description](https://geisswerks.com/about_milkdrop.html)

**Third-party assessments**

- Xingyu Lan, Yifan Wang, Lingyu Peng, and Xiaofan Ma, "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization," *IEEE PacificVis 2025*, pp. 329–339. [doi:10.1109/PacificVis64226.2025.00039](https://doi.org/10.1109/PacificVis64226.2025.00039) / [arXiv:2502.04940](https://arxiv.org/abs/2502.04940)
- Xingyu Lan, Yanqiu Wu, and Nan Cao, "Affective Visualization Design: Leveraging the Emotional Impact of Data," *IEEE Transactions on Visualization and Computer Graphics*, 30(1), 2024, pp. 1–11 (presented at IEEE VIS 2023). [doi:10.1109/TVCG.2023.3327385](https://doi.org/10.1109/TVCG.2023.3327385) / [arXiv:2308.02831](https://arxiv.org/abs/2308.02831)
- Jessica Hullman, Nicholas Diakopoulos, Elaheh Momeni, and Eytan Adar, "Content, Context, and Critique: Commenting on a Data Visualization Blog," *CSCW '15*, 2015, pp. 1170–1175. [doi:10.1145/2675133.2675207](https://doi.org/10.1145/2675133.2675207) (The work in its reference list is Kosara et al. 2008.)
- Jonathan C. Roberts, Hanan R. Alnjar, Aron E. Owen, and Panagiotis D. Ritsos, "Critical Design Strategy: A Method for Heuristically Evaluating Visualisation Designs," *IEEE Transactions on Visualization and Computer Graphics*, 32(1), 2026, pp. 1383–1393. [doi:10.1109/TVCG.2025.3634783](https://doi.org/10.1109/TVCG.2025.3634783) / [arXiv:2508.05325](https://arxiv.org/abs/2508.05325)
