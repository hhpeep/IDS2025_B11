# Image motion prediction model - B11
# Hans Harald Peep, Uku Lainemäe

This project concerns using a machine learning model to correctly predict the emotions on human faces. The emotions we chose to predict were anger, sadness, happiness, fear and surprise. Our goal was to train a model that could accurately predict the emotions at least 85% of the time and to have the model predict emotions from a live video feed. We managed to complete both goals.

This repository contains the .ipynb file that has all of the code that we used and our final model that is named best_model_fitted.keras. The project.ipynb file contains additional descriptions of the methods we used and their usage.

To replicate our results you would need to find a dataset that contains images of faces displaying emotions that have their corresponding tags. Then remove the images that don't fit and convert every image to the same format(In our case 48x48 pixel images that are grayscale). Then the light values of the pixels need to be normalized so that they are between 0-1, and the image data needs to be put in a numpy array. Balancing the dataset is also important because in our datasets there were more than twice as many images of happy faces than there were of surprised ones. Finally you would just need to fit the model.

The .ipynb file should be opened using Jupyter Notebook for the webcam to work, but everything up to that can also be run on Google Colaboratory.

The Kaggle datasets used for this project:
https://www.kaggle.com/datasets/ananthu017/emotion-detection-fer
https://www.kaggle.com/datasets/samithsachidanandan/human-face-emotions/data

The model we ended up using was autoKeras, which we found on github:
https://github.com/keras-team/keras-tuner.git

