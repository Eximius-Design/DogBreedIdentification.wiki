# Welcome to the DogBreedIdentification wiki!

## Data 

 * Download the kaggle dataset of dog breed from
              [here](https://www.kaggle.com/c/dog-breed-identification/data).

 * Divide the dataset into training,validation,test sets 
    * Script that processes kaggle data and creates stratified train and validation sets is [here](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/stratified_train_validation%20.ipynb).

## First Model

 * We have taken top most 5 dog breeds and trained that data using a model from scratch ,we got an accuracy of 30%. Variance is very high then we introduced the drop-out in the model , now the accuracy has increased to 41% but still the variance is high so we used Image data Generator and generated images by flipping, zooming then the accuracy increased to 72%.
 * In our model we have used adam optimizer,categorical cross entropy as loss function, 6 convolutional layers,3 max pooling layers and a fully connected layer. 
 * Refer this [program](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/Dog_Breed_Scratch.ipynb) for the scratch model.
***
![acc and loss curves](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/train_sm1.png)
![acc1 and loss curves1](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/val_sm1.png)
***
* As we can see above training accuracy increased as we increased the number of epochs but after a certain point validation accuracy started decreasing and validation loss is increasing. Both validation accuracy and validation loss are noisy which clearly states that our model is over fitting the data.
* To overcome over-fitting we have to increase the size of the dataset or use ensemble techniques or use pre-trained models.

## Transfer Learning

### Inception_v3

 * So the next plan was to use transfer learning,we have extracted the features from inception_v3 model and passed them to our model then the accuracy has jumped to 89%.
      * Images of size 300\*300\*3 were used 
      * We have used relu activations in the hidden layers for the classifier and softmax on output layer(relu-->softmax).
      * 1024-->120 are the neurons configuration in each layer.
      * Using the above model 98% training accuracy and 89% val acc and 0.08,0.30 losses for training and validation 
        data respectively were achieved.
      * For the same configuration with the image size of 224\*224\*3, 77% validation accuracy was achieved.
      * Bias-variance-iterations graphs 
***
![acc and loss curves](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/inception.png)
***
  * The script for the above model can be found [here](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/Inception.ipynb).

### Xception

 *  Next, We trained with xception model separately with a simple classifier at the end and obtained a log_loss of 0.32 with 0.89 validation accuracy. 0.18 training loss and accuracy of 0.95.

      * Better results were obtained when image size 300\*300\*3 was used than 224\*224\*3. 
      * In this only one hidden layer was used with 1024 neurons.
      * relu-->softmax
      
      *** 
       ![accuracy and loss graphs](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/xception.png)
      ***
      
      * Code to the above model can be found [here](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/xceptionpoint35.ipynb)
      

### VGG and InceptionV3

 * Now , the features from the models VGG and inceptionv3 were extracted and concatenated to get more features
     This input was given to 2 dense layers with 1024,512 neurons to  get a log_loss of 0.55 and the val_acc was 0.81

 *  For getting VGG and Inceptionv3 features. Refer to this. [vgg_inception_notebook](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/dog_exps-VGG%2Band%2BinceptionV3-Copy1.ipynb)
 *  We have used relu activations in the two hidden layers for the classifier and softmax on output layer(relu-->relu-->softmax),sgd optimizer with lr=0.001.  
 *  Using the above model 88% training accuracy and 82% val acc and 0.1,0.65 losses for training and validation 
        data respectively were achieved.(over-fitting can be observed at epoch 60 in the graph)
       

***
![acc and loss curves](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/vgg_incep.png)
***
       
       

### Ensemble
![architecture](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/modelarch.png)
 * This ensemble is a average of four hybrid models.Current LB score of this model is 0.40.
     *  (model1+model2+model3+model4)/4=final predictions
* code for this model----[code for notebook](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/hybrid_ensemble_lb0.40.ipynb)
* **model1**- In this model **original images** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).
![model1](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/model1.png)
* **model2**- In this model **flipped version of original images** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).
![model2](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/model2.png)
* **model3**- In this model **cropped dog images from yolo** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).
![model3](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/model3.png)
* **model4**- In this model **flipped version of cropped dog images from yolo** were resized to (300,300) and bottle neck features were extracted from inceptionv3(9k,2048),inception resnet v2(9k,2048),xception(9k,1536) and concatenated to form the input(9k,5632) features to fully connected network(512,512,120).
![model4](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/model4.png)


## Data Augmentation

 *  To the above models zoomed images were also added and averaged the predictions of three models. Here log_loss was reduced to 0.50. 
    * Code to the above ensemble method and for added zoomed is [here](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/inception_exception.ipynb) 
 * Now , a different approach was to localise the dog and crop them.So , using yolo the dogs were cropped and these were first  sent to the scratch model. it did not perform well it was over-fitting even faster and the val_acc was 0.22
 * 4 CONV layers with 16,32,64,128 filters were used and these were fed to a output dense layer.
  

## Other ..

 *  next approach was to go for pretrained model,the xception was used , where it gave me an val_acc of 0.86

## Object Localisation

  * Steps and code to execute Yolo.
  
  *  clone the yad2k repo [link to repo](https://github.com/allanzelener/YAD2K.git)``
  *  Now follow the instructions in the repo to make the keras model.
  *  Now tweak the test_yolo.py file to give the bounding boxes for dogs and then crop(Here i used not person crops        as some dogs will be detected  not as dogs but  different animals.  [tweaked yolo.py](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/programs/test_yolo.py)
  *  the cropped images were saved as folders of different breeds.
  

***
![uncropped](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/uncropped.jpg)
![cropped](https://github.com/Eximius-Design/DogBreedIdentification/blob/master/images/cropped_using_yolo.jpg)

***


## Insights


***
the alexnet paper's data augmentation was useful to improve logloss as it proves the fact that more data will give will result in a better model.

***
Localisation was used to to only concentrate on the part we require
***


