Terminology is often confusing and highly variable amongst those that make predictions in the geoscience community. Here we define some common terms in climate prediction and how we use them in `climpred`.

## Simulation Design

*perfect model experiment*:
`m` ensemble members are initialized from a control simulation at `n` randomly chosen initialization dates and integrated for `l` lead years [[5]](https://doi.org/10/ch4kc4).

*Hindcast ensemble*: (would like a citation for this as a real term)
`m` Ensemble members are initialized from a reference simulation (reconstruction from reanalysis) at `n` initialization dates (usually every year) and integrated for `l` lead years [[1]](https://doi.org/10.5194/gmd-9-3751-2016).

## Comparisons

*(Potential) Predictability*: This characterizes the "ability to be predicted" rather than the current "ability to predict." One acquires this by computing a metric (like the anomaly correlation coefficient (ACC)) between the prediction ensemble and a verification member (in a perfect-model setup) or the reconstruction that initialized it (in a hindcast setup). 

*(Prediction) Skill*: This characterizes the current ability of the ensemble forecasting system to predict the real world. This is derived by computing the ACC between the prediction ensemble and observations of the real world.

## Forecasting

*Hindcast*: Retrospective forecasts of the past initialized from a reconstruction integrated under external forcing [[1]](https://doi.org/10.5194/gmd-9-3751-2016)

*Prediction*: Forecasts initialized from a reconstruction integrated into the future with external forcing [[1]](https://doi.org/10.5194/gmd-9-3751-2016)

*Projection*: An estimate of the future climate that is dependent on the externally forced climate response, such as anthropogenic greenhouse gases, aerosols, and volcanic eruptions [[2]](https://doi.org/10.1175/BAMS-D-12-00241.1).


*Uninitialized Ensemble*: 

## Simulations

*Reconstruction/Reanalysis/Assimilation*:

## References

1. Boer, G. J., Smith, D. M., Cassou, C., Doblas-Reyes, F., Danabasoglu, G., Kirtman, B., Kushnir, Y., Kimoto, M., Meehl, G. A., Msadek, R., Mueller, W. A., Taylor, K. E., Zwiers, F., Rixen, M., Ruprich-Robert, Y., and Eade, R.: The Decadal Climate Prediction Project (DCPP) contribution to CMIP6, Geosci. Model Dev., 9, 3751-3777, https://doi.org/10.5194/gmd-9-3751-2016, 2016. 

2. Meehl, G. A., Goddard, L., Boer, G., Burgman, R., Branstator, G., Cassou, C., ... & Karspeck, A. (2014). Decadal climate prediction: an update from the trenches. Bulletin of the American Meteorological Society, 95(2), 243-267. https://doi.org/10.1175/BAMS-D-12-00241.1

3. Palmer, T. N., Doblas-Reyes, F. J., Weisheimer, A., & Rodwell, M. J. (2008). Toward seamless prediction: Calibration of climate change projections using seasonal forecasts. Bulletin of the American Meteorological Society, 89(4), 459-470. https://doi.org/10.1175/BAMS-89-4-459

4. Hurrell, J., Meehl, G. A., Bader, D., Delworth, T. L., Kirtman, B., & Wielicki, B. (2009). A unified modeling approach to climate system prediction. Bulletin of the American Meteorological Society, 90(12), 1819-1832. https://doi.org/10.1175/2009BAMS2752.1

5. Griffies, S. M., and K. Bryan. “A Predictability Study of Simulated North Atlantic Multidecadal Variability.” Climate Dynamics 13, no. 7–8 (August 1, 1997): 459–87. https://doi.org/10/ch4kc4.
