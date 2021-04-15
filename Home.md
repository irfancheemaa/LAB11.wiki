Welcome to the LAB11 wiki!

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


d. Video link 


e. Conclusion 

i. What you have learned from the ICP

--- Learned how to create image classification with CNN and figuring out how to check against the model to see how well it is at predicting.  

ii. What the challenge you have faced

--- One of the challenges I faced was how to properly setup the model outlined in the ICP. After trial and error it  was do able to run it. Still don't fully understand the layers but long as I got it to work I was happy. 