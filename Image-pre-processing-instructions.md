**Description:**
-------------
This document provides instructions for pre-processing images needed for hurricane damage training and prediction algorithms. The process involves working in ArcGIS to (1) identify overlapping raw pre- and post-disaster satellite images, (2) clip the images into the correct dimensions, and (3) correctly (re)name the clipped images. Preprocessing also involves performing color correction in R using provided code. Please follow these instructions carefully and conform to the naming convention outlined below.

For questions, please contact Katie Kolodner (katielk@princeton.edu) or Rachel Young (rmyoung@princeton.edu).

**Preprocessing Steps:**
-------------
**1. Obtain pre and post imagery from Maxar Open Data Program site.** 

**Source:** https://www.maxar.com/open-data/

* Scroll down to see list of years with events, click on the years to see a list of specific events and click on “Learn more” to go to the data corresponding to a specific event.
* We are currently focusing on US events only. 
* Example imagery source: https://www.maxar.com/open-data/hurricane-delta
* Selecting the appropriate imagery will require some visual inspection of which files to download (ideal: colorized, few to no clouds) through an iterative process.
* Our focus is on building damage, so one should disregard issues affecting areas without buildings (e.g., cloud cover, lack of pre-disaster imagery). 

**Post-disaster images:** Select the first post image (click on “Preview”) and check if it is RGB (i.e., the image is colorized) and has few to no clouds covering buildings (land/buildings should be visible between clouds). If so, download the post image and upload it into ArcGIS Pro or QGIS by dragging the file into the map. Repeat for the rest of the post images provided. 

If there is overlap between the post images, select the image(s) with the greatest coverage of areas with buildings that are also present in the pre-disaster images, unless there is an obvious reason to pick the other overlapping portion (such as cloud coverage).

**Pre-disaster images:** select the image of the closest date that is RGB and has mostly no clouds over areas with buildings; also upload into ArcGIS Pro or QGIS. Note that if the pre and post images appear to be of different geographic regions on ArcGIS Pro/QGIS, the next closest date (and so on) for the pre image should then be downloaded and used instead. If possible, only select pre images taken in the last year. Perfect overlap between the pre and post images is also unlikely – only a subset overlap is needed.

_Notes on multiple images in pre or post period_: There may be instances where it is beneficial to select multiple pre images to maximize coverage with the post images (or vice versa). It is best to air on the over-selection side and download multiple pre or post images as long as they are non-overlapping (e.g. the multiple pre images do not overlap with each other).  

_Note on cloud coverage_: If there are no pre or post images free of cloud coverage over buildings then users should select the image(s) with the least cloud coverage over buildings. Note that cloud coverage will prevent the algorithm from detecting buildings so the result will be similar to missing data. 

**Organization:** place the downloaded into subfolders named “pre” and “post” (for pre- and post-event images, respectively) and then place subfolders into folder named with the hurricane name (e.g., “delta”).

**Proper file names:** save the raw pre and post images with the same file name as provided from Maxar.

**2. Clip all rasters to maximize pre/post imagery overlap.** 
Use visual inspection of the obtained pre and post images to determine the maximum overlapping rectangle of interest without excess ocean/farmland; the clip should be populated with buildings. Avoid clouds in the clipping.
1.	In ArcGIS Pro, the clip can be performed by first navigating to the Catalog on the right.
2.	Under the Databases dropdown, right click the project name and select "Create Feature Class."
3.	Create a polygon feature class titled "rectangle" and select "Finish."
4.	Dropdown the project database and drag the "rectangle" feature class into the map.
5.	Select the "rectangle" in the Drawing Order and navigate to "Edit" on the top menu bar.
6.	Then select "Create" and select "rectangle."
7.	Create a rectangle with completely horizontal and vertical edges, ensuring that the rectangle encompasses both the pre and post imagery.
8.	Once the rectangle is created, use the "Clip Raster" tool under "Tools" to clip the pre and post imagery, separately, to size of the rectangle.    

_Notes on multiple images in pre or post period_: Clipping creates a new clipped layer in ArcGIS based on the original image. Therefore, if you have selected multiple pre images or multiple post images you can use this same clipping procedure. However, at the end of this process you will see multiple new layers (one corresponding to each image selected). If multiple pre or post images are selected and they each partially cover the corresponding post or pre image the user should split to corresponding post or pre image to match the multiple pre or post images. (e.g. If two post images overlap one pre image then the user should split the pre image into two during the clipping procedure. In the end there will be 4 images, 2 pre and 2 post, total).


**3. Export clipped pre and post imagery to a single folder**
To export the imagery right click the clipped file in ArcGIS (or QGIS) and select "Data" and "Export Raster." 

**Proper file names:** 
Pre imagery after clipping - hurricane-name-number_pre_disaster.tif
Post imagery after clipping - hurricane-name-number_post_disaster.tif
where “name” is the name of the hurricane and “number” is a number count of the images. “number” should be “01” unless there are multiple pre or post images (in which case use 01, 02, 03, etc.).

**4. Split pre and post TIF images into identical 1024 x 1024 tiles.**

Run the following command in the computer system's terminal to install the GDAL package:
    
    conda install -c conda-forge gdal

Run the following command in the computer system's terminal after setting the correct directory:

    gdal_retile.py -ps 1024 1024 -targetDir directoryname filename.tif

Visually inspect the tiles produced and delete non-1024 x 1024 tiles. These are usually in the last columns and row of the tiling.

Proper file names: ("num" signifies number, produced automatically by the GDAL code)

Pre imagery after tiling - hurricane-name-number_pre_disaster_num_num_.tif

Post imagery after tiling - hurricane-name-number_post_disaster_num_num_.tif

**5. Rename the tiled images for model correctness.**

The numbers will be appended to the end of the filename as seen above and the file names need to conform to the proper naming convention for the code (i.e. with pre_disaster at the end). Select all pre files and "Rename" tiles to remove the _pre_disaster and re-append the _pre_disaster at the end. Repeat this process with the post imagery.

Corrected pre imagery after tiling - hurricane-name-number_num_num_pre_disaster.tif

Corrected post imagery after tiling - hurricane-name-number_num_num_post_disaster.tif  

**6. Histogram matching of post imagery with pre imagery.**
Modify histmatch.R to reflect image directories, then run code.

Proper file names: 
Post imagery after histmatch - hurricane-name-number_num_num_new_post_disaster.tif
Corrected - hurricane-name-number_num_num_post_disaster.tif
These files should be located to a new folder and the "new" should be removed from all tiles using "Rename." This is to preserve the original tiled files should anything unusual occur. Move the original pre imagery to this folder as well.

**7. Make a copy of the folder with the TIFs and rename all files as PNGs.**

Proper file names: 
Final pre imagery - hurricane-name-number_num_num_pre_disaster.png
Final post imagery - hurricane-name-number_num_num_post_disaster.png

**Final Upload:**
-------------
Provide both original TIF numbered clips and PNG numbered clips in separate folders.

In addition to the TIF and PNG images, please provide the below information about the disaster (i.e. a disaster damage profile). This information will help us identify which prediction weights to use when running the prediction algorithm.

1) Type of damage (flood/rain/storm surge, wind, or both)

2) Terrain of disaster location based off imagery (rural/grasslands/farmland, urban, suburban, beach)

3) State of disaster (e.g. AL, TX, NC, etc.)

--> Upload this information as a companion "hurricane-name.txt" or "hurricane-name.doc" file