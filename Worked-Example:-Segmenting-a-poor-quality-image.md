The following differential interference contrast image was acquired with a low quality 8 bit greyscale camera. Because of the brightness range, there is no single threshold value which can segment the neurons from the background, making this a good test for the ImageSURF method.

[image 1]

To allow colour annotation and ImageSURF training, the image is first converted to RGB 8 bit. All operations should be performed using a lossless format such as TIFF, since for example JPEG compression can introduce errors.

[image 2]

The image is then annotated using the Pencil tool in Photoshop, using red for the cells and their processes, and blue for the background. (These colours must be consistent, with exactly the same RGB values throughout, otherwise they will be interpreted as representing as many classes as there are distinct colours used.)

[image 3] [image 4]

The Pencil tool is used because it either colours pixels or it doesn’t – i.e. there is no smoothing or anti-aliasing at the edge of the lines drawn. This ensures that the image is marked using only pixels of the exact colour chosen, without blended pixels which would be interpreted as different colours.

Like this:
[image 5]

But **not** like this:
[image 6]

This annotated image is saved with the same file name, but in a different folder to the original image. Both originals and annotated images are needed for the training process, and must have corresponding file names in two different folders (i.e. the file list for the “originals” folder should be the same as that of the “annotations” folder).