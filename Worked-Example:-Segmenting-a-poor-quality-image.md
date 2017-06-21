The following differential interference contrast image was acquired with a low quality 8 bit greyscale camera. Because of the brightness range, there is no single threshold value which can segment the neurons from the background, making this a good test for the ImageSURF method.

[image 1]

To allow colour annotation and ImageSURF training, the image is first copied and converted to RGB 8 bit. All operations should be performed using a lossless format such as TIFF, since for example JPEG compression can introduce errors.

[image 2]

The image is then annotated using the Pencil tool in Photoshop, using red for the cells and their processes, and blue for the background. (These colours must be consistent, with exactly the same RGB values throughout, otherwise they will be interpreted as representing as many classes as there are distinct colours used.) This step may be performed in any other bitmap image software such as GIMP or in ImageJ using the pencil tool.

