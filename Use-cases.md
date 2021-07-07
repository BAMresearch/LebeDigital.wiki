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
<img src="https://raw.githubusercontent.com/wiki/BAMresearch/ModelCalibration/images/2020_10_DVM_Digital_images_20D38-1_small.jpg" alt="Hannover fair demonstrator" height="300"/>
<img src="https://raw.githubusercontent.com/wiki/BAMresearch/ModelCalibration/images/2020_10_DVM_Digital_images_20D38-48.jpg" alt="Hannover fair demonstrator" height="300"/>




## Usecase white box modelling and damage identification

## General remarks
 Latex modeling with [hack for latex rendering](https://gist.github.com/a-rodin/fef3f543412d6e1ec5b6cf55bf197d7b)

### Description of the inference problem
Here is some text related to likelihood and prior, forward model, data, ..
<img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">

### Description of the inference procedure
Here is some text related to the approach used to solve the problem (Gibbs, MCMC, special structures)