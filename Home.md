# Welcome to the DogBreedIdentification wiki!

## Data 

 * Download the kaggle dataset of dog breed.
              [kaggle data set](https://www.kaggle.com/c/dog-breed-identification/data)

 * Divide the dataset into training,validation,test sets

## First Model

 * We have taken top most 5 dog breeds and trained that data using a model from scratch ,we got an accuracy of 30%. Variance is very high then we introduced the drop-out in the model , now the accuracy has increased to 41% but still the variance is high so we used Image data Generator and generated images by flipping, zooming then the accuracy increased to 62%.
     * TODO: checkin the script used for training & validation that works with data checked in above. Provide a link here
         * List values of all hyperparameters used
         * Publish bias-variance-iterations graph on this page
         * List accuracies and log loss
         * Attach the log loss results for validation set.

## Transfer Learning

### Inception_v3

 * So the next plan was to use transfer learning,we have extracted the features from inception_v3 model and passed them to our model then the accuracy has jumped to 82%. Next,we have used the same model for all the breeds and got an accuracy of 82%.

    * TODO: 
      * Describe procedure and script and get the inception_3 model
      * Checkin the script for feature extraction using the dataset above. Provide link to script here.
      * List values of all hyperparameters used
      * Publish bias-variance-iterations graph on this page
      * List accuracies and log loss
      * Attach the log loss results for validation set.


### Xception

 *  Next, We trained with xception and inception_v3 models separately with a simple classifier at the end and obtained a log_loss of 2.4 and 2.05 respectively

   * TODO: 
      * Describe procedure and script and get the xception model
      * Checkin the script for feature extraction using the dataset above. Provide link to script here.
      * List values of all hyperparameters used
      * Publish bias-variance-iterations graph on this page
      * List accuracies and log loss
      * Attach the log loss results for validation set.

### VGG and InceptionV3

 * Now , the features from the models VGG and inceptionv3 were extracted and concatenated to get more features
     This input was given to 2 dense layers with 128 neurons to  get a log_loss of 0.55 and the val_acc was 0.83
    * TODO: 
       * For getting VGG and Inceptionv3 features. Refer to this. [vgg_inception_notebook](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/dog_exps-VGG%2Band%2BinceptionV3-Copy1.ipynb)
       * Checkin the script for feature extraction using the dataset above. Provide link to script here.
       * List values of all hyperparameters used
       * Publish bias-variance-iterations graph on this page
       * List accuracies and log loss
       * Attach the log loss results for validation set.

### Ensemble
![hybrid model](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/hybrid_architecture.png)
 * This ensemble is a average of four hybrid models.Current LB score of this model is 0.40.
     *  (model1+model2+model3+model4)/4=final predictions
* **model1**- In this model **original images** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).
* **model2**- In this model **flipped version of original images** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).
* **model3**- In this model **cropped dog images from yolo** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).
* **model4**- In this model **flipped version of cropped dog images from yolo** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).

learning rate	no. of epochs	batch size	activation function	weight initialization	optimizer	regularization	decay rate	momentum	Pre-processing	no of hidden layers	no of neurons for hidden layer	final validation accuracy	log loss
0.01	100	100	relu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.85	0.51
0.01	100	100	elu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.85	0.501
0.01	150	100	elu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.85	0.52
0.01	100	50	elu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.84	0.55
0.01	100	150	elu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.86	0.48
0.01	100	200	elu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.86	0.48
0.01	100	300	elu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.86	0.48
0.01	150	150	elu	glorot_uniform	sgd	none	0	0	Divided by255	3	512#512#120	0.85	0.5
0.01	150	100	elu	glorot_uniform	sgd	none	0.01	0	Divided by255	3	512#512#120	0.86	0.6
0.01	150	150	elu	glorot_uniform	sgd	none	0	0.01	Divided by255	3	512#512#120	0.85	0.5
0.01	100	150	elu	glorot_uniform	sgd	Dropout 0.25	0	0	Divided by255	3	512#512#120	0.86	0.49
0.01	100	150	elu	glorot_uniform	sgd	l2 reg 0.01	0	0	Divided by255	3	512#512#120	0.84	1
0.01	150	150	elu	glorot_uniform	sgd	l2 reg 0.01	0	0	Divided by255	3	512#512#120	0.84	1
0.01	2000	150	elu	glorot_uniform	sgd	l2 reg 0.01	0	0	Divided by255	3	512#512#120	0.84	0.85
0.01	150	150	elu	glorot_uniform	nadam	none	0	0	Divided by255	3	512#512#120	not working	not working


    * TODO: 
## Data Augmentation

 *  To the above models zoomed images were also added and averaged the predictions of three models. Here log_loss was reduced to 0.50. 
    * TODO: Code to the above ensemble method and for added zoomed is [here](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/inception_exception.ipynb) 
 * Now , a different approach was to localise the dog and crop them.So , using yolo the dogs were cropped and these were first  sent to the scratch model. it did not perform well it was over-fitting even faster and the val_acc was 0.22
    * TODO: Details 

## Other ..

 *  next approach was to go for pretrained model,the xception was used , where it gave me an val_acc of 0.86

## Object Localisation

  * TODO: Steps and code to execute Yolo.
  * steps:
  *  clone the yad2k repo
  *  Now follow the instructions in the repo to make the keras model.
  *  Now tweak the test_yolo.py file to give the bounding boxes for dogs and then crop(Here i used not person crops        as some dogs will be detected  not as dogs but  different animals.  
  *  the cropped images were saved as folders of different breeds.

## Insights


***
the alexnet paper's data augmentation was useful to improve logloss as it proves the fact that more data will give will result in a better model.

***
Localisation was used to to only concentrate on the part we require
***


