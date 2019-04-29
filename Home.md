![](https://i.imgur.com/HPOdOsR.png)

`climpred` is a package in development that is designed to make analysis of initialized global climate models easier.

## Why `climpred`?

There are many packages out there related to computing metrics on initialized geoscience predictions. However, we didn't find any one package that unified all our needs. 

`climpred` is built on top of `xarray` and introduces easy-to-use `PredictionEnsemble` objects. These objects track the prediction ensemble and all associated products with it (e.g., a control simulation, a reconstruction, observations). After attaching these products to the `PredictionEnsemble`, one can compute a given metric across many variables and products at once: `PredictionEnsemble.compute(metric='mae')`.

See a demo of the object-oriented features of `climpred` [here](https://nbviewer.jupyter.org/github/bradyrx/climpred/blob/master/notebooks/object_oriented_demo.ipynb).

## Contribute

We are looking for users to help test `climpred` and to contribute. Feel free to start issue threads for new features or bugs, or create a Pull Request. You can find a contribution guide [here](https://github.com/bradyrx/climpred/wiki/How-to-Contribute).

## Contact

Riley Brady: riley.brady@colorado.edu

Aaron Spring: aaron.spring@mpimet.mpg.de