



The University of Azad Jammu and Kashmir, Muzaffarabad


Department of Software Engineering

Machine Learning
Lab Instructor: Engr. Zeeshan Rashid
Semester: Fall 2023
Course Code: CS-3105
Session: 2021 – 25

Semester Project

Automatic melanoma Detection using Hybrid feature and Machine Learning model

Submitted By:
Name 	Roll Number
Jamil Malik	2021-SE-08
Aneesa Ehsan	2021-SE-17
Zakariya Aziz	2021-SE-19
Samama	2021-SE-23
Wasia Abid	2021-SE-34













 
                      
Contents
1.	Problem Statement:	3
2.	Abstract:	3
3.	Objective:	3
4.	Proposed Solution to automatic melanoma detection:	3
1. Data Gathering:	3
2. Data Preprocessing:	3
3. Feature Extraction:	4
Texture Feature Extraction:	4
Color Feature Extraction:	4
Shape Feature Extraction:	4
Combining Features:	4
Evaluation:	4
•	Loading the Dataset:	4
•	Splitting the Dataset:	4
•	Model Training:	5
•	Model Testing and Evaluation:	5
•	Displaying Results:	5
5.	Overall Challenges:	5
6.	Potential Impact:	5
7.	Result of the Implementation:	6
Original Image:	6
Segmented mask:	6
Features Extraction:	6
Evaluation Matrix:	7
Confusion Matrix:	8
ROC:	8

 

1.	Problem Statement:
Dermoscopy is a non-invasive imaging technique used for the early detection of skin cancer. However, manual segmentation of lesions in dermoscopic images is a time-consuming and subjective process prone to human error. This can lead to delayed diagnoses and potentially poorer patient outcomes.
2.	Abstract:
Dermoscopy plays a crucial role in early skin cancer detection, but manual lesion segmentation remains time-consuming and prone to human error. This paper proposes a robust and efficient automatic lesion segmentation method using image processing techniques applied to dermoscopic images. The method aims to address challenges like variability in lesion appearance, illumination variations, and the presence of artifacts. Focusing on accuracy, sensitivity, specificity, and computational efficiency, the expected outcome is a system that facilitates faster and more accurate skin cancer diagnosis. This approach has the potential to improve patient outcomes, reduce healthcare costs, and contribute to the development of computer-aided diagnosis systems for dermatologists.
3.	Objective:
Develop a robust and efficient automatic lesion segmentation method using image processing techniques that can effectively extract lesion areas from dermoscopic images, improving the accuracy and consistency of skin cancer diagnosis through machine learning model.
4.	Proposed Solution to automatic melanoma detection:
 
Proposed Solution to Automatic Melanoma Detection
1. Data Gathering:
The first step in building an automatic melanoma detection system is to gather a comprehensive dataset of dermoscopic images. This dataset should include a diverse range of images containing both benign and malignant lesions, annotated with ground truth labels indicating the presence or absence of melanoma. The dataset can be obtained from publicly available sources, dermatology databases, or through collaborations with medical institutions.
2. Data Preprocessing:
Once the dataset is collected, it undergoes preprocessing to enhance the quality and usability of the images for further analysis. This involves several steps:
•	Resizing: Resize the images to a standard size to ensure consistency across the dataset and reduce computational complexity.
•	Color Space Conversion: Convert the images to a suitable color space, such as RGB, LAB, or HSV, to better capture the color characteristics of skin lesions.
•	Noise Reduction: Apply noise reduction techniques such as Gaussian blur or median filtering to remove unwanted noise and artifacts from the images.
•	Contrast Enhancement: Enhance the contrast of the images to improve the visibility of subtle features that may indicate melanoma.
3. Feature Extraction:
Texture Feature Extraction:
•	The extract_texture_features function computes texture features from the input image. It first converts the RGB image to grayscale using cv2.cvtColor(). Then, it converts the grayscale image to unsigned integer type and computes the Gray Level Co-occurrence Matrix (GLCM) using skimage.feature.graycomatrix(). GLCM is a statistical method that describes the texture of an image by capturing the spatial relationship between pixel intensities.
•	After computing the GLCM, the function extracts several texture properties from it using skimage.feature.graycoprops(), such as contrast, dissimilarity, homogeneity, energy, and correlation.
•	These texture features provide information about the texture patterns present in the image.
Color Feature Extraction:
•	The extract_color_features function converts the input RGB image to the Lab color space using rgb2lab() from skimage.color. Lab color space separates color information into three channels: lightness (L), green-red (a), and blue-yellow (b).
•	Then, the function computes the mean and standard deviation for each channel.
•	The mean and standard deviation of Lab color space channels capture information about the color distribution in the image.
Shape Feature Extraction:
•	The extract_shape_features function computes shape features from the input image. It first converts the RGB image to grayscale using cv2.cvtColor().
•	Then, it computes the Shannon entropy of the grayscale image using shannon_entropy() from skimage.measure. Shannon entropy measures the amount of uncertainty or randomness in the pixel intensities of the image, which can be indicative of the complexity of shapes present.
•	Additionally, the function computes the area and perimeter of the largest contour in the image using cv2.findContours() and cv2.contourArea() and cv2.arcLength().
•	These shape features provide information about the complexity and size of objects present in the image.
5.	Combining Features:
•	The extract_features_from_images function combines the texture, color, and shape features extracted from each image into a single feature vector.
•	It iterates over each image in the input list, extracts the features using the respective functions, concatenates them into a single feature vector, and appends it to a list.
•	Finally, it returns an array containing feature vectors for all images.

Evaluation:
•	Loading the Dataset:
o	The code first loads the dataset from the CSV file using pd.read_csv(). This dataset contains features extracted from images along with their corresponding labels (melanoma or non-melanoma).
•	Splitting the Dataset:
o	The dataset is split into features (X) and labels (y) using dataset.drop() and dataset['Label'].
o	Then, it splits the dataset into training and testing sets using train_test_split() from sklearn.model_selection.
o	This step randomly shuffles and divides the dataset into two parts, typically 80% for training and 20% for testing.
•	Model Training:
o	An SVM (Support Vector Machine) classifier is initialized with a linear kernel using SVC(kernel='linear').
o	The classifier is trained on the training data (X_train, y_train) using svm_clf.fit(X_train, y_train).
•	Model Testing and Evaluation:
o	After training, the model makes predictions on the testing set using svm_clf.predict(X_test).
o	Performance metrics such as accuracy, sensitivity, specificity, precision, recall, and AUC (Area Under the ROC Curve) are calculated to evaluate the model's performance.
o	Accuracy is calculated using accuracy_score(y_test, y_pred).
o	Sensitivity, specificity, precision, and recall are calculated using formulas derived from the confusion matrix obtained using confusion_matrix(y_test, y_pred).
o	AUC is calculated using roc_auc_score(y_test, y_scores), where y_scores are the decision function scores of the SVM classifier on the testing set.
•	Displaying Results:
o	The code prints out the calculated metrics such as accuracy, sensitivity, specificity, precision, recall, and AUC.
o	It also displays a DataFrame containing the actual and predicted classes for the testing data.
o	Finally, it creates a heatmap of the confusion matrix using sns.heatmap() from seaborn to visualize the performance of the classifier.
o	Interpreting Results:
o	Accuracy indicates the overall correctness of the model's predictions.
o	Sensitivity and specificity measure the model's ability to correctly identify positive and negative instances, respectively.
o	Precision quantifies the proportion of true positive predictions among all positive predictions.
o	Recall measures the proportion of true positive predictions among all actual positive instances.
o	AUC represents the model's ability to discriminate between positive and negative instances across different thresholds.
o	The confusion matrix provides a detailed breakdown of true positive, false positive, true negative, and false negative predictions, allowing for a deeper understanding of the model's performance.
6.	Overall Challenges:
•	Variability in lesion appearance: Dermoscopic lesions exhibit a wide range of colors, shapes, and textures, making segmentation challenging.
•	Illumination variations: Inconsistent lighting conditions can affect the color distribution in dermoscopic images.
•	Presence of artifacts: Hair, air bubbles, and other artifacts can introduce noise and hinder segmentation accuracy.
7.	Potential Impact:
By improving the accuracy and efficiency of lesion segmentation, this project can contribute to:
•	Earlier detection of skin cancer
•	Improved patient outcomes
•	Reduced healthcare costs associated with delayed diagnoses
•	Increased adoption of Dermoscopy in clinical practice

8.	Result of the Implementation:
Original Image:
 
Segmented mask:
 
Features Extraction:
 
Evaluation Matrix:
 
 
 

Confusion Matrix:
 
ROC:
 





