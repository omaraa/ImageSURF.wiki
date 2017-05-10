ImageSURF (Image Segmentation Using Random Forests) is an ImageJ plugin and Java API for pixel-based image segmentation that uses an optimised implementation of the Random Forests machine learning algorithm and a set of selected image features.

# Installation
ImageSURF can be installed by adding [http://sites.imagej.net/ImageSURF/ ](http://sites.imagej.net/ImageSURF/ ) to your ImageJ2/FIJI update sites list. For information about using update sites see [http://imagej.net/Following_an_update_site](http://imagej.net/Following_an_update_site).

# Usage
ImageSURF adds a Segmentation >> ImageSURF folder of commands to the ImageJ plugins menu. The included commands are:

* About ImageSURF
* Advanced
  * ImageSURF Classifier Settings
  * Preview Image Features
  * Select Image Features
* Apply ImageSURF Classifier
* Batch Apply ImageSURF Classifier
* Train ImageSURF Classifier

## About ImageSURF
Displays text briefly describing ImageSURF and the location of the GitHub repository and wiki.

## Advanced >> ImageSURF Classifier Settings
Displays a dialogue of ImageSURF classifier Settings.

### Number of trees
The number of random trees to build for the classifier. More trees will result in a more robust classifier, but require more computing time to build.

### Maximum tree depth
The maximum depth of random trees in the classifier. Deeper trees can capture more subtle information, but are more likely to over-fit to the training input.

### Feature choices per branch
The number of randomly selected features to consider at each decision branch, less features results in a more random (and likely more robust) imagesurf.classifier, but more features results in a more concise tree. If zero is selected the number of features will be calculated as log2(numFeatures - 1) + 1.

### Bag size (%)
The bag size (number of examples) to use as training input to each random tree in the classifier. Smaller bag sizes reduce the likelihood of over-fitting to the training set, but may also reduce the classifier accuracy.

### Training examples to consider (%)
The number of training examples to consider. If less than 100%, example pixels are selected randomly with replacement. Reducing the number of training examples will reduce computation time, and may be necessary to prevent 'out-of-memory errors' with large densely annotated training images sets.

### Maximum features
The maximum number of features to use in the ImageSURF classifier. If the selected value is less than the maximum number of features, a imagesurf.classifier will be trained with all selected features, the importance of each feature calculated and only the most important features used to re-train the classifier. Less features will result in less computation to calculate the features when applying the ImageSURF classifier, but too few features may result in unsatisfactory classification accuracy. If 0 is selected, all features will be used.

### Random seed
A random seed to ensure repeatability when training ImageSURF classifiers. A seed will be randomly created if none is entered.