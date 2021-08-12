# SBC argument recommendations
The number of datasets `N`, the number of posterior samples from each dataset `M` affect SBC test results. `M` is understood as the minimum targeted effective sample size for all parameters. Within SBC workflow, these choices are encoded with `n_datasets`, `iter_warmup`, `iter_sampling`, `thin_rank` arguments. 

![](https://i.imgur.com/GAjBZnW.png)
Example of diagnostics affected by the argument, `thin_rank` (from 10 (default) to 40 to 50) shows the need for a more robust design regarding input arguments.

## Autocorrelation 
It is recommended that the posterior sample not having autocorrelation which can be adjusted in two ways. First is online; doubling the ESS with online inspection of `ESS_tail`.  during sampling and double the    `compute_results` level via `thin_ranks` parameters.

## Is SBC_hacking ok?
def: changing arguments until SBC test is passed which could understate the false positive.

## Power, false positive, false discovery rate
Ongoing discussion on the SBC test can be found in [this](https://discourse.mc-stan.org/t/sbcs-power-false-positive-and-false-discovery-rate/23404) post.

## ESS_bulk vs ESS_tail
It is ongoing research but for SBC, `ESS_tail` is more recommended. Refer to this [Rhat_ESS](https://github.com/avehtari/rhat_ess) for the comparison of the two.

# Diagnostics
## Rank smoothing
ranking samples with ties when dealing with discrete parameters: Eq. 1 and 2 from [this](https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.1541-0420.2009.01191.x) paper give two ways to "smooth" the ranks.

## Interpreting numeric summary
Among the distance measure for two discrete distributions, `pval`, `max_diff`, `Wasserstein`, `Cumulative Jensen-Shannon divergence` is supported.

## Interpreting graphic summary
Bias and dispersion are two main calibration targets for a given joint distribution simulator. From the four-quadrant in SBC_diff plot, one breach (outside the interval) might indicate bias whereas two breaches in (1,3) or (2,4) might allude dispersion.

