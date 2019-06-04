This program uses physical traits and biographical data of shelter animals to predict their outcome out of the following five possibilities:

Adoption
Transfer
Return To Owner
Euthanization
Death

The motivation and original data was retrieved from the following Kaggle competition:
https://www.kaggle.com/c/shelter-animal-outcomes/overview

The above competition uses data from the Austin Animal Center.

A multilayer perceptron was used for this problem and a softmax activation function was applied to the output as this is a classification problem. Multiple optimization techniques were also employed.

The Keras backend was used for this project with TensorFlow API.

The program is fairly accurate when predicting adoption, transfer, and return to owner. However, the results were very inaccurate for Euthanization and Death due to the low number of data points corresponding to these outcomes.