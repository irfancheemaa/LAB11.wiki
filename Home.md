Welcome to the LAB11 wiki!

The first model with few layers had an test accuracy of 0.6462 with test loss of 1.0771. The second model with the additional layers had an accuracy of 0.7868 with test loss of 0.6969. When comparing the two models, the second model presented as a better model. Adding additional layers did improve the accuracy but after few test images were compared against each of the model, both models performed poorly and one was not better at predicting the class over the other. This could be because parameters need to be changed, like the batch size and the number of epochs. Perhaps the model needs more training before it can predict accurately. 


a. Description about the ICP

--- Using CIFAR-10 dataset for image classification with CNN. Training and evaluating the model.

b. Objective 

--- The main objective of the ICP was to use the CIFAR-10 dataset to compare two different model accuracies and report the findings. Visualizing the loss and accuracy using the history object. Also, check to see if the model is correctly predicting the images or not.  


c. Design/ implementation(include screenshots with explanations)

1. The packages and libraries are loaded to design the model. Random seed variable is created for reproducibility and the dataset cifar10 loaded. After loading the data it s one hot encoded and normalized.  
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/1.JPG)

2. The sequential model is created provided in the use case. Created Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function. Max Pool layer with size 2×2.Dropout layer at 20%.	Flatten layer, and fully connected layer. The model was then compiled and summary extracted.  
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/2.JPG)

3. Fitted the model and test loss and test accuracy was computed. With 25 epochs.
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/3.JPG)

4. Plotted the loss and accuracy. 
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/4.JPG)
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/5.JPG)

5. Finally looking at the predictions.
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/6.JPG)

6. The following images are for adding additional layer as is it stated in the assignment. Everything before that did not change.  
•	Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

•	Dropout layer at 20%.

•	Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

•	Max Pool layer with size 2×2.

•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

•	Dropout layer at 20%.

•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

•	Max Pool layer with size 2×2.

•	Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.

•	Dropout layer at 20%.

•	Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

•	Max Pool layer with size 2×2.

•	Flatten layer.

•	Dropout layer at 20%.

•	Fully connected layer with 1024 units and a rectifier activation function.

•	Dropout layer at 20%.

•	Fully connected layer with 512 units and a rectifier activation function.

•	Dropout layer at 20%.

•	Fully connected output layer with 10 units and a Softmax activation function

![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/7.JPG)

7. Compiled the data using 25 epochs , learning rate set to 0.01, and other parameter shown below in the image.
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/8.JPG)

8. The model is fitted using 25 epochs with validation spilt of 20%.
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/9.JPG)

9. Plotting the data 
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/10.JPG)

10. Predicting the model against the dataset. 
![](https://github.com/irfancheemaa/LAB11/blob/main/screenshots/11.JPG)

d. Video link 

---https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=9d742952-b217-42ff-8bce-ad0b014cabbf


e. Conclusion 

i. What you have learned from the ICP

--- Learned how to create image classification with CNN and figuring out how to check against the model to see how well it is at predicting.  

ii. What the challenge you have faced

--- One of the challenges I faced was how to properly setup the model outlined in the ICP. After trial and error it  was do able to run it. Still don't fully understand the layers but long as I got it to work I was happy. 