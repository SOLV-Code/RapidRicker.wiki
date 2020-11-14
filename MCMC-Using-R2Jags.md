*Just a place to park some initial notes for now*



## Model Forms

### Standard Ricker

```
Ricker.model.MCMC <- function(){
    for (i in 1:N) {                       #loop over N sample points
      R_Obs[i] ~ dlnorm(Y[i],tau_R)          #likelihood -> predicted value for NA in data set
      Y[i] <- RS[i] +log(S[i])               # calc log(R) - fitted values
      RS[i] <- alpha - beta * S[i]           # ricker model 
      Rep[i] ~ dlnorm(Y[i],tau_R)
    }

    Rec_track_BY1<- Rep[N-track-3]  
    Rec_track_BY2<- Rep[N-track-2]  
    Rec_track_BY3<- Rep[N-track-1]  
    Rec_track_BY4<- Rep[N-track]
    
    alpha ~ dnorm(p.alpha,tau_alpha)        #prior for alpha (actually ln.alpha!) -> fix? 
    beta <-1/C					   # prior for beta
    C~ dlnorm(p.beta, tau_beta)       			   # prior for beta 
    tau_R ~ dgamma(0.001,0.001)                    #prior for precision parameter
    sigma <- 1/sqrt(tau_R) 			# changed based on Fleishman and Evenson     	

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