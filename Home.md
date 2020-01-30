Welcome to the Diabetic-Retinopathy-Prediction wiki!

Introduction

The fastest growing cause of blindness is diabetic retinopathy or DB. This occurs when high blood sugar causes damage to blood vessels in the retina causing vision problems. There are four stages of DR, including mild non-proliferative when small areas of the blood vessels swell, moderate non-proliferative when entire blood vessels swell, severe non-proliferative when several blood vessels blocked, and proliferative when new blood vessels are formed and retinal detachment is possible. Interestingly, early detection can reduce the risk of blindness by 95%. However, the lack of doctors and inconsistency on eye exams causes difficulty of detection. This project focuses on leveraging machine learning techniques to improve accuracy in eye exam detection and the overall impact of DR in society.

Convolutional Neural Network

The first machine learning technique explored was a convolutional neural network (CNN). This type of deep learning algorithm takes images as inputs and assigns importance to various aspects of the image and is able to differentiate them. In this case, we receive a dataset of 1500 retina images and assign 70% as training data and 30% as test data. We started by building a small CNN with an input, five hidden layers, and an output layer. According to CNN structure, each layer has 3 sections including a linear convolution, a non-linear activation function, and a dimensionality reduction or pooling function. A summary of the first model is shown in figure 1 below.


Figure 1. Summary of CNN Model 1


This first model achieved a test set accuracy of 0.7166 and the training set accuracy and loss shown in figure 2 below.


Figure 2. CNN Model 1 Performance


Seeing the relatively low accuracy, I decided to increase the training epochs from 15 to 30 and the steps per epoch from 8 to 15. This second model achieved a test set accuracy of 0.7133 and a training set accuracy shown in figure 3 below.


Figure 3. CNN Model 2 Performance
 

The test set accuracy was actually lower than the first model. The lower accuracy and increased computation time do not justify the increase in epochs and we revert back to the original number of epochs and steps. For the next model we also add an additional layer. A summary of the third CNN model is found below.


Figure 4. CNN Model 3 Summary


Adding an additional layer proved to add no predictive value to the model. The test set accuracy was the same as in model 1, 0.7166. The training set performance of model 3 is shown in figure 5 below.


Figure 5. CNN Model 3 Performance
 

In order to increase the accuracy of the model and prevent overfitting we choose to add dropout functions throughout the network. These functions do not take into consideration a percentage of randomly selected neurons during training. A summary of model 4 is shown in figure 6 below.


Figure 6. CNN Model 4 Summary


Although we added 3 dropout functions that take into consideration only 80% of the neurons in their respective layer, the test set accuracy was not significantly improved. Interestingly, the test set accuracy remained exactly the same at 0.7166. The training set performance of model 4 is shown in figure 7 below.


Figure 7. CNN Model 4 Performance


In order to further improve the accuracy of the model and in pursuit of the 98% accuracy goal, we decide to utilize transfer learning. We import the VGG16 model that comes with 11 pre- made convolutional layers. We notice an increased computational speed and therefore increase the epochs to 100. A summary of the transfer learning based model is shown in figure 8 below.


Figure 8. CNN Model 5 Summary


The performance of the model on the training set model increased significantly over the epochs. At 100 epochs the training set accuracy reached more than 0.9. Figure 9 shows that a high training set accuracy but this came at the cost of test set accuracy. The final accuracy was only 0.66 which is lower than the previous models and shows an overfitting problem.


Figure 9. CNN Model 5 Performance
  

To help us better visualize the results of the model we built the confusion matrix shown in figure 10 below. The model is performing well with images that do not have the disease but not so much with the others. This is probably because the number of images in the training set without the disease was much higher than those that did not.


Figure 10. CNN Model 5 Confusion Matrix


We can also look at the classification metrics to examine the model’s performance in more detail. Figure 11 below shows the precision, recall, and f1-scores for each category of the model. Supporting the findings from the confusion matrix, we see that the precision and recall scores are significantly higher for the no disease category than any other category. In order to improve the model and combat the overfitting problem I believe it is necessary to add additional images that are better balanced throughout the five categories.


Figure 11. CNN Model 5 Classification Metrics


Support Vector Machine


The second machine learning technique explored was a support vector machine (SVM). This type of algorithm also takes images as inputs and assigns importance to various aspects of the image to differentiate them. The difference is that a CNN is non-linear whereas a SVM is a linear classifier. One of the main differences between a CNN and SVM is the level of image pre- processing required. Whereas the neural network allows us to feed a data-generator with images, a support vector machine requires us to transform images into vectors that the algorithm can understand and process. Since the total data set consists of 1500 images then the computation time was very elevated. We then built a feature matrix with all the images converted into vectors of 270,000 components and scaled it before feeding it into a SVM model. We utilized the default parameters for training, including a random state of 42, a regularization term of 1, and an auto-generated gamma. The complete information on the model is shown in figure 12 below.


Figure 12. SVM Model Summary


We decided against cross validation for the selection of the parameters because of the computational intensiveness. In fact, the model with the default parameters took 3 hours and 49 minutes to give predictions for the 300 images in the test set. Therefore, we conclude not doing cross validation was the best decision. Nevertheless, the accuracy of the model does not support this conclusion. The model has an accuracy of only 0.633. A confusion matrix of the predicted vs actual results is shown in figure 13 below. In similarity to the CNN, the model is effective only in images without the disease.


Figure 13. SVM Model Confusion Matrix


We can obtain a more detailed outline of the model’s performance using the classification metrics. Supporting the conclusion from the confusion matrix, the model has a relatively good performance with images that do not have the disease. However, this performance is not imitated in images with the disease especially as the disease gets more severe.


Figure 14. SVM Model Classification Metrics


Conclusion

The purpose of this report was to develop a machine learning model to classify images of eyes according to the degree of diabetic retinopathy or DB. The vision problems caused by this disease are due to high blood sugar causing damage to blood vessels in the retina. Therefore, there are five stages of DB that we attempted to classify including: no disease, mild non-proliferative, moderate non-proliferative, severe non-proliferative, and proliferative. The first model was a convolutional neural network. After building our own network and utilizing transfer learning the best accuracy on the test set was of 0.7166. The second model was a support vector machine which achieved a smaller accuracy of 0.633. The performance of these models does not reach the goal of 98% accuracy but we think it would be difficult to achieve that with this data set. In future projects, we suggest utilizing a data set with more images for each of the stages of the disease. Otherwise, building binary classification models instead of multi-class classification would probably yield better results.

References

Mamun, Iftekher. “A Simple CNN: Multi Image Classifier.” Medium, Towards Data Science, 8 Apr. 2019, towardsdatascience.com/a-simple-cnn-multi-image-classifier-31c463324fa.

Brownlee, Jason. “Display Deep Learning Model Training History in Keras.” Machine Learning Mastery, 3 Oct. 2019, machinelearningmastery.com/display-deep-learning-model- training-history-in-keras/.

Morris, Sharon. “Image Classification Using SVM.” RPubs, 2018, rpubs.com/Sharon_1684/454441.