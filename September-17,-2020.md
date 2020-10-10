
## It could work faster&#x2026;(except I couldn't)

**It could work faster&#x2026;(except I couldn't)**

I'm in the middle of writing the 3rd lecture on numerical
computations in R - 20 lectures for [16 sessions](https://github.com/birkenkrahe/ds101/blob/master/description.pdf) are planned. Very
basic still, but writing it all down still takes a lot of time:
currently clocking at 1d 9hrs 14 minutes. One reason is that I am
creating an editor [**Org-mode**](https://orgmode.org/) document, which contains code
chunks, references, slide material, images etc. The Org-mode
source file unpacks into HTML and PDF and presentation slides.
The text for this wiki was also written in Org-mode and then
exported as markdown. In this way, I keep everything in one place
and can use Emacs Org-mode task and time management tools at the
same time.

Since I frequently change the source files, I created a couple of
[`bash`](https://www.gnu.org/software/bash/) scripts to ease my workflow. Since I haven't used bash in
a while, this took me half a day. Just for fun, I am going to add
the final script [`zipchk.sh`](https://github.com/birkenkrahe/ds101/blob/master/zipchk.sh) and [`zipnow.sh`](https://github.com/birkenkrahe/ds101/blob/master/zipnow.sh) to the repo<sup><a id="fnr.1" class="footref" href="#fn.1">1</a></sup>. Linux
[`make`](https://www.gnu.org/software/make/) would be another (probably better, because of dependency
management) way of automating my administrative tasks, or perhaps
[Python](https://automatetheboringstuff.com/) (?).  I need to figure out how to push my local to this
remote repository (working with GitHub is also new to me!).

In addition, I plan to record video lectures. I could do this as
screencasts, but I've kind of fallen in love with [**Prezi** videos,](https://prezi.com/video/) and
I think I will record the lectures that way, because the presentation
is rather compelling, I think. For shell and ****R**** demos, I will still
have to create screencasts, for which I normally use [**Screencastify**](https://www.screencastify.com/)
(for Google ****Chrome****) or [**Simple Screen Recorder**](https://www.maartenbaert.be/simplescreenrecorder/) (for Linux).

Besides my usual perfectionism, I'm also still learning new stuff -
I'm about to complete the 2nd part of the HarvardX professional data
science certificate ("Visualization"). The content of that MOOC
(taught by Prof Irizarry) will also feature in this course. However,
since starting my own data science journey, my views towards the
popular "tidyverse" package have changed, and it may be that I will
cut the presentation of this very function-heavy package from my
introductory course. If I do, I would follow Matloff's advice,
eloquently stated in his 2019 essay [**TidyverseSkeptic**](https://github.com/matloff/TidyverseSkeptic).


# Footnotes

<sup><a id="fn.1" href="#fnr.1">1</a></sup> Update: the uploaded scripts are not current, I have since
improved them but I leave the original versions here for illustration
only.
