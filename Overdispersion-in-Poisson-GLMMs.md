n today's stats session we discussed how to measure and deal with overdispersion in GLMMs fitted with a Poisson distribution. I said I would send around a couple of links...

Firstly, go to http://glmm.wikidot.com/faq and find the section 'How do I deal with overdispersion in GLMMs?' There is code for a function that you can use to test whether your model is overdispersed.

The next section in the wiki gives details on how to fit a model that deals with overdispersion. In the past I've fitted an individual level random effect to overdispersed models. There is a recent paper that discusses this approach in PeerJ. At the moment I'm investigating fitting a negative binomial error distribution instead of a Poisson distribution when models are overdispersed.

Hope that helps,

Kath.