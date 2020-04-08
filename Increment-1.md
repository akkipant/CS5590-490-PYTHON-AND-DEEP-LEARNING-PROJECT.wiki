# Introduction
Kaggle Link: [https://www.kaggle.com/c/facial-keypoints-detection](https://www.kaggle.com/c/facial-keypoints-detection)

The objective of this task is to predict keypoint positions on face images. This can be used as a building block in several applications, such as:
* tracking faces in images and video
* analyzing facial expressions
* detecting dysmorphic facial signs for medical diagnosis
* biometrics / face recognition
Detecting facial keypoints is a very challenging problem.  Facial features vary greatly from one individual to another, and even for a single individual, there is a large amount of variation due to 3D pose, size, position, viewing angle, and illumination conditions.

# Dataset

The dataset contains images of faces of people in different angles and we have 15 points on the face. There are three points for each eye, two for each eyebrow, one for tip of the nose and 4 for lips. The CSV file has data as (x,y) coordinates on the image. The columns are names left and right for left and right part of the face.
The image data us also stored into the CSV file and sized at 94*94pixel.
### Here are the 15 keypoints we have in our dataset: 
left_eye_center, right_eye_center, left_eye_inner_corner, left_eye_outer_corner, right_eye_inner_corner, right_eye_outer_corner, left_eyebrow_inner_end, left_eyebrow_outer_end, right_eyebrow_inner_end, right_eyebrow_outer_end, nose_tip, mouth_left_corner, mouth_right_corner, mouth_center_top_lip, mouth_center_bottom_lip
<br>
In some examples, some of the target keypoint positions are misssing (encoded as missing entries in the csv, i.e., with nothing between two commas).

# Approach

First we have loaded the data set CSV file as pandas data frame. 
As the dataset contains null values, currently we are removing those images from the loaded data. 
<pre> def null_remove(train_data):
    # check null values
    print('\nCount the null value in the train data: ')
    print(train_data.isnull().any().describe())

    # drop the na value
    train_data = train_data.dropna()
    print('\nAfter dropping the null value, Count the null value in the train data: ')
    print(train_data.isnull().any().describe())

    print('\nCount the null value in the test data: ')
    print(test_data.isnull().any().describe())
    print('\nCount the null value in the ID Lookup Table: ')
    print(IdLookupTable.isnull().any().describe())
    return train_data </pre>

After that we have explored the data by printing shape of test and train data

<pre>
print('The shape of train data : ', train_data.shape)
print('The shape of test data : ', test_data.shape)

print(train_data.head())
print(train_data.columns.values)
</pre>

Then we have split the data into two parts: keypoints and image pixels
<pre>
# Split the train data into train_images and train_keyPoints
train_images = train_data['Image']
train_labels = train_data.drop(['Image'], axis=1)

# explore the train_images and train_keyPoints
number_of_pixels = len(train_images[0].split(' '))
print('Number of pixels in each image: ', number_of_pixels)
height = width = int(number_of_pixels ** (1 / 2.0))
</pre>

Then we have reshaped the image to height = 96px width = 96px and than scaled the data

<pre>
print(train_images.shape)
print(train_images.head())
train_images = train_images.apply(lambda pixel: np.fromstring(pixel, sep=' ').reshape((height, width)))

# scale data
train_images /= 255.0
print(train_images.head())
</pre>

In end we have plotted the first image and its facial points
<pre>
plt.imshow(train_images[0], cmap='gray')
plt.show()


# plot the first image with Facial Keypoints
show_facial_keypoints(train_images, train_labels, 0)
plt.show()
</pre>

# OUTPUT

### Dataset Stats 1
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/datasetStats_1.png)

### Dataset Stats 2
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/datasetStats_2.png)

### Final Output
![](https://github.com/akkipant/CS5590-490-PYTHON-AND-DEEP-LEARNING-PROJECT/blob/master/Documentation/initialSetup_output.png)