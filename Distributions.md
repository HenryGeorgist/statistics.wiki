There are many distributions in the statistics package.  Distributions are concrete implementations of the abstract ContinuousDistribution.  Each distribution will implement a function for the inverse CDF, the CDF, and the PDF of the distribution.  Distributions are sorted into LinearMoments or MethodOfMoments, this is based on how the parameters are fit to the distribution.  There are many final methods on the ContinuousDistribution to assist in serialization, goodness of fit tests, cloning, equality, and hashing.

## MethodOfMoments Distributions:
  * Beta
  * Exponential
  * Generalized Extreme Value
  * Gamma
  * Gumbel
  * LogNormal
  * LogPearson type III
  * Normal
  * Rayleigh
  * Triangular
  * Uniform

## LinearMoments Distributions
  * Exponential
  * Generalized Extreme Value
  * Gumbel
  * LogPearson type III
  * Logistic
  * Pareto