# Results and Evaluation

- - -

Here are the results after analysing four differently trained neural networks and their absolute errors over 100 epochs each.

---

## Datasets

These result stem from neural networks that were either trained on a dataste containing either 128k or 1M points. These datasets can be found here: [128k](https://github.com/tschmele/bcg-neural-implicits/tree/main/dataset-generation/128k-dataset) / [1M](https://github.com/tschmele/bcg-neural-implicits/tree/main/dataset-generation/1000000-dataset)

## Neural Networks

All analysed Neural Networks have been trained for 100 Epochs. For each dataset two NNs have been trained, one with ``learning_rate = .001`` and the AdamW optimizer and one with ``learning_rate = .0001`` and the Adam optimizer. 

## Results

For this evaluation the error of 10k points has been calculated. The set of points between different epochs of the same NN were the same, while for each new NN a new set of 10k points has been generated. 

## Evaluation

Comparing the average error of the last epoch from all four NNs does not tell much at first glance.

| dataset   | learning rate | average error |
|-----------|---------------|---------------|
| 1 000 000 | .001          | 2.127e-3      |
| 1 000 000 | .0001         | 2.193e-3      |
| 128 000   | .001          | 5.186e-3      |
| 128 000   | .0001         | 1.499e-3      |

The main issue is that not in all the cases the 100th epoch performs the best. When comparing the best result of each network, the results are closer together. 

| dataset   | learning rate | epoch | average error |
|-----------|---------------|-------|---------------|
| 1 000 000 | .001          | 79    | 1.179e-3      |
| 1 000 000 | .0001         | 99    | 1.813e-3      |
| 128 000   | .001          | 83    | 1.727e-3      |
| 128 000   | .0001         | 100   | 1.499e-3      |

To find out why the best results are not closer to the final epoch with a learning rate of .001, we can plot the average error over the 100 epochs and compare the trends.

learning rate .001         |  learning rate .0001
:-------------------------:|:-------------------------:
![ds1000000-lr001](https://github.com/tschmele/bcg-neural-implicits/blob/main/error-evaluation/1000000-plots-old/avg_err.png)  |  ![ds1000000-lr0001](https://github.com/tschmele/bcg-neural-implicits/blob/main/error-evaluation/1000000-plots/avg_err.png)
![ds128000-lr001](https://github.com/tschmele/bcg-neural-implicits/blob/main/error-evaluation/128k-plots-old/avg_err.png)  |  ![ds128000-lr0001](https://github.com/tschmele/bcg-neural-implicits/blob/main/error-evaluation/128k-plots/avg_err.png)

In these plots it becomes more obvious why the two NNs with a learning rate of .0001 had their optimal result at the or close to the final epoch, while the others do not. Generally it appears that the combination of a learning rate of .001 and the AdamW optimizer does not allow the network to close in on one ideal solution and instead it ends up switching between fairly good results and far worse results. With the updated learning rate and optimizer, the networks generally improve from epoch to epoch with very small spikes. 

From these four NNs the 4th one, with a learning rate of .0001 and the 128 000 dataset, produces the best results. 

For further research it would be interesting to see how the network is affect by decreasing the learning rate even further or how different datasets and batchsizes influence the training of this model. 