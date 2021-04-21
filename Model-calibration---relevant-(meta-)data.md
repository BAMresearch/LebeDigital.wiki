# exp. data (model error?)
* sensors (with spatial positions, correlations, sensor accuracy)
* setup (e.g. compression test on concrete, tensile test of steel)
  * material
  * geometry
* access information (publicly available?)
* store query, version of data
* store result of query ?
* preprocessing steps, pipeline (where to put this, workflow?)

# model (forward)
* parameters (values or just types?)
* simulation procedure 
  * FEM, CFD, 
     * constititutive model (plasticity, fatigue)
     * resolution in space and time
     * discretization scheme
* software 
  * url/git
  * version
  * maintainer, company

# inference 
  * priors
  * likelihood
     * model error
  * inference scheme (MCMC, Gibbs, Variational Bayes, deterministic)
     * parameters (num_samples, burn_in)

# results
  * (posterior) parameters 
  * applicability of model / model parameters (e.g. temperature, strain range, ...)
  * metrics describing the quality of model calibration
  * similar results with other models (e.g. Bayes factor)
  * how was the complete workflow setup (computational workflow?)


