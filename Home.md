# Welcome to the DogBreedIdentification wiki!


1) Download the kaggle dataset of dog breed.

2) Divide the dataset into training,validation,test sets

3) We have taken top most 5 dog breeds and trained that data using a model from scratch ,we got an accuracy of 30%.Variance is very high then we introduced the dropout in the model , now the accuracy has increased to 41% but still the variance is high so we used Imagedata Generator and generated images by flipping, zooming then the accuracy increased to 62%.

4)So the next plan was to use transfer learning,we have extracted the features from inception_v3 model and passed them to our model then the accuracy has jumped to 82%. Next,we have used the same model for all the breeds and got an accuracy of 82%.

5) Next, We trained with xception and inception_v3 models seperately with a simple classifier at the end and obtained a log_loss of 2.4 and 2.05 respectively.

6) Now , the features from the models VGG and inceptionv3 were extracted and concatenated to get more features
     This input was given to 2 dense layers with 128 neurons to  get a log_loss of 0.55 and the val_acc was 0.83

7) Next, we extracted features of xception and inception_v3 models and concatenated both. Then predicted features were sent to a simple classifier containing 120 neurons in output layer.
   Features were extracted for both original and flipped images which results in two models. Predictions of the two 
   models were averaged and obtained a log_loss of 0.54.

8) To the above models zoomed images were also added and averaged the predictions of three models. Here log_loss was reduced to 0.50. 

9) Now , a different approach was to localise the dog and crop them.So , using yolo the dogs were cropped and these were first  sent to the scratch model. it did not perform well
    it was overfitting even faster and the val_acc was 0.22
10) next appraoch was to go for pretrained model,the xception was used , where it gave me an val_acc of 0.86

11)---more things--- to try


**Insights**


***
the alexnet paper's data augmentation was useful to improve logloss as it proves the fact that more data will give will result in a better model.

***
Localisation was used to to only concentrate on the part we require
***


