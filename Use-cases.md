## 1. Usecase elastic modulus
### General introduction to the problem
The problem is related to the identification of the Youngs modulus of concrete from experimental tests. It includes multiple levels
* Identification using the procedure from the standard - take the third loading cycle and chose a (random) reading before and after the loading (within the 20s) and compute the secant modulus (this is the Young's modulus)
* include the data during the loading phase as well
* include the uncertainty of the measurements (including both stress/strain or similarly load/displacements)
* estimate, how good the model is able to approximate the first and second loading cycle as well as the third one
* assume that for each sample (e.g. usually 3, but we usually have the compression data = first cycle for another 3) there is a different Young's modulus, compute the distribution of these Youngs moduli
* use an elastic model with the parameters identified from above in a constitutive formulation to predict the probability distribution of the mid-span displacement of a structure (e.g. 3-point bending test)


## Usecase Hannover fair demonstrator
<img src="https://raw.githubusercontent.com/wiki/BAMresearch/ModelCalibration/images/2020_10_DVM_Digital_images_20D38-1_small.jpg" alt="Hannover fair demonstrator" height="200"/>
<img src="https://raw.githubusercontent.com/wiki/BAMresearch/ModelCalibration/images/2020_10_DVM_Digital_images_20D38-48.jpg" alt="Hannover fair demonstrator" height="200"/>

The setup is used to illustrate the concept of a digital twin. Here, additional information should be provided by augmenting data with models to predict data that is not measurable (in this case that could be a stress within the structure, e.g. for a fatigue analysis).
In the setting, we are continously measuring the forces in 8 cables, the vertical displacement at 6 positions using laser sensors (10Hz) and additionally stereo cameras measuring displacements at the disk with the dots as seen in the figure. The latter is a different measuring device with a separate data acquisition system. 
* The first question is to understand what a good model is (2D/3D, trusses/beams/beams with connections). 
* Then, it is important to understand, where the model is "wrong" and potentially how to improve it.
* The goal in realtime is to identify while the car is passing over the bridge information related to its position, the speed.
* Finally, it is interesting to analyze the probability of failure, e.g. the probability the stress (not measured but an output of the bridge FEM model) is larger than a certain threshold.



## Usecase white box modelling and damage identification
### General introduction to the problem
Given insitu-CT data (complete displacement field) in a compression test or 3 point bending test for different loading scenarios, identify the constitutive model and also regions in the stress-strain domain that are not accurately captured by the model. Use the approach of the displacements in the model being latent random variables (FEMU-F) with the likelihood function being the residual of the pde to be solved. This can potentially be extended to multiple specimens (identifying a distribution of parameters instead of a single set of parameters).


## 2. Usecase critical height of explosives
### General introduction to the problem
This problem deals with finding the probability distribution of a threshold value that cannot be measured directly. As a result we will have to deal with censored data. Assume you produce an explosive (say sticks of dynamite) and you want to know to know the critical height from which you can drop a stick of dynamite triggering its explosion. Since you are a practical person, you conduct several tests (each time with a new stick of dynamite) where you drop the sticks from different heights (usually one applies so-called staircase or up-and-down test schemes here, see https://en.wikipedia.org/wiki/Up-and-Down_Designs). The outcome of each test is always one of two things: either you get an explosion or or you don't. After all experiments have been conducted, you want to estimate the probability density function (PDF) of the critical height, since you consider the critical height as a random variable across your produced sticks of dynamite.

### Description of the inference problem
Let us assume that the unknown distribution of the critical height - let us call it <img src="https://render.githubusercontent.com/render/math?math=h_c"> - follows a normal distribution <img src="https://render.githubusercontent.com/render/math?math=h_c\sim\mathcal{N}(\mu,\sigma)">. Hence, we want to infer the two parameters <img src="https://render.githubusercontent.com/render/math?math=\mu"> and <img src="https://render.githubusercontent.com/render/math?math=\sigma">. In order to formulate the likelihood function let us think about what each experiment tells us about <img src="https://render.githubusercontent.com/render/math?math=h_c">. First, let us assume that each stick of dynamite has its own "true" critical height. If we let it fall from a height lower than its true critical height, it will not explode and if we let it drop from a greater (or equal) elevation than its true critical height it will explode. So, if an experiment results in an explosion, we infer that the critical height of that particular stick was smaller or equal to the tested elevation, however, we do not know the exact value. This can be interpreted as a left-censored data point. Conversely, if an experiment does not result in an explosion we can conclude that the critical height of the corresponding stick was greater than the tested elevation - hence we have a right-censored data point. The corresponding likelihood function looks like this:

<p align="center"><img src="https://render.githubusercontent.com/render/math?math=\ell(\theta) = \prod_{i=1}^{n}P(h_{c,i}\leq h_i\mid\theta)^{\delta_i}P(h_{c,i}> h_i\mid\theta)^{1-\delta_i}"></p>

Here, <img src="https://render.githubusercontent.com/render/math?math=\theta=(\mu,\sigma)"> is the parameter vector, <img src="https://render.githubusercontent.com/render/math?math=n"> is the number of conducted tests, <img src="https://render.githubusercontent.com/render/math?math=h_{i}"> and <img src="https://render.githubusercontent.com/render/math?math=h_{c,i}"> are the tested elevation and the true critical height of dynamite stick <img src="https://render.githubusercontent.com/render/math?math=i"> respectively, and <img src="https://render.githubusercontent.com/render/math?math=\delta_i"> is defined as 1 if test <img src="https://render.githubusercontent.com/render/math?math=i"> resulted in an explosion, and <img src="https://render.githubusercontent.com/render/math?math=\delta_i=0"> if no explosion occurred in test <img src="https://render.githubusercontent.com/render/math?math=i">. If we replace the general terms <img src="https://render.githubusercontent.com/render/math?math=P(\cdot\mid\theta)"> with the respective ones of the normal distribution, we obtain

<p align="center"><img src="https://render.githubusercontent.com/render/math?math=\ell(\mu,\sigma) = \prod_{i=1}^{n}\Phi\Big(\frac{h_i-\mu}{\sigma}\Big)^{\delta_i}\Big(1-\Phi\Big(\frac{h_i-\mu}{\sigma}\Big)\Big)^{1-\delta_i}"></p>

where <img src="https://render.githubusercontent.com/render/math?math=\Phi"> is the cumulative distribution function (CDF) of the standard normal distribution. Given some test data, one can now solve this problem in a frequentist manner by maximizing the likelihood, or via a Bayesian approach, if one additionally defines priors for <img src="https://render.githubusercontent.com/render/math?math=\mu"> and <img src="https://render.githubusercontent.com/render/math?math=\sigma">.

## 3. Usecase component fatigue life
### General introduction to the problem
Assume you are the manufacturer of some mechanical component, whose structural integrity is import for safety reasons. Further assume, that the considered component is primarily experiencing cyclic loads during operation (the maginitude of which is known), so that the most important failure mode to design against is fatigue (e.g. low cycle faituge, LCF). In this setup, you now want to estimate the expected life of your component in statistical terms, so that you can give some guarantees about the component life span. Since the component is relevant from a safety perspective, you decide to do direct component testing. So, you take <img src="https://render.githubusercontent.com/render/math?math=n"> components from your production line, and give it to your testing lab. Since the testing procedure is expensive, you decide that each experiment should be stoped if failure did not occurr when reaching a high number of cycles, let us call it <img src="https://render.githubusercontent.com/render/math?math=N_\mathrm{max}">.

### Description of the inference problem
The component life span <img src="https://render.githubusercontent.com/render/math?math=N"> is modeled as a random variable with a Weibull distribution, i.e. <img src="https://render.githubusercontent.com/render/math?math=N\sim\mathcal{W}(\lambda, k)"> with scale <img src="https://render.githubusercontent.com/render/math?math=\lambda>0"> and shape <img src="https://render.githubusercontent.com/render/math?math=k>0">. From the <img src="https://render.githubusercontent.com/render/math?math=n"> tested components most of them failed before reaching <img src="https://render.githubusercontent.com/render/math?math=N_\mathrm{max}">, but some were still intact when reaching <img src="https://render.githubusercontent.com/render/math?math=N_\mathrm{max}">. The latter components are called runouts, and they represent right-censored data points, since their life is only specified to being greater than <img src="https://render.githubusercontent.com/render/math?math=N_\mathrm{max}">. The likelihood of this problem reads

<p align="center"><img src="https://render.githubusercontent.com/render/math?math=\ell(\theta) = \prod_{i=1}^{n}f_\mathcal{W}(N_i\mid\theta)^{\delta_i}P(N_i>N_\mathrm{max}\mid\theta)^{1-\delta_i}"></p>

where <img src="https://render.githubusercontent.com/render/math?math=\theta=(\lambda,k)"> is the parameter vector, <img src="https://render.githubusercontent.com/render/math?math=N_i"> is the number of applied load cycles on component <img src="https://render.githubusercontent.com/render/math?math=i"> until failure occurred, or <img src="https://render.githubusercontent.com/render/math?math=N_\mathrm{max}"> was reached, <img src="https://render.githubusercontent.com/render/math?math=f_\mathcal{W}"> is the probability density function (PDF) of the Weibull distribution and <img src="https://render.githubusercontent.com/render/math?math=\delta_i"> is a flag with <img src="https://render.githubusercontent.com/render/math?math=\delta_i=1"> if component <img src="https://render.githubusercontent.com/render/math?math=i"> failed during the test, and <img src="https://render.githubusercontent.com/render/math?math=\delta_i=0"> if component <img src="https://render.githubusercontent.com/render/math?math=i"> was a runout. If we express the general terms in the above equation with the PDF and CDF of the Weibull distribution, we obtain

<p align="center"><img src="https://render.githubusercontent.com/render/math?math=\ell(\lambda,k) = \prod_{i=1}^{n}\Big(\frac{k}{\lambda}\Big(\frac{N_i}{\lambda}\Big)\exp\Big\lbrace-\Big(\frac{N_i}{\lambda}\Big)^k\Big\rbrace\Big)^{\delta_i}\exp\Big\lbrace-\Big(\frac{N_i}{\lambda}\Big)^k\Big\rbrace^{1-\delta_i}."></p>

Given the results of the test campaign - similar to the usecase presented before - a parameter estimation can be obtained via the maximum likelihood method (frequentist approach), or via a Bayesian framework once priors for <img src="https://render.githubusercontent.com/render/math?math=\lambda"> and <img src="https://render.githubusercontent.com/render/math?math=k"> are defined.


## General remarks
 Latex modeling with [hack for latex rendering](https://gist.github.com/a-rodin/fef3f543412d6e1ec5b6cf55bf197d7b)

### Description of the inference problem
Here is some text related to likelihood and prior, forward model, data, ..
<img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">

### Description of the inference procedure
Here is some text related to the approach used to solve the problem (Gibbs, MCMC, special structures)