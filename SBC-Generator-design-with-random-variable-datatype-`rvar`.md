`parameter`, `predictor`, `hyperparameter` are three variables that quantify the performance of your proposed generator and inference engine. To verify your proposal in a simulation-based manner, specific values are assumed for each variable based on which data and posterior samples are simulated to be compared with the initial assumed values. `rvar` whose motivation is treating the set of samples as one random variable object fits the goal of simulation-based test; different parameter values are tested but they are different faces of the same variable in essence. 

The focus of verification could be either robustness for the possible range of parameters (e.g. how much one's wage affects life expectancy) or predictor (e.g. what the range and distribution of the wages are) or hyperparameter (e.g. prior parameter for group heterogeneity or observational error). By specifying the variability with `rvars` as follows which is sorted in decreasing variability, the modeler can target the simulation test; greater variability and wider range are usually given to main variables. Note the signature `rvar<ndraws>[dim]` namely, multidimensional, sample-based representation of random variables. Assume the number of datasets `n_prival` is 1000 and the number of data values in one dataset `n_dataval` is 10.

- `rfun(rnorm, ndraws = 10)(n = 1000, mean = 1, sd = 1)`
	- rvar<10>[1000] mean ± sd: [1] 0.55 ± 0.84  [2] 0.85 ± 0.94 ...  [1000] 1.06 ± 0.65 
	- e.g. response variable / dataset 
- `rfun(rnorm, ndraws = 1)(n = 1000, mean = 1, sd = 1)`
	- rvar<1>[1000] mean ± sd: [1] 0.740 ± NA [2] -0.788 ± NA ...  [1000] -0.029 ± NA 
	- e.g. parameter
- `draws_rvars(x = rfun(rnorm, ndraws = 1) (n = 1000, 0, 2))`
	- rvar<1>[1000] mean ± sd: [1] -0.0017 ± NA [2] 3.1698 ± NA ... [1000] 0.8957 ± NA 
	- e.g. predictor whose values varies within one simulation but are the same across `n_prival` number of simulated datasets
- `rvar(rep(.1,10))`
	- rvar<1>[1] mean ± sd: [1] 0.1 ± NA
	- e.g. hyperparameter (no need for `rvar` type)

The following is the generator where all types are used. Main verification targets are `parameter` and `predictor` both of which are given distribution while `hyperparameter` (`prior_width`).
```
n_priorval = 200
n_dataval = 1
n_sample = 1000
prior_width = 10
generator <- function(true_params, predictor, hyperparams){
  # paramter
  w = true_params$w 
  b = true_params$b
  # predictor
  x = predictor$x 
  # hyperparamter
  sigma = hyperparams$sigma
  prior_width = hyperparams$prior_width
  n_dataval = hyperparams$n_dataval
  # generate
  n_priorval = ndraws(true_params)
  y_true = 1 / (1 + exp(-w*x-b))
  y <- rfun(rnorm, ndraws = n_dataval)(n = n_priorval, mean = y_true, sd = sigma) 
  gen_rvars <- draws_rvars(N = n_priorval, x = x, y = y, prior_width = prior_width, sigma = sigma)
  SBC_datasets(
    parameters = as_draws_matrix(true_params), 
    generated = draws_rvars_to_standata(gen_rvars)
  )
}

stan_code <- "
data {
  int N;
  vector[N] y;
  vector[N] x;
  real<lower=0> prior_width;
  real<lower=0> sigma;
}

parameters {
  real w;
  real b;
}

model {
  vector[N] y_true = inv_logit(w * x + b);
  y ~ normal(y_true, sigma);
  w ~ normal(0, prior_width);
  b ~ normal(0, prior_width);
}
"
backend <- SBC_backend_cmdstan_sample(cmdstan_model(write_stan_file(stan_code)), iter_sampling = n_sample)
datasets <- generator(
  true_params = draws_rvars(w = rvar(rnorm(n_priorval, 0, 1)), b = rvar(rnorm(n_priorval, 0, 1))), 
  predictor = draws_rvars(x = rfun(rnorm, ndraws = 1) (n = n_priorval, 0, 2)), 
  hyperparams = list(prior_width = 10, sigma = 0.1, n_dataval = 10)
)
result <- compute_results(datasets, backend)
plot_rank_hist(result)
```
---
Each stan program could be transformed into a factor and variable ([Berstein et. al., 2020](https://dl.acm.org/doi/10.1145/3412815.3416896)). `parameter`, `predictor`, `hyperparmeter` for which specific `rvar` are given are variables (oval in the figure) while the object of the verification test is factors (rectangle). Factor (your proposal)'s performance is quantified with simulation results given the specific `rvar` for each variable.
![](https://i.imgur.com/f53dMIC.png)