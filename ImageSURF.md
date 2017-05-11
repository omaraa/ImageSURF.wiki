ImageSURF (Image Segmentation Using Random Forests) is an ImageJ plugin and Java API for pixel-based image segmentation that uses an optimised implementation of the Random Forests machine learning algorithm and a set of selected image features.

# Installation
ImageSURF can be installed by adding [http://sites.imagej.net/ImageSURF/ ](http://sites.imagej.net/ImageSURF/ ) to your ImageJ2/FIJI update sites list. For information about using update sites see [http://imagej.net/Following_an_update_site](http://imagej.net/Following_an_update_site).

# Commands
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

## Advanced >> Preview Image Features
Calculate all selected image features for the currently active image and display them as a new image stack.

## Advanced >> Select Image Features

### Identity
The original unfiltered image.

### Mean
The mean pixel value in the near neighborhood of the target pixel.

### Minimum
The minimum pixel value in the near neighborhood of the target pixel.

### Maximum
The maximum pixel value in the near neighborhood of the target pixel.

### Median
The median pixel value in the near neighborhood of the target pixel. WARNING: The median filter is computationally expensive and may substantially increase the processing time, especially when calculated with a large radius.

### Standard deviation
The standard deviation of pixel values in the near neighborhood of the target pixel.

### Range
The difference between the maximum and minimum pixel values in the near neighborhood of the target pixel.

### Gaussian
Applies Gaussian smoothing to the image.

### Difference of Gaussians (Edge detection)
Difference of two Gaussian filters with different sigma.

### Difference from mean
Difference between the target pixel value and the mean pixel value in the near neighborhood of the target pixel.

### Difference from min
Difference between the target pixel value and the minimum pixel value in the near neighborhood of the target pixel.

### Difference from maximum
Difference between the target pixel value and the maximum pixel value in the near neighborhood of the target pixel.

### Difference from median
Difference between the target pixel value and the median pixel value in the near neighborhood of the target pixel. WARNING: The median filter is computationally expensive and may substantially increase the processing time, especially when calculated with a large radius.

### Difference from Gaussian
Difference between the target pixel value and the Gaussian filtered pixel value in the near neighborhood of the target pixel.

### Locally scaled intensity
Scales the target pixel value to the range of the maximum and minimum pixel values in the near neighborhood of the target pixel.

### Entropy
Entropy of the histogram of pixel values in the near neighborhood of the target pixel.

### Difference of Entropy
Difference of two Entropy filters with different radii.

### Minimum filter radius
The minimum radius (in pixels) to be considered for feature calculation.

### Maximum filter radius
The maximum radius (in pixels) to be considered for feature calculation. WARNING: Some large radius feature calculations may require substantial computing time.

### Selected filter radii
The filter radii selected using the minimum and maximum sliders above.

## Apply ImageSURF Classifier
### ImageSURF classifier
The ImageSURF classifier file created using the Train ImageSURF Classifier command.

## Batch Apply ImageSURF Classifier
###ImageSURF Classifier File

## Train ImageSURF Classifier