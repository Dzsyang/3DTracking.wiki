## Apply Filters to Original Data

1. Using [`utilies/filter.py`](https://github.com/Dzsyang/3DTracking/blob/dev/nzy/utilities/filter.py) to filter the image (also convert to uint8/ubyte image) and save as `.tiff` file.

> The rules for naming the files:
>
> Note Cellpose expects the labelled masks (0=no mask, 1,2…=masks) in a separate file, e.g:
> ```
> wells_000.tif
> wells_000_masks.tif
> ```
> You can use a different ending from _masks with the --mask_filter option, e.g. --mask_filter _masks_2022.
> Also, you can train a model using the labels from the GUI (_seg.npy) by using the following option --mask_filter _seg.npy.
> If you use the –img_filter option (--img_filter _img in this case):
> ```
> wells_000_img.tif
> wells_000_masks.tif
> ```
> more info in https://cellpose.readthedocs.io/en/latest/train.html


## Creating Labels by Annotating Images

To train a cell detection/segmentation model you will need some ground-truth annotations: for every raw training image there has to be a corresponding label image where all pixels of a cell region are labeled with a distinct integer (and background pixels are labeled with 0).
To create such annotations in 2D, there are several options, among them being [Fiji](http://fiji.sc/), [Labkit](https://imagej.net/Labkit), or [QuPath](https://qupath.github.io). In 3D, there are fewer options: [Labkit](https://github.com/maarzt/imglib2-labkit) and [Paintera](https://github.com/saalfeldlab/paintera) (the latter being very sophisticated but having a steeper learning curve).

Although each of these provide decent annotation tools, we currently recommend using Labkit (for 2D or 3D images) or QuPath (for 2D):

### Annotating with LabKit (2D or 3D)

1. Install [Fiji](https://fiji.sc) and the [Labkit](https://imagej.net/Labkit) plugin
  - if it's slow, try [motrix](https://motrix.app/download) or [mirror download link](https://imagej.net/software/fiji/downloads)
  - u can also ask me(nzy) for it...
2. Open the (2D or 3D) image and start Labkit via `Plugins > Labkit > Open Current Image With Labkit`
3. Successively add a new label and annotate a single cell instance with the brush tool until *all* cells are labeled.  
   (Always disable `allow overlapping labels` or – in older versions of LabKit – enable the `override` option.) 
4. Export the label image via `Labeling > Save Labeling ...` with `Files of Type > TIF Image` making sure that the file name ends with `.tif` or `.tiff`.

![](https://github.com/stardist/stardist/raw/main/images/labkit_2d_labkit.png)


Additional tips:

* The Labkit viewer uses [BigDataViewer](https://imagej.net/BigDataViewer) and its keybindings (e.g. <kbd>s</kbd> for contrast options, <kbd>CTRL</kbd>+<kbd>Shift</kbd>+<kbd>mouse-wheel</kbd> for zoom-in/out etc.)
* For 3D images (XYZ) it is best to first convert it to a (XYT) timeseries (via `Re-Order Hyperstack` and swapping `z` and `t`) and then use <kbd>[</kbd> and <kbd>]</kbd> in Labkit to walk through the slices.

### Annotating with QuPath (2D)

1. Install [QuPath](https://qupath.github.io/)
2. Create a new project (`File -> Project...-> Create project`) and add your raw images
3. Annotate nuclei/objects
4. Run [this script](https://raw.githubusercontent.com/stardist/stardist/main/extras/qupath_export_annotations.groovy) to export the annotations (save the script and drag it on QuPath. Then execute it with `Run for project`). The script will create a `ground_truth` folder within your QuPath project that includes both the `images` and `masks` subfolder that then can directly be used with *StarDist*.

To see how this could be done, have a look at the following [example QuPath project](https://raw.githubusercontent.com/stardist/stardist/main/extras/qupath_example_project.zip) (data courtesy of Romain Guiet, EPFL).

![](https://github.com/stardist/stardist/raw/main/images/qupath.png)

