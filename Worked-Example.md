**The images from this example can be found in the examples/nomarski folder in the ImageSURF source. The raw images are 8-bit and therefore are used as both the raw and un-annotated image sets.**

The following differential interference contrast image was acquired with a low quality 8 bit greyscale camera. Because of the brightness range, there is no single threshold value which can segment the neurons from the background, making this a good test for the ImageSURF method.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/raw-unannotated/Nomarski-7DIV.png]]

To allow colour annotation and ImageSURF training, the image is first converted to RGB 8 bit. All operations should be performed using a lossless format such as TIFF, since for example JPEG compression can introduce errors.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/2.%20Conversion.png]]

The image is then annotated using the Pencil tool in Photoshop, using red for the cells and their processes, and blue for the background. (These colours must be consistent, with exactly the same RGB values throughout, otherwise they will be interpreted as representing as many classes as there are distinct colours used.)

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/annotated-1/Nomarski-7DIV.png]]

The Pencil tool is used because it either colours pixels or it doesn’t – i.e. there is no smoothing or anti-aliasing at the edge of the lines drawn. This ensures that the image is marked using only pixels of the exact colour chosen, without blended pixels which would be interpreted as different colours.

Like this:
[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/4.%20Hard%20pixels.png]]

But **not** like this:
[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/5.%20Blended%20pixels.png]]

This annotated image is saved with the same file name, but in a different folder to the original image. Both originals and annotated images are needed for the training process, and must have corresponding file names in two different folders (i.e. the file list for the “originals” folder should be the same as that of the “annotations” folder).

## Training a classifier
To set up an ImageSURF classifier, the menu items under Plugins > Segmentation > ImageSURF are selected in order.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/6.%20Submenu.png]]

**1. ImageSURF Classifier Settings** allows the algorithm itself to be tuned to optimise its performance and efficiency. These settings can be adjusted by users familiar with the algorithm’s principle; some troubleshooting suggestions are provided in the documentation to assist with these adjustments. For initial use, it’s best to leave these at their default values.

**2. Select ImageSURF Features** controls which features ImageSURF will calculate for each pixel, in order to make decisions about it. The size range of “interesting” features is specified in pixels, for which each of the selected features will be calculated. These calculations are made for every pixel in the image, at every size listed, so calculating ten features at four different sizes (radii) – i.e. 40 calculations per pixel – for a 1000 x 1000 image, would end up requiring 40 million calculations. Thisican take time, and has to be done for each image segmented using the classifier. This means that once the classifier is trained it might take several hours to segment a full image set. Obviously it’s best to use only necessary features, and in fact ImageSURF optimises this, but the more features chosen the slower the training process will be. If it is necessary to go back and re-train after altering the annotations, the same calculations will be re-used so that process is quicker.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/7.%20Select%20features.png]]

For this example most of the available features, with a size range from 3 to 17 pixels, are used. The radii within that range are chosen by ImageSURF as the most efficient to calculate.

**3. Train ImageSURF Classifier** combines all the elements assembled so far. The folders where the training images and the annotated versions of those images are selected via dialogs, and a filter for image file names can be specified; subfolders are ignored. A file name and location for saving the classifier itself is also specified. This classifier file is the output of the training process, and is necessary for applying the same segmentation to other images. At the end of the training process the plugin can just save the classifier, or it can use it to segment the training images to allow the results to be checked. If parts of the segmentation are incorrect, more annotations can be added around problematic areas, and the classifier re-trained. This process continues until the output looks correct.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/8.%20Train%20classifier.png]]

The training process for the example image yields the following segmentation:

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/raw-unannotated/Nomarski-7DIV.png]]
[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/output-1/Nomarski-7DIV.png]]

Thresholding the same image is completely unable to separate the area covered by cells from the background, because the brightness values overlap so much. For example in the following thresholded image, only the dark parts of the cell bodies are selected, with none of the light parts, grossly underestimating the area covered by cells. In addition a large number of background pixels are selected.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/9a.%20Nomarski-7DIV_thresholded.png]]

**4a/b (Batch) Apply ImageSURF Classifier** uses the classifier file from step 3 to segment either the current open image, or a group of image files in a folder. In this case the trained classifier was applied to a different image not used for training. The classifier successfully identified neurons from background, despite having been trained on only a single example.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/raw-unannotated/Nomarski-14DIV.png]]
[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/output-1/Nomarski-14DIV.png]]

Some spots of background are identified as cellular, at the image edges. The appropriate follow up is to add this image to the training set and make sure the edges are annotated as background, so that the classifier can successfully handle them. The training set should include a wide range of examples so that the classifier copes with the full range of imaging conditions in the data set.

## Retraining the classifier
The second image is then annotated to show background at the edges, as follows (note that annotations near borders between cells and background are particularly helpful):

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/annotated-2/Nomarski-14DIV.png]]

Once trained with both examples, the classifier handles this image more correctly, excluding the background spots while still selecting the fine processes of the neurons.

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/output-2/Nomarski-14DIV.png]]

Its performance on the first image is unaffected, or slightly improved:

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/output-2/Nomarski-7DIV.png]]

If desired the annotations could be updated again to deal with problematic spots and the classifier retrained – very quickly, if the user specifies that the image calculations are saved. Once satisfied, the trained classifier can be applied to as many images as needed, so long as they are acquired similarly.
The performance of the second classifier can be compared to the original images by colouring them using the segmentation:

[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/15.%20Nomarski-14DIV-segment-overlay.png]]
[[https://github.com/omaraa/ImageSURF/blob/master/examples/nomarski/wiki-images/16.%20Nomarski-7DIV-segment-overlay.png]]