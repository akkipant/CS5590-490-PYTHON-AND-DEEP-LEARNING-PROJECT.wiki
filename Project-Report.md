# Dataset Description
The dataset contains images of faces of people from different angles and we have 15 points on the face. There are three points for each eye, two for each eyebrow, one for the tip of the nose and 4 for lips. The CSV file has data as (x,y) coordinates on the image. The columns are names left and right for the left and right parts of the face. The image data is also stored in the CSV file and sized at 94*94pixel.

Here are the 15 keypoints we have in our dataset: left_eye_center, right_eye_center, left_eye_inner_corner, left_eye_outer_corner, right_eye_inner_corner, right_eye_outer_corner, left_eyebrow_inner_end, left_eyebrow_outer_end, right_eyebrow_inner_end, right_eyebrow_outer_end, nose_tip, mouth_left_corner, mouth_right_corner, mouth_center_top_lip, mouth_center_bottom_lip In some examples, some of the target keypoint positions are misssing (encoded as missing entries in the csv, i.e., with nothing between two commas).

# Model Definition 
![Model Architecture ](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/modelArch.png?raw=true)

Model definition having 12Convolution layers and 3Fully Connected layers.
* Every convolution layer has a max-pooling with a ReLU activation.
* One Flatten layer to convert 2D into a vector.
* 2 Dense layers to change the dimension of the vectors.

# Plot Keypoints on images
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/plotKeypoints.png?raw=true)

# Load Data
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/splitData.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/loadData.png?raw=true)

# Augmentation by Shifting
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augShift.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augShiftOut.png?raw=true)

# Augmentation by Flip(Horizontal)
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augFlip.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augFlipOut.png?raw=true)

# Augmentation by Rotate
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augRotate.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augRotateOut.png?raw=true)

# Augmentation by Noise
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augNoise.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/augNoiseOut.png?raw=true)

# Training the Model
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/trainModel.png?raw=true)

* Taking 75epochs to train the model.
* With the batchSize of 128.
* Taking loss function as MeanSquareError.
* Defining a checkpoint so that model is saved for every time the model gives better MeanAbsoluteError value.
* Using MeanAbsoluteError because we have to compute an x, y value for every key point and it will give the absolute error between the predicted vs real values.

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/trainModelOut.png?raw=true)

# Plot History
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/plotHistory.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/plotHistoryOut.png?raw=true)

# Prediction on Validation Dataset
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictVal.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictValOut.png?raw=true)

# Prediction on Test Dataset
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictTest.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictTestOut.png?raw=true)

# Prediction on Custom Data
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictTest.png?raw=true)

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictAshish.png?raw=true)![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictDhairya.png?raw=true)![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictShufeng.png?raw=true)![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_3_Final/predictTanvi.png?raw=true)