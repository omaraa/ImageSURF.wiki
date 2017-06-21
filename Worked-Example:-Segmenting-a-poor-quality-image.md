The following differential interference contrast image was acquired with a low quality 8 bit greyscale camera. Because of the brightness range, there is no single threshold value which can segment the neurons from the background, making this a good test for the ImageSURF method.

[image 1]

##Step 1: Prepare input images
Three sets of images are used as the training input for ImageSURF: the raw images, RGB images for visualisation and RGB images with class annotations. Each set of images must be stored in a separate directory.

The **raw image** set contains the un-modified images with the maximum amount of information. e.g., multi-channel 12-bit greyscale images from a confocal image acquisition system.

The **RGB image set for visualisation** is a view of the raw image set that has been brightness/contrast scaled and pseudo-coloured such that a human rater can interpret it.

The **RGB image set with class annotations** is the RGB image set with class annotations as distinctly coloured pixels.

ImageSURF reads the annotated and un-annotated RGB image sets and interprets differing pixels as class annotations. Each distinct colour is assigned a class index based on the hexadecimal RGB value in descending order. e.g., given two colours, red #FF0000 and blue #0000FF, red will be assigned index 0 and blue will be assigned index 1 because #FF0000 > #0000FF.


To allow colour annotation and ImageSURF training, the image is first copied and converted to RGB 8 bit. All operations should be performed using a lossless format such as TIFF, since for example JPEG compression can introduce errors.

[image 2]

The image is then annotated using the Pencil tool in Photoshop, using red for the cells and their processes, and blue for the background. (These colours must be consistent, with exactly the same RGB values throughout, otherwise they will be interpreted as representing as many classes as there are distinct colours used.)

[image 3] [image 4]

The Pencil tool is used because it either colours pixels or it doesn’t – i.e. there is no smoothing or anti-aliasing at the edge of the lines drawn. This ensures that the image is marked using only pixels of the exact colour chosen, without blended pixels which would be interpreted as different colours.