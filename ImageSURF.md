ImageSURF (Image Segmentation Using Random Forests) is an ImageJ plugin and Java API for pixel-based image segmentation that uses an optimised implementation of the Random Forests machine learning algorithm and a set of selected image features.

# General description and workflow

## What _is_ ImageSURF?

ImageSURF is a machine-learning based pixel segmentation plugin for ImageJ2 and FIJI, designed to replace thresholding and similar approaches for image segmentation. It takes greyscale or colour images, and on the basis of annotations (colours painted on example images by the user) is able to derive rules for classifying image pixels into distinct classes using a set of features describing the pixels and their surroundings. In this context “features” means numerical values calculated from the brightness of each pixel and its neighbours, across circular areas of user-selectable sizes. This approach allows consistent segmentation of microscopic and other images where the brightness and feature intensity may vary across the extent of the image, and is far more sensitive to context and image texture than thresholding-based methods.

## Training an ImageSURF classifier

The intended workflow for ImageSURF is that the images for an experiment be acquired under consistent conditions (e.g. tissue stained using identical procedures and imaged on the same microscope with matching settings), although some variation can be tolerated by the software. The user then selects images (or cropped sections of images, preferably randomly) across all experimental conditions, as representative training images for the first stage of the process. The user then copies the training images and annotates the copies as ‘signal’ and ‘background’ using two distinct colours (e.g. red and blue, but any distinct colours can be used) using bitmap editing software such as Photoshop or GIMP to paint parts of the images. For multiple pixel classes, each class must be annotated using a distinct colour. When marking images, the pixels for a given class must all be exactly the same colour, so a painting tool with “soft” edges (e.g. the Photoshop brush tool) is not suitable for annotating images. Instead a drawing tool such as the pencil tool in Photoshop, which has no softening or smoothing at the edges, must be used (fig 1).

An ImageSURF classifier is then trained by selecting the training parameters and a set of pixel features to use. ImageSURF acquires its training input from separate folders containing the training images and their corresponding annotated images. It then applies image filters to the training images to derive the pixel features for annotated areas, and identifies which features are most reliable for telling the classes apart. ImageSURF then creates a “forest” of randomly generated decision trees, which “vote” on the classification of each pixel. This “random forest” classifier can then be used to segment the training images for the user to check the classification. If parts of some images are incorrectly segmented, the annotated images can be updated with additional annotations to provide more examples, and the classifier re-trained using the same process.

## Using a trained classifier

Once the representative training set is accurately segmented, the classifier can be saved and batch-applied to segment any number of images acquired under similar circumstances, either manually or in an ImageJ macro workflow, similarly to thresholding (e.g. prior to particle analysis or watershedding, or to generate a region of interest for further analysis). Classifiers can also be shared with colleagues or as supplemental data to allow others to perform segmentations by the same criteria, or applied to existing image sets for re-analysis.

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
Displays a dialogue of ImageSURF classifier Settings. These setting are used when the classifier is trained using the Train ImageSURF Classifier command.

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
Applies a previously trained ImageSURF classifier to the currently active image.

### ImageSURF classifier
An ImageSURF classifier file created using the Train ImageSURF Classifier command.

## Batch Apply ImageSURF Classifier
Applies a previously trained ImageSURF classifier to images in the specified folder. Images can be filtered using a simple pattern.

### ImageSURF Classifier
An ImageSURF classifier file created using the Train ImageSURF Classifier command.

### Input images folder
Folder of images to segment. ImageSURF will attempt to segment all images in this folder, unless a file name pattern is set.

### Input image file names contain
A pattern string to limit the input files. ONLY files that contain this exact, case-sensitive, string will be segmented. e.g., ".tif" will exclude all files that do not "contain ".tif" in the file name.

### Segmented image output path
Folder to save image segmentation output to. Segmentation output images are saved with the same name as input images. Any files with matching names WILL BE OVER-WRITTEN.

## Train ImageSURF Classifier
Train an ImageSURF classifier using settings from the Advanced >> ImageSurf Classifier Settings command and filters from  the Advanced >> Select ImageSURF Filters command. If classifier training is performed using a macro, settings should be set in these two commands first during macro recording to ensure consistent settings when the macro is run.

### Training images path
Folder of images to use as training input. Images must be single-plane greyscale images with the same bit-depth.

### Annotated training images path
Folder of annotated images to use as training input. These images should be a copy of the training images with identical names, converted to an RGB format with signal and background pixels annotated in the colors selected below. 

### Input file names contain
A pattern string to limit the input image and label files. ONLY files that contain this exact, case-sensitive, string will be used as training input. e.g., ".tif" will exclude all files that do not contain ".tif" in the file name.

### Signal pixel annotation color
Pixels in the annotation files with this color will be used as signal examples. Signal pixels may be annotated with any 24-bit RGB color, but ONLY PIXELS WITH THE SELECTED COLOR WILL BE USED AS SIGNAL EXAMPLES.

### Background pixel annotation color
Pixels in the annotation files with this color will be used as background examples. Background pixels may be annotated with any 24-bit RGB color, but ONLY PIXELS WITH THE SELECTED COLOR WILL BE USED AS BACKGROUND EXAMPLES.

### Save calculated features
If checked, calculated images features will be saved as a ".features" file under imagesurf-data in the input images directory. Saving image features can drastically reduce the time required to re-train and re-segment image but may use large amounts of disk space.

### Classifier output path
Where the classifier will be saved. A ".imagesurf" file extension is recommended.

### After training
What to do after classifier has been trained and saved:
#### Do nothing
Do  nothing.
#### Segment training images and display as stacks
Display the training images and segmented images as two separate image stacks. Stacks will be sized to the largest dimensions of the training images.
#### Segment training images and save
Segment the training images and save the output. Output will be saved to an imagesurf-data/segmented folder in the input images folder.

# Usage