# Dataset
The dataset contains images of faces of people in different angles and we have 15 points on the face. There are three points for each eye, two for each eyebrow, one for tip of the nose and 4 for lips. The CSV file has data as (x,y) coordinates on the image. The columns are names left and right for left and right part of the face. The image data is also stored into the CSV file and sized at 94*94pixel.

Here are the 15 keypoints we have in our dataset:
left_eye_center, right_eye_center, left_eye_inner_corner, left_eye_outer_corner, right_eye_inner_corner, right_eye_outer_corner, left_eyebrow_inner_end, left_eyebrow_outer_end, right_eyebrow_inner_end, right_eyebrow_outer_end, nose_tip, mouth_left_corner, mouth_right_corner, mouth_center_top_lip, mouth_center_bottom_lip
In some examples, some of the target keypoint positions are misssing (encoded as missing entries in the csv, i.e., with nothing between two commas).

# Approach 

We have defined a function for plotting the red and yellow keypoints for real and predicted images respectively.

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.31.42%20PM.png)

After that we have defined a function for CNN Model 

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.32.16%20PM.png)

Data is loaded

`train_data = pd.read_csv('training.csv')
test_data = pd.read_csv('test.csv')
IdLookupTable = pd.read_csv('IdLookupTable.csv')`

After that, we have split the test data into images and labels:

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.33.07%20PM.png)

Then we have changed the size of dataset to 96x96 px:

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.33.14%20PM.png)

After that graph is plotted for both accuracy and loss

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.34.53%20PM.png)

Finally, we have plotted key points on the predicted and actual dataset

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.35.23%20PM.png)

# OUTPUT
### Accuracy and Loss Graph

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.35.07%20PM.png)

### Keypoints on predicted and actual data

![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/Increment_2/final/Screenshot%202020-04-27%20at%206.35.40%20PM.png)

## [YouTube Link](https://youtu.be/FbuYg6rtwlc)