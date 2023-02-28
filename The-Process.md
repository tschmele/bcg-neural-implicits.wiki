# Code Pipeline

- - -
 
As a rough outline, the process contains three steps. Generating a set of traingdata, setting up and training a neural network and evaluating the neural network after training has been completed. The code for these three steps will be handled separately and is largely independet.

---

## Datasets for Training

The sets consist of N pairs of a point in 3D space and that points distance from a given SDF. 

The points for now are randomly generated using the ``rng.random(shape)`` function from numpys ``np.random.default_rng()``, which fills an array of a given shape with random values between 0 and 1. The distance is then calculated using the given SDF.

A longer description can be found in the [dataset readme](https://github.com/tschmele/bcg-neural-implicits/wiki/Dataset-Generation-README).

## Neural Networks

The neural network for this project is a fully connected feed forward network with 8 hidden layers of size 32. It takes three inputs, which are the koordinates of a point in 3D space and has one output, which is supposed to be the distance of the input point from the nearest surface.

Additionally there is a custom datast class to read in the generated sets and make them easily useable with pytorch. 

The traningsprocess is mostly identical to a previous exercise from this class and has been modified to load the custom dataset. Further change have been made to the loss function, the trainingsrate and the optimizer. All of their current values have been adopted from the [paper](https://github.com/tschmele/bcg-neural-implicits/tree/main/Paper) this project is based on.

A more detailed explanation of the NN model, dataset and training can be found [here](https://github.com/tschmele/bcg-neural-implicits/wiki/NN).

## Analysis and Evaluation

To help evaluate the trained NNs, the absolute difference between the estimation from a NN and the ground truth based on the given SDF is calculated as absolute error. These errors are calculated for large sets of randomly generated points. Those error arrays are plotted and the average is calculated as a basis for further manual analysis.

For the purpose of comparing different epochs of one trainingsprocess, loading each epoch and generating its error array has been automated and additionally plots the average error over all epochs.

Further reading on the error evaluation can be found in the [error readme](https://github.com/tschmele/bcg-neural-implicits/wiki/Error-Evaluation-README) and the results of our analysis [here](https://github.com/tschmele/bcg-neural-implicits/wiki/Results).