# Sketch Based Semantic Recognition and Image Retrieval
This repository stores the code for the "Sketch Based Semantic Recognition and Image Retrieval" project.

## Project Description
In this project, we created elements of a feature extraction pipeline for an image-based search system. The project can be divided into two key areas: the image classification phase, and the orientation detection phase. In the image classification phase, a lightweight CNN model, SketchNet, was trained on Google’s Quick, Draw! dataset to classify sketches into one of 345 categories. The orientation detection phase saw the creation of a hand drawn labeled dataset, and the training of an orientation model to identify a sketch’s head orientation. The orientation model was trained on synthetic data obtained from passing real photos through different image transformations, as well as the hand drawn sketch dataset produced for this part of the project. On the other hand, the SketchNet model was compared against state-of-the-art image classification models in terms of performance, and it performs on par and slightly better than two of the three models we compared with. An important limitation of the project was that it is hard to find labeled sketch drawing data, which is why we opted to develop our own custom dataset for the orientation detection phase. Nevertheless, we found that the project results were significant for both phases, considering the limited training time and resources, compared to bench-line models.

## Files of Note
### Classification
- The jupyter notebook used to train the final version of SketchNet can be found at `Computer Vision Sketch Detection-v2.1.ipynb`
- The code for analysis against other models ...
### Orientation Detection
- The custom hand-drawn dataset created for the project can be found in the folder `Custom Dataset`
- The code used to train sketch detection model ....

## Custom Dataset
For this project we worked on a small dataset found [here](https://drive.google.com/drive/folders/10goFYlInOCv6b6dc5enYZzVPtDF9rI6u?usp=sharing). The CMSC 672 pitched in during the live demo and that data has been properly cropped and labeled. Images vary in size but all are squares meant to be resized to the input size of the neural net. In the case that the input size isn't square create white borders and paste the image into the center. Image names are the labels themselves. They take the following format:

\[pan]\[subject]\[id].jpg


pan - a number ranging from -90 to +90 in 15 degree intervals indicating the horizontal tilt of the subject featured. Center is represented as +0

subject - the subject depicted in the image. These are meant to align with the classifications used by "Quick, Draw!" but have not been verified. 

id - a semi-random number to differentiate entries. IDs starting with 0 were drawn by Padina, IDs starting with 1 were drawn by Tyler and IDs starting with 3 were drawn by the class.
