# Problem

Predict mpg off of a set of car features using linear regression. Tweak hyper-parameters to see how it impacts model performance.

# Dataset

LINK: http://archive.ics.uci.edu/ml/machine-learning-databases/auto-mpg/auto-mpg.data

# Results


## Base Model

LOSS: 172.04365442976166

MEAN SQUARED ERROR: 172.0436553955078

MEAN ABSOLUTE ERROR: 11.08707332611084

### Tensor Board
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/tboard_graph.JPG)

### History Trends
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/base_loss.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/base_mae.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/base_mse.png)

## Increased Learning Rate Model

### Base Comparison

ORIGINAL LOSS: 172.04365442976166

CHANGE: -151.1121547191958

NEW LOSS: 20.93149971056588


ORIGINAL MEAN SQUARED ERROR: 172.0436553955078

CHANGE: -151.11215591430664

NEW MEAN SQUARED ERROR: 20.931499481201172


ORIGINAL MEAN SQUARED ERROR: 11.08707332611084

CHANGE: -7.368539571762085

NEW MEAN SQUARED ERROR: 3.718533754348755


### History Trends
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/increased_learning_rate_loss.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/increased_learning_rate_mae.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/increased_learning_rate_mse.png)

## Increased Batch Size Model

### Base Comparison

ORIGINAL LOSS: 172.04365442976166

CHANGE: 376.1322940874703

NEW LOSS: 548.175948517232


ORIGINAL MEAN SQUARED ERROR: 172.0436553955078

CHANGE: 376.1322479248047

NEW MEAN SQUARED ERROR: 548.1759033203125


ORIGINAL MEAN SQUARED ERROR: 11.08707332611084

CHANGE: 11.180399894714355

NEW MEAN SQUARED ERROR: 22.267473220825195


### History Trends
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/increased_batch_size_loss.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/increased_batch_size_mae.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/increased_batch_size_mse.png)


## SGD Optimized Model

### Base Comparison

ORIGINAL LOSS: 172.04365442976166

CHANGE: -87.8859040948409

NEW LOSS: 84.15775033492076


ORIGINAL MEAN SQUARED ERROR: 172.0436553955078

CHANGE: -87.88590240478516

NEW MEAN SQUARED ERROR: 84.15775299072266


ORIGINAL MEAN SQUARED ERROR: 11.08707332611084

CHANGE: -3.9442310333251953

NEW MEAN SQUARED ERROR: 7.1428422927856445


### History Trends
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/sgd_optimizer_loss.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/sgd_optimizer_mae.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/sgd_optimizer_mse.png)


## Sigmoid Activation Model

### Base Comparison

ORIGINAL LOSS: 172.04365442976166

CHANGE: 113.50255806838413

NEW LOSS: 285.5462124981458

ORIGINAL MEAN SQUARED ERROR: 172.0436553955078

CHANGE: 113.50254821777344

NEW MEAN SQUARED ERROR: 285.54620361328125


ORIGINAL MEAN SQUARED ERROR: 11.08707332611084

CHANGE: 4.191481590270996

NEW MEAN SQUARED ERROR: 15.278554916381836


### History Trends
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/sigmoid_activation_loss.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/sigmoid_activation_mae.png)
![](https://github.com/night2wolf/CS490-ML-Lab2/blob/master/question-1/output/sigmoid_activation_mse.png)
