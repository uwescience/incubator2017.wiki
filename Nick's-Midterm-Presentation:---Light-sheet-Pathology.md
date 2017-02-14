Pathology: unchanged for a century.   Tissue to diagnosis path is expensive, tie consuming, destructive, hazardous, prone to errors.  Move to slide-free 3D "digital' pathology: stain sample and 3D image it --- gap in data processing, storage and visualization.

Inverted light-sheet microscope.   Images are inclined relative to the sample table.   ~250000 frames per strip, 30 stripss wide.

Proprietary DCIMG format. 

Current process:
  * convert to Matlab
  * shear
  * stitch 2mm strips into mosaic
  * stack to 3D visualation

Time consuming (days), noise, latency with manipulation.

Aims of incubator:
   * efficient storage
   * efficient stitiching
   * elegant, easy-to-interpret visualization of 3d structures

challenges:
  * scale (~250GB - 1TB per imaging session)
  * accuracy (minimal stitching artifacts)
  * speed (near real-time)

Want to influence community assets or guidelines.

Aim 1:  Bad use of time:  beat head against converting DCIMG to TIFF.  Better use of time: buying new cameras which output in TIFF.

Next, convert 45deg images to ImageCollection.

Developing their own stitching algorithm (skimage.feature register_translation) allowed them to accommodate error sources (small offset in camera axis).

Then stitch strips together.

Good results comapared to existing results, must faster (5 hrs versus 18hrs).   Some presentation issues (striping)


Aim 2:  Efficient storage of large data sets.    Moving data to cloud storage.   Upload speeds currently a bottleneck.

Aim 3:  Was 3D visualizations.  Moving towards developing a reproducible set of cloud tools / storage for analysis.

Aim 3b:  False coloring of images.





