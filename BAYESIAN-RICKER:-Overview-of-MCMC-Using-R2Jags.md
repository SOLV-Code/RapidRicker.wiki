*Just a place to park some initial notes for now*
**NEED TO UPDATE**


## Model Forms

### Standard Ricker

```

ricker.BUGS <- function(){
# adapted from code originally developed by Catherine Michielsens, Sue Grant, and Bronwyn MacDonald.
    for (i in 1:N) {                       #loop over N sample points
      R_Obs[i] ~ dlnorm(logR[i],tau_R)          #likelihood -> predicted value for NA in data set
      logR[i] <- RS[i] +log(S[i])               # calc log(R) - fitted values
      RS[i] <- ln.alpha - beta * S[i]           # ricker model 
   }

    
    ln.alpha ~ dnorm(p.alpha,tau_alpha)        #prior for alpha (actually ln.alpha!) -> fix? 
    beta <-1/C					   # prior for beta
    C~ dlnorm(p.beta, tau_beta)       			   # prior for beta 
    tau_R ~ dgamma(0.001,0.001)                    #prior for precision parameter
    sigma <- 1/sqrt(tau_R) 			# changed based on Fleishman and Evenson     	
	
	ln.alpha.c <- ln.alpha + (sigma * sigma / 2) # bias correction for lognormal skewness
    
 #BIOLOGICAL BENCHMARKS
 # adapted from code in Miller & Pestal 2020 Taku Sockeye Res Doc
    S.max <- 1 / beta 
    alpha.c <- min(exp(ln.alpha.c),1.0E4)
    S.eq.c <- ln.alpha.c * S.max 
	
# Hilborn Proxy ("_h" in the output from calcDetRickerBM)
    U.msy.c <- ln.alpha.c * (0.5-0.07*ln.alpha.c)
    S.msy.c <- S.eq.c *(0.5-0.07*ln.alpha.c)  
    
# Peterman Approximation ("_p" in the output from calcDetRickerBM)
    positive.lna.c <- step(ln.alpha.c)
    ln.alpha.c.nonneg <- ln.alpha.c * positive.lna.c
    S.eq.c2 <- ln.alpha.c.nonneg * S.max 
    peterman.approx.c <- (0.5 - 0.65*pow(ln.alpha.c.nonneg,1.27) / (8.7 +pow(ln.alpha.c.nonneg,1.27)))
    U.msy.c2 <- ln.alpha.c.nonneg * peterman.approx.c 
    S.msy.c2 <- U.msy.c2 / beta  
    U.max.c2 <- 1 - 1 / exp(ln.alpha.c.nonneg) 
    S.msy.c.80 <- S.msy.c *0.80
    S.msy.c2.80 <- S.msy.c2 *0.80    

}
```

## Differences between MCMC packages

R2WinBUGS and R2JAGS handle thinning the same way, but R2OpenBUGS does the opposite!
R2WINBUGS & R2JAGS:  do n.burnin and n.samples, then thins based on n.thin, so that   n.sample/n.thin mcmc samples are stored
R2 OpenBUGS: does n.burnin*n.thin and n.samples*n.thin, then stores n.samples mcmc samples

Even if you adjust settings accordingly, there are still small differences:
- R2WinBUGS rounds up when calculating n.iter/n.thin, then drops some of the final samples for some unknown reason
- R2OpenBUGS rounds up when calculating n.iter/n.thin
- R2JAGS behaves exactly like R2OpenBUGS *after* the above correction

So, for  settings.in = list(n.chains=2, n.burnin=20000, n.thin=60,n.samples=50000)
- R2OpenBUGS and R2JAGS each do 333 burnin (after thinning) plus 500 samples (after burnin), and spits out 1000 MCMC samples (500 * 2 chains)
- R2WinBUGS does 334 burnin (after thinning) plus 500 samples (after burnin), but spits out only 812 MCMC samples from the 2 chains. I have not been able to fix that last inconsistency, and have decided to call it a low priority...