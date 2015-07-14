## R scripts
[Heath's code](https://github.com/MixedModels/LearningMLwinN/blob/master/Chapter6_hob.R) for this chapter

## Calculating Confidence Bands for relationship between Hi-Low Diff and standlrt

I've spent some time googling around to find a method to compute a confidence band from the standard errors of the estimates of slope and intercept, and according to [this](http://r.789695.n4.nabble.com/Plotting-confidence-bands-around-regression-line-td2319909.html):

>The answer is that you can't. You can't even do it with ordinary linear
regression without knowing the correlation between slope and intercept.