## Introduction

The *RapidRicker* package currently includes Bayesian implementations for3 forms of the Ricker model:

* *Ricker* (Basic Ricker Model): Text
* *RickerAR1* (Ricker Model with Lag1 autoregression): Text
* *RickerKalman* (Ricker model with time-varying productivity): Text

## JAGS Code

### Basic Ricker 

```

CODE

```
## Ricker AR1

```

CODE

```

## Ricker Kalman

```

CODE

```

## Worked Examples




## Parameter Explanations


|Variable | Definition | Sample Value |
| -- | -- | -- |
| Stock	      |  stock or aggregate label |  Nass   |  
| ModelType  |  type of model being fitted |  RickerBasic |	
| n.chains	  | number of separate sequences of MCMC samples |  2  |
| n.burnin	  |  number of initial samples to discard | 20,000  |
| n.thin	  | number of subsamples |  60 |
| n.samples	  |  *TOTAL* number of samples per chain |  50,000  |
| p.alpha	  |  this is actually *log(alpha)* in JAGS implementation ```ln.alpha ~ dnorm(p.alpha,tau_alpha)``` , but keeping spec file consistent with other implementations. |  |
| tau_alpha	  |  |  |
| p.beta	  | this is actually the prior for capacity  *Smax*, where ```S.max ~ dlnorm(p.beta, tau_beta)```and ```beta <-1/S.max``` . The default is to put "CALC" into this field and then calculate in the prep step as ```log( Max (Spn/sr.scale))```  | Depends on input units! |
| tau_beta    |  |  |
|sr.scale    |  |  |	
| max.scalar    |  |  |

## Notes

### Sample Size Calculation

Using the sample settings listed above:

* For each chain: 
   * 50k total samples - 20k burnin = 30k used samples
   * 30k used samples / 60 thinning = 500 retained samples
* 500 samples / chain * 2 chains = 1,000 samples in the output

*Key Points*: 

* to increase the burn.in, you need to increase *BOTH* the burnin and the total sample size.  To increase the sample size,
 you only need to increase the total sample size.
* a larger value for p.beta corresponds to a larger capacity, which translates into a smaller *beta*, which in turn means less of above
densty-dependent "penalty" on productivity in the RIcker form:

```
logR[i] <- RS[i] +log(S[i]) # calc log(R) - fitted values
RS[i] <- ln.alpha - beta * S[i] # ricker model
```

