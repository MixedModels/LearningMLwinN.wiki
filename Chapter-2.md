### R scripts
[Heath's code](https://github.com/MixedModels/LearningMLwinN/blob/master/chapter2.R) for this chapter

[Time's code](https://github.com/MixedModels/LearningMLwinN/blob/master/chap2.R) for this chapter

## Locations of MLwiN parameters in R output
![](https://github.com/MixedModels/LearningMLwinN/blob/master/ScreenShots/chapter2.png)

## Email followup to the discussion:
In case you were not in the meeting today, please see a [link](http://www.bristol.ac.uk/cmm/learning/online-course/index.html) to LEMMA (online help with multilevel modelling course). Once you have filled out an on-line registration form, you will be able to access a number useful resources.  I found them really helpful when carrying out the exercises for Chapters 1-3. -Liz Rowse

[Here](https://stat.ethz.ch/pipermail/r-help/2006-July/109308.html) is a thread where they talk about extracting standard error from mixed models, if anyone can make sense of it -Josephine Walker

Great, thanks Josephine. This bit (written by Doug Bates, who created lme4) seems important:

> The lmer function and related software does not return standard errors of the estimates of variance components.  This is intentional.  Below I give my familiar rant on why I think returning such standard errors is a bad practice.  I encourage users of lmer who wish to determine the precision of the estimates of the variance components to create a Markov chain Monte Carlo sample of the parameters and evaluate the HPDintervals.

> <rant>
> Some software, notably SAS PROC MIXED, does produce standard errors for the estimates of variances and covariances of random effects.  In my opinion this is more harmful than helpful.  The only use I can imagine for such standard errors is to form confidence intervals or to evaluate a z-statistic or something like that to be used in a hypothesis test.  However, those uses require that the distribution of the parameter estimate be symmetric, or at least approximately symmetric, and we know that the distribution of the estimate of a variance component is more like a scaled chi-squared distribution which is anything but symmetric.  It is misleading to attempt to summarize our information about a variance component by giving only the estimate and a standard error of the estimate.
> </rant>

So according to this, the standard error that MLwiN chucks out alongside a variance estimate is unhelpful -- that's why lmer doesn't give it. -Tim Fawcett