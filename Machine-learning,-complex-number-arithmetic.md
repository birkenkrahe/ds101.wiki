The last session on "Arithmetic in R" contained some surprises
for me. Instead of sending you an email, I'll address these in
this Wiki post - those among you, who are interested enough, will
find it, I am sure!

**Machine Learning (ML)?** One question was about machine learning
and how to learn more about it. My short answer was: you need
more math, and it's definitely not for absolute beginners. In
fact, it's a timely question: one of my favorite authors, Norm
Matloff, is about to publish a book on ML and R (with No Starch
Press - [here is a draft](https://matloff.wordpress.com/2020/06/12/new-book-on-machine-learning/comment-page-1/)). In the meantime, if you'd like to know
more, the canonical starting point is Andrew NG's free ML course
at Stanford U., [offered on Coursera](https://www.coursera.org/learn/machine-learning). In the course, Ng uses [GNU
Octave](https://www.gnu.org/software/octave/index), which is very similar to Matlab (commercial), which is
quite similar to R (also free, also GNU-licensed). Just in case
you think that all of this is simpler in Python, [look again](https://medium.com/swlh/gradient-descent-normal-equation-and-the-math-story-3c136cbc941d). *Update (18 Nov 20):* the "end-to-end ML school" just produced a massive [list of ML resources](https://e2eml.school/machine_learning_resources.html).

**Complex numbers?** Lea S. solved my personal puzzle (thanks!),
 the "NaN" result, which is also "[The Math Problem That Broke the
 *Westworld* Simulation](https://www.menshealth.com/entertainment/a31782879/square-root-negative-one-westworld/)" (the 2019 AI TV mini-series). Basically,
 R will hand you a "Not A Number" whenever you try to, e.g. take
 the square root of a negative number (try `sqrt(-1)` or
 `(-1)^(1/2)`). We won't need complex numbers in this course, but
 (of course) there are functions to handle them ([see here](https://stat.ethz.ch/R-manual/R-devel/library/base/html/complex.html)).

Now, I'm off to enjoy a (rare) free Sunday. Next week I'll
produce a video on the "Arithmetics with R" session with the
examples from class and a few more for good measure, and then
we'll move on to conquering vectors!

