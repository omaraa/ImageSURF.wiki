# Overview

ImageSURF is a machine-learning based pixel segmentation plugin for ImageJ2/ FIJI, designed to replace thresholding and similar approaches for image segmentation. It takes greyscale or colour images, and on the basis of annotations (colours painted on example images by the user) is able to derive rules for classifying image pixels into distinct classes using a set of features describing the pixels and their surroundings. In this context “features” means numerical values calculated from the brightness of each pixel and its neighbours, across circular areas of user-selectable sizes. This approach allows for consistent segmentation of microscopic and other images where the brightness and feature intensity may vary across the extent of the image, and is far more sensitive to context and image texture than thresholding-based methods.

# Installation
ImageSURF can be installed by adding [http://sites.imagej.net/ImageSURF/ ](http://sites.imagej.net/ImageSURF/ ) to your ImageJ2/FIJI update sites list. For information about using update sites see [http://imagej.net/Following_an_update_site](http://imagej.net/Following_an_update_site).

# Workflow
The recommended workflow for ImageSURF is an iterative process of annotation and verification to train ImageSURF classifiers that can then be applied to large sets of images.

[Figure 9] 
ImageSURF pixel classifier training workflow. A representative set of images are selected and cropped from the full image set and sparsely annotated using a bitmap image software package. The images and annotations are used as the input to train an ImageSURF classifier which is them applied back to the input sub-images. The accuracy of the image segmentations is manually verified and the annotation training and verification processes repeated until the sub-image segmentation is accurate. Once the trained classifier has been verified as accurate, it can be applied to any image set of which the training set is representative.

## Step 1: Create the training examples

Three sets of images are used as the training input for ImageSURF: the raw images, RGB images for visualisation and RGB images with class annotations. Each set of images must be stored in a separate directory.

The raw image set contains a representative set of un-modified images with the maximum amount of information. e.g., multi-channel 12-bit greyscale images from a confocal image acquisition system. Ideally these images are acquired under consistent conditions (e.g. tissue stained using identical procedures and imaged on the same microscope with matching settings), although ImageSURF can be robust to variation give appropriate training examples. These images (or cropped sections of images, preferably randomly) should capture the variation in objects of interest across all experimental conditions.

The RGB image set for visualisation is a view of the raw image set that has been brightness/contrast scaled and pseudo-coloured such that a human rater can interpret it.

The RGB image set with class annotations is the RGB image set with class annotations as distinctly coloured pixels. Annotations are added using bitmap editing software such as Photoshop or GIMP or using the pencil tool in ImageJ.

ImageSURF reads the annotated and un-annotated RGB image sets and interprets differing pixels as class annotations. Each distinct colour is assigned a class index based on the hexadecimal RGB value in descending order. e.g., given two colours, red #FF0000 and blue #0000FF, red will be assigned index 0 and blue will be assigned index 1 because #FF0000 > #0000FF.

## Step 2: Train the ImageSURF classifier
An ImageSURF classifier is then trained by selecting the training parameters and a set of pixel features to use. ImageSURF reads the training input created as described in Step 1. It then applies image filters to the training images to derive the pixel features for annotated areas, and identifies which features are most reliable for telling the classes apart. ImageSURF then creates a “forest” of randomly generated decision trees, which “vote” on the classification of each pixel to segment an image. 

## Step 3: Verify the ImageSURF classifier
This “random forest” classifier is then be used to segment the training images for the user to check the accuracy of classification. ImageSURF provides options to display the segmented training set as a pair of input and output stacks, or as a folder of segmentation images.

## Step 4: Update training set and re-train classifier (if necessary)
If parts of some images are incorrectly segmented, the annotated images can be updated with additional annotations to provide more examples, and the classifier re-trained using the same process.

## Step 5: Use the trained ImageSURF classifier
Once the representative training set is accurately segmented, the classifier is be saved and batch-applied to segment any number of images acquired under similar circumstances, either manually or in an ImageJ macro workflow, similarly to thresholding (e.g. prior to particle analysis or watershedding, or to generate a region of interest for further analysis). Classifiers can also be shared with colleagues or as supplemental data to allow others to perform segmentations by the same criteria, or applied to existing image sets for re-analysis.

# Support
For support using or extending ImageSURF please use the GitHub issues page [https://github.com/omaraa/ImageSURF/issues](https://github.com/omaraa/ImageSURF/issue) or email Aidan O'Mara at [omaraa@utas.edu.au](mailto:omaraa@utas.edu.au).