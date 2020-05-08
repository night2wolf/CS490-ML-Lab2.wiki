Problem:
Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.

Dataset
Link: [Dataset](https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data)

We did try tweaking few parameter in both the model. Also we compared the performance of both CNN and LSTM model. The parameter change result and comparison result discussed below:

(1)	Default model (no change):

Result:
CNN model performance for sentiment analysis problem is below:
Accuracy: 61.85%, loss: 0.97

LSTM model performance for sentiment analysis problem is below:
Accuracy: 63.72%, loss: 0.93

(2)	1st change:
Changing dropout rate of 1st dropout layer from .2 to .5, in generateModel
Changing dropout rate of 1st dropout layer from .2 to .5 for LSTM, and changing dropout rate of 1st dropout layer from .33 to .5 for CNN.

Result:
CNN model performance for sentiment analysis problem is below:
Accuracy: 62.19%, loss: 0.99
LSTM model performance for sentiment analysis problem is below:
Accuracy: 63.78%, loss: 0.93

(3)	2nd Change:
Max input length changed from 45 to 80
Result:

No improvement

(4)	3rd change
epoc = 10 for CNN, 7 for LSTM, test: .2, train : .8
Result
CNN model performance for sentiment analysis problem is below:
Accuracy: 65.74%, loss: 0.89

LSTM model performance for sentiment analysis problem is below:
Accuracy: 66.40%, loss: 0.86


(5)	4th change
Default, Adding a dropout rate with .5 in main.

Result
CNN model performance for sentiment analysis problem is below:
Accuracy: 62%, loss: 0.97

LSTM model performance for sentiment analysis problem is below:
Accuracy: 64%, loss: 0.94

(6)	5th change
Default and for first dropout layer changing a dropout rate with .5 in main, changing test size to .2
CNN model performance for sentiment analysis problem is below:
accuracy: 64.46%, loss: 0.93

LSTM model performance for sentiment analysis problem is below:
accuracy: 67.27%, loss: 0.84


Final inference:

So, we can see from the above changes LSTM model always performs better than CNN, in terms of Accuracy and Loss. The model we choose is as below:

Default, for first dropout layer changing a dropout rate with .5 in main, changing test size to .2

Result
CNN model performance for sentiment analysis problem is below:
Accuracy: 65.74%, loss: 0.89

LSTM model performance for sentiment analysis problem is below:
Accuracy: 66.40%, loss: 0.86

Epoch V Accuracy Graph for CNN:
![CNN Epoch Vs Accuracy graph](https://drive.google.com/open?id=1xZhFot4qxlQce7urTw7OV8mxlWPNR75V)

Epoch Vs Loss Graph for CNN:
![CNN Epoch Vs Loss Graph](https://drive.google.com/open?id=1Pib8B6rDKyFBjWZLukJHJnMHTOQ6mPtq)
Epoch V Accuracy Graph for LSTM:
![LSTM Epoch Vs Accuracy Graph](https://drive.google.com/open?id=1pCTNgJDF23kcyh2JVsYOTMg1r3eslcVC)
Epoch V Loss Graph for LSTM:
![Epoch V Loss Graph for LSTM](https://drive.google.com/open?id=1x8IsETf6Z4Du9r5r96ns1Zc5YkljcbwI)
