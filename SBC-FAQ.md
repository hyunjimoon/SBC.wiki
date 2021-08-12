# SBC argument recommendations
The number of datasets `N`, the number of posterior samples from each dataset `M` affect SBC test results. `M` is understood as the minimum targeted effective sample size for all parameters. Within SBC workflow, these choices are encoded with `n_datasets`, `iter_warmup`, `iter_sampling`, `thin_rank` arguments. 

![](https://i.imgur.com/GAjBZnW.png)
Example of diagnostics affected by the argument, `thin_rank` (from 10 (default) to 40 to 50) shows the need for a more robust design regarding input arguments.

## Autocorrelation 
It is recommended that the posterior sample not having autocorrelation which can be adjusted in two ways. First is online; doubling the ESS with online inspection of `ESS_tail`.  during sampling and double the    `compute_results` level via `thin_ranks` parameters.

## Which parameter and diagnostics to use?
This rests upon modeler's choice, but we observed `lp__` and `ess_tail` are most conservative diagnostics in most cases. As illustrated, lp__ tends to be most robust, giving nonNA `ess`; higher `ess_bulk` does not necessarily mean higher `ess_tail`. Refer to this [Rhat_ESS](https://github.com/avehtari/rhat_ess) for the comparison of the two. 
```
> fit$[[1]]
 variable  rhat ess_bulk ess_tail
 lp__      1.01      224      219
 rate[1]   1.04      129      243
 rate[2]   1.04      118       NA
 rate[3]   1.05      120       NA
 p21       1.01      308      340
 p31       1.01      342      253
> fit$[[11]]
 variable  rhat ess_bulk ess_tail
 lp__      1.02      185      249
 rate[1]   1.01      236       NA
 rate[2]   1.01      229      226
 rate[3]   1.01      210      200
 p21       1.01      258      301
 p31       1.01      369       NA

```
Their tendency se

## Is SBC_hacking ok?
def: changing arguments until SBC test is passed which could understate the false positive.

## Power, false positive, false discovery rate
Ongoing discussion on the SBC test can be found in [this](https://discourse.mc-stan.org/t/sbcs-power-false-positive-and-false-discovery-rate/23404) post.


# Diagnostics
## Rank smoothing
ranking samples with ties when dealing with discrete parameters: Eq. 1 and 2 from [this](https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.1541-0420.2009.01191.x) paper give two ways to "smooth" the ranks.

## Interpreting numeric summary
Among the distance measure for two discrete distributions, `pval`, `max_diff`, `Wasserstein`, `Cumulative Jensen-Shannon divergence` is supported.

## Interpreting graphic summary
Bias and dispersion are two main calibration targets for a given joint distribution simulator. From the four-quadrant in SBC_diff plot, one breach (outside the interval) might indicate bias whereas two breaches in (1,3) or (2,4) might allude dispersion.

