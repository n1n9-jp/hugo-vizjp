+++
draft = false
author = "Yuichi Yazaki"
title = "Distortion Is Not an Error but a Point of View: Viégas and Wattenberg's \"Artistic Data Visualization\""
slug = "viegas-wattenberg-artistic-data-visualization"
date = "2026-12-14"
description = "The distortions in data art are not errors but choices that express a point of view. In 2007, Viégas and Wattenberg read this in four works and turned the question back on researchers pursuing neutral visualization."
categories = [
    "principle"
]
tags = [
    "data art",
    "Fernanda Viégas",
    "Martin Wattenberg",
    "paper"
]
image = "images/fig1-homes-for-sale.jpg"
+++

By the standards of analysis, artworks made from data commit "sins." Details become unreadable, images are aligned by hand, pictures are warped, biased data is used. In 2007, Fernanda Viégas and Martin Wattenberg read these not as mistakes but as choices made to express a point of view. They then turned a question back on researchers: perhaps a truly neutral visualization cannot be made at all, and perhaps persuasion is also part of visualization's job.

The source is "Artistic Data Visualization: Beyond Visual Analytics," a ten-page paper in the proceedings of Online Communities and Social Computing (LNCS 4564, pp. 182–191), a conference held as part of HCI International 2007. The two authors were then at the Visual Communication Lab of IBM Research. The definition "visualizations of data done by artists with the intent of making art" is quoted from this paper. What follows reads the paper in the order of its sections.

<!--more-->

## 2007: Visualization Was a Neutral Tool for Analysis

The paper begins with how visualization had been seen.

> Data visualization is usually viewed as a tool to support analytic reasoning.

That is, data visualization is ordinarily treated as a tool that supports analytic reasoning. The paper traces this to a scientific tradition that starts with Playfair's economic charts.

At the time, the center of research was visual analytics: using visualization and mathematical deduction to extract patterns from massive, constantly changing information. The paper writes that what was valued there was visualization as a tool for "dispassionate analysis." Bias in a visualization, it adds, might seem like a technical problem, much like chromatic aberration in a telescope.

Meanwhile, another stream had been growing: art based on data. The paper points to exhibitions at the Whitney Museum and at Ars Electronica, and observes that while the techniques would be familiar to researchers, the motivations and the works are new.

### Two Conditions in the Definition

The paper sidesteps the question "what is art?" and sets a working definition.

> artistic visualizations are visualizations of data done by artists with the intent of making art.

The definition may look like a tautology, the paper continues, but it picks out a coherent body of work. It contains two conditions.

| Condition | What it means | The paper's example |
|---|---|---|
| Based on actual data | Borrowing the look or metaphor of diagrams is not enough | Simon Patterson's work relabeling the London Underground map is excluded, since there is no mapping between data and image |
| Beauty is beside the point | A beautiful scientific image is not automatically art, and art need not be pretty | A microscope photograph taken in an experiment is excluded, however beautiful its colors, because it lacks artistic intent |

The paper gives two reasons such work emerged. Tools like Flash and Processing meant one no longer needed a supercomputer or fluency in C++. And data held by governments and corporations had come to shape citizens' lives and become part of cultural discourse. It is natural, the paper writes, that artists want to grapple with the controlling power of data.

## What Averaged Color Says: Jason Salavon

The first artist is Jason Salavon. The paper contrasts him with visualization: where visualization lets us see unexpected patterns, Salavon's works confront us with inescapable, pervasive patterns in everyday life.

![Jason Salavon's Homes for Sale. Six images, for Seattle, Chicago, New York, Los Angeles, Dallas, and Miami, each averaging a hundred-odd photos of homes for sale pixel by pixel. All outlines are blurred; only the colors of sky and ground differ from city to city](images/fig1-homes-for-sale.jpg)

Quoted from Fernanda B. Viégas and Martin Wattenberg, "Artistic Data Visualization: Beyond Visual Analytics" (2007), Fig. 1. The work is Jason Salavon's Homes for Sale

Homes for Sale collects realtor photos of single-family homes for each U.S. metro region. Only homes in the median price range for the area are chosen, and the photos are averaged pixel by pixel. The result is a ghostly house and the local weather. According to the paper, Miami has the bluest sky and Dallas the greenest grass. Seattle is awash in gloomy grays.

The same technique is applied to high school yearbooks and to adult-magazine centerfolds averaged by decade.

Averaging pixels is a technique image processing has used as input to face recognition. Salavon subverts that goal, the paper writes.

> The artist exposes the technique as the output of his piece

The technique itself is shown as the output of the work. The individual images dissolve into a field of color that carries meaning of its own.

## Numbers, Clocks, and a Web of Directors: Borrowing the Apparatus of Science

The second work is "The Secret Lives of Numbers" by Golan Levin and collaborators. It is an interactive piece that shows how "popular" each integer from 0 to 100,000 is. The data are counts gathered from a web search engine between 1997 and 2002.

The paper writes that the piece borrows heavily from the formal vocabulary of scientific visualization. Multiple coordinated panels form a dashboard-like display that can be queried. The middle panel is a histogram-like view; the right panel shows the same information as a matrix, where each pixel is an integer and lighter means more popular.

The band from 0 to 1,000 is bright, numbers with repeated digits like 1212 and 4545 form a diagonal line, and numbers that stand for years appear as a white band.

What the paper calls the "twist" is the choice of data. A seemingly meaningless collection of numbers is placed in a classic visualization interface with smooth transitions and brushing. The more that apparatus lends a feeling of neutrality and scientific purpose, the more it reveals how culturally meaningful even an arbitrary data set can be.

Note that in the paper's reference list, Wattenberg himself is among the work's creators. The body of the paper does not mention this.

The third work is "Last Clock" by Jussi Ängeslevä and Ross Cooper. Its second, minute, and hour hands are arranged in concentric circles, and each is made from a thin slice of live video. As the hands rotate, they leave a trace of what has happened in front of the camera.

After a few hours, the paper writes, the clock becomes a unique emblem of its surroundings.

> Not useful for either surveillance or video watching, the visualization succeeds in creating a powerful record of time and place.

It serves neither surveillance nor video watching, yet it becomes a strong record of time and place.

The fourth is Josh On's "They Rule" (2001), a website that draws the boards of directors of powerful U.S. companies as node-and-link graphs. Individuals who sit on several boards appear as a web of lines. Users can search, save the maps they make, and email them.

The paper names the painter Mark Lombardi, who drew the flow of money as hand-drawn network diagrams, as a predecessor, and places They Rule in that tradition with the addition of updatable data and interactivity.

## Four "Sins" and the Premise of Neutrality

In its concluding section, the paper narrows the four works down to one shared trait.

> Each embodies a forceful point of view.

Each embodies a strong point of view. And the works, it continues, derive their power from committing various sins of visual analytics. Here are the sins the paper names, work by work.

| Work | The "sin" from an analytic standpoint | The effect the paper reads |
|---|---|---|
| They Rule | Too many nodes and links make the diagram tangled | Details become illegible, but the density of interlinking between circles of power becomes readable |
| Salavon's works | Images are hand-aligned; no quantitative conclusion can be drawn | The lack of crispness becomes an archetypal image, and hand alignment lets him choose which features to emphasize |
| Last Clock | The polar projection distorts the video and would not suit surveillance | It works as an image of a clock |
| The Secret Lives of Numbers | Search result counts are inaccurate and biased | The real intent shows: to make viewers ponder the role of numbers in culture |

The paper also notes that using They Rule for executive recruiting would miss the point, since the work guides viewers toward a particular conclusion about capitalist power structure.

The paper's conclusion is gathered in this sentence.

> These distortions are not mistakes on the part of the artists.

The distortions are not the artists' errors. The value of the works lies in their creators recognizing visualization's power to express a point of view. Analytic tools, by contrast, have tried to minimize distortion so as not to interfere with dispassionate analysis.

### A Question for Researchers

From here the paper turns its question on research. Is the focus on minimizing point of view misguided?

The grounds are maps. One cannot make a flat map of the Earth's surface without distorting distances. In the same way, the paper writes, it is generally impossible to create a truly neutral visualization. Cartographers have long recognized that these distortions cannot be ignored. The paper therefore offers a more realistic attitude: **to choose which perspective is the right one for a given analytic task**.

It also makes a more radical proposal: to accept that visualization can be used to persuade as well as to analyze. The paper acknowledges that persuasion is easily associated with the sales-oriented "pitch culture" Edward Tufte decried. Even so, it writes, there are often valid reasons to want to change how people think. As context it points to captology, the study of technology in the service of persuasion, and to the classical study of rhetoric and oratory.

The paper ends with a question.

> Should data visualization researchers investigate ways to support making a point, as well as disinterested analysis?

Beyond disinterested analysis, should researchers also look for ways to support making a point?

## How Third Parties Saw the Paper

Later research cites the paper in different ways. Here are three with different points.

The first cites it as a definition. Xingyu Lan and colleagues, in a 2025 paper analyzing 220 works of data art, quoted the definition at the outset.

> In 2007, Viégas and Wattenberg [80] proposed artistic data visualization and defined it as "visualizations of data done by artists with the intent of making art", viewing it as an enchanting domain beyond visual analytics.

The same paper also cites it as the source of a consensus that data art must be practice grounded in real data. What is carried forward is the first of the definition's two conditions.

The second cites it in the debate over embellishment. Tiffany Andry and colleagues, in a 2021 paper on how chart embellishment affects understanding, wrote:

> Others argue that embellishment has added value, e.g., in memorization and recall [6, 14, 16, 49] and in engaging users to study and understand the infographic [24, 58, 102].

The paper ([102]) is listed among works arguing that embellishment has value, as evidence that it draws viewers in. The paper's central points, point of view and persuasion, are not taken up here.

The third quotes the "sins" directly and pushes further. Alexandra Georgescu Paquin, in a 2019 paper on data art in public space, wrote this after a line from Kosara:

> Accuracy is therefore not required; it raises questions rather than answering them [...] As a matter of fact, Viégas & Wattenberg (2007) consider that "they are committing various sins of visual analytics" (p. 190).

The reading is that accuracy is not required and that the works raise questions rather than answer them. But Viégas and Wattenberg do not say accuracy can be given up. They value distortion accepted in the service of emphasis, and the creators' awareness of it. Their proposal to researchers was also to choose which perspective fits an analytic task. This quotation can be read as going a step beyond the paper.

Taken together, the three suggest that the definition and the "sins" have been carried forward, while the final question has not been taken up. Only these three were checked.

## Putting It to Use

What you can take from this paper into visualization work is the habit of treating distortion not only as an error to avoid but as something you choose. The following is the author's reading.

1. Decide first what to make readable and what to give up. They Rule gave up the names of individual directors in favor of the density of connections. Whether a tangled network diagram is a failure depends on what you want it to show.

2. Choose the projection to fit the task. As with maps, every projection distorts. Choosing a bar chart, a map, or a network is also choosing which comparisons to show correctly and which to sacrifice.

3. Be aware of your distortions and disclose them when needed. Salavon's hand alignment is part of the expression in an artwork. Doing the same in an analytic chart calls for a note saying where you intervened.

4. Check data bias against intent. Bias in search counts does not hurt a work that asks about the cultural role of numbers. Using the same data to claim precise frequencies of use would be a different matter.

5. If you persuade, make it recognizable as persuasion. When viewers can tell "this is an argument," it is less likely to be mistaken for an analytic chart.

There are limits. The paper covers four works and says itself that it is not an exhaustive survey. Nor did it interview the artists.

## References

**Primary sources**

- Fernanda B. Viégas and Martin Wattenberg, "Artistic Data Visualization: Beyond Visual Analytics," in D. Schuler (Ed.), *Online Communities and Social Computing (OCSC 2007), HCII 2007*, LNCS 4564, Springer, 2007, pp. 182–191. [doi:10.1007/978-3-540-73257-0_21](https://doi.org/10.1007/978-3-540-73257-0_21)
- Authors' version: [PDF (hint.fm)](http://hint.fm/papers/artistic-infovis.pdf)
- Jason Salavon's works: [salavon.com](https://salavon.com/work/)
- Golan Levin, Martin Wattenberg, Jonathan Feinberg, David Becker, David Elashoff, and Shelly Wynecoop, *The Secret Lives of Numbers*, 2002. [Artist's description (flong.com)](https://flong.com/archive/projects/slon/index.html)
- Jussi Ängeslevä and Ross Cooper, *Last Clock*, 2002. [Artist's description](https://angesleva.iki.fi/art/last-clock/)
- Josh On, *They Rule*, 2001. [theyrule.net](https://www.theyrule.net/)
- Related work cited by the paper: Matthew Turk and Alex Pentland, "Face Recognition Using Eigenfaces," *CVPR 1991*, pp. 586–591. [doi:10.1109/CVPR.1991.139758](https://doi.org/10.1109/CVPR.1991.139758)
- Related work cited by the paper: B. J. Fogg, *Persuasive Technology: Using Computers to Change What We Think and Do*, Morgan Kaufmann, 2002. [doi:10.1016/B978-1-55860-643-2.X5000-8](https://doi.org/10.1016/B978-1-55860-643-2.X5000-8)

**Third-party assessments**

- Xingyu Lan, Yifan Wang, Lingyu Peng, and Xiaofan Ma, "More Than Beautiful: Exploring Design Features, Practical Perspectives, and Implications of Artistic Data Visualization," *IEEE PacificVis 2025*, pp. 329–339. [doi:10.1109/PacificVis64226.2025.00039](https://doi.org/10.1109/PacificVis64226.2025.00039) / [arXiv:2502.04940](https://arxiv.org/abs/2502.04940) (our article on this paper: ["More Than Beautiful"](/en/artistic-data-visualization-more-than-beautiful/))
- Tiffany Andry, Christophe Hurter, François Lambotte, Pierre Fastrez, and Alexandru Telea, "Interpreting the Effect of Embellishment on Chart Visualizations," *CHI '21*, 2021. [doi:10.1145/3411764.3445739](https://doi.org/10.1145/3411764.3445739)
- Alexandra Georgescu Paquin, "Public data art's potential for digital placemaking," *Tourism and Heritage Journal*, 1, 2019, pp. 32–48. [doi:10.1344/THJ.2019.1.3](https://doi.org/10.1344/THJ.2019.1.3)
