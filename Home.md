Welcome to the BoundingBoxEditor wiki!

# User Manual
The following pages describe how to use the application's main functions. Functions are grouped by topic.
## Images

### Opening an image folder
To open an image folder, click `File` > `Open Folder...` and select the folder which contains the images you want to annotate. The following image formats are supported:
* JPEG
* PNG
* BMP 


### Navigating the images
To navigate the loaded images, you can either use the navigation buttons on the top of the main image panel, use the shortcut keys <kbd>A</kbd> (previous image) and <kbd>D</kbd> (next image) or you can directly click on images in the `Images` side-panel.

<p align="center">
  <img src="demo-media/navigationbox.png" height=30 />
  <br>
  <em>Navigation buttons</em>
</p>

### Zooming and panning an image
Move your mouse-pointer over the central main image panel, hold <kbd>Ctrl</kbd> (<kbd>Cmd</kbd> on Mac) and use your mouse-wheel to zoom in and out of the image relative to the mouse-pointer position. To pan the zoomed image, hold <kbd>Ctrl</kbd> (<kbd>Cmd</kbd> on Mac), then click and drag the image to change the visible portion.

<p align="center">
  <img src="demo-media/zooming_panning.gif" height=500 />
  <br>
  <em>Zooming and panning</em>
</p>

### Resetting the image size and re-centering the image
To reset an image to its selected default size (see Setting default image size mode) and re-center it in the main image panel, click on the corresponding `Reset Image Size and Center` icon in the top panel of the main image panel.

### Setting the default image size mode
By toggling the `View` > `Maximize Images` menu-item, you can choose between two different modes for the default size of loaded images in the main image panel. If `Maximize Images` is ticked, images will by default be displayed as large as the window size allows while still showing the whole image. If set to off, images will be displayed in a size that is as close as possible to the size it had when it was originally loaded.

### Searching image files
You can search and select image files in the `Search filename` text-field at the top of the right side-panel.
Filenames are searched as you type and the first file whose filename starts with the typed string will be selected automatically.

<p align="center">
  <img src="demo-media/filesearching.gif" height=500 />
  <br>
  <em>Searching image files</em>
</p>

## Categories
You can find the categories panel at the top of the left side-panel.

<p align="center">
  <img src="demo-media/categorypanel.png" height=300 />
  <br>
  <em>Categories panel</em>
</p>

### Adding a category
To add a new object-category, type the name of the new category into the `Category Name` text-field (shortcut: <kbd>Ctrl</kbd>+<kbd>N</kbd> (<kbd>Cmd</kbd>+<kbd>N</kbd> on Mac) to focus), optionally choose a color for the category using the color-picker, then press `ENTER` or click the `Add` button to create the new category. 
<p><em>Note:</em> Category names are case sensitive and must be unique.</p>

### Deleting a category
To delete a category, click on the `x` icon next to the category name. 
<p><em>Note:</em> You cannot delete a category that has bounding boxes assigned to it. Trying to do so will result in an error dialog being shown that displays the number of bounding boxes which are currently assigned to the category.</p>

### Editing a category
You can change the name of an existing category by clicking on the category's name and typing the new name and then pressing <kbd>Enter</kbd> (note that category names are case sensitive and must be unique). To change the color of a category right click on the category and use the color-picker on the `Color` menu item.

### Searching a category
You can search categories by their name using the `Search Category` text-field at the top of the categories panel
(shortcut: <kbd>Ctrl</kbd>+<kbd>F</kbd> (<kbd>Cmd</kbd>+<kbd>F</kbd> on Mac) to focus). Categories are searched as you type and the first category that starts with the typed sequence of letters will be selected automatically.

## Bounding Boxes
A bounding box can at any given time be in any of the following three states:
1. __Selected__ (opaque fill and resize handles visible):
   Select a bounding box by either directly clicking on it in the main image panel or by clicking on its corresponding item in the `Annotated objects` tree.
2. __Highlighted__ (opaque fill): Highlight a bounding box by either hovering directly over it in the main image panel or by hovering over its corresponding item in the `Annotated objects` tree.
3. Neither selected nor highlighted (transparent fill)

<p align="center">
  <img src="demo-media/states.png" height=200 />
  <br>
  <em>The bounding box states 1 (selected), 2 (highlighted) and 3 (neither)</em>
</p>

### Drawing a new bounding box
To create a new bounding box, you first have to select the category it should be assigned to in the `Categories` panel, then draw the bounding box on the image in the main image panel by clicking, dragging and then releasing the primary mouse button. The newly created bounding box will be automatically selected and a corresponding entry in the `Annotated objects` tree will be created.

### Resizing and moving a bounding box
To be able to resize a bounding box, it has to be selected first, then you can drag the resize handles to change the size. To move a bounding box, click inside it, then drag your mouse.

<p align="center">
  <img src="demo-media/moving_resizing.gif" height=500 />
  <br>
  <em>Moving and resizing a bounding box</em>
</p>

### Hiding and unhiding a bounding box
To temporarily hide a bounding box, either right click the box itself or its corresponding item in the `Annotated objects` tree and then choose `Hide` in the context menu. You can also click on the rectangular icon on the box's tree-item to toggle its visibility on and off.
Another way of hiding the currently selected box is by using the shortcut <kbd>Ctrl</kbd>+<kbd>H</kbd> (<kbd>Cmd</kbd>+<kbd>H</kbd> on Mac) and unhiding it with <kbd>Ctrl</kbd>+<kbd>V</kbd> (<kbd>Cmd</kbd>+<kbd>V</kbd> on Mac). 
To hide and unhide all bounding boxes at once, use the eye off/on icons on the left side of the main image panel toolbar or use the shortcuts <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>H</kbd> (<kbd>Cmd</kbd>+<kbd>Alt</kbd>+<kbd>H</kbd> on Mac) and <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>V</kbd> (<kbd>Cmd</kbd>+<kbd>Alt</kbd>+<kbd>V</kbd> on Mac).
<p><em>Note:</em> Hiding is recursive, if you hide a bounding box, all bounding boxes belonging to its child categories will also be hidden.</p>

### Hiding and unhiding a category
You can click on the rectangular icon on a category's tree-item to toggle the visibility of all assigned bounding boxes on and off. Alternatively right click the category's tree-item and click `Hide` in the context-menu.

<p align="center">
  <img src="demo-media/hiding.gif" height=500 />
  <br>
  <em>Moving and resizing a bounding box</em>
</p>
 
### Deleting a bounding box
To delete a bounding box, either right click the box itself or its corresponding item in the `Annotated objects` tree and then choose `Delete` in the context menu. Alternatively you can use press the <kbd>Delete</kbd>-key to delete the currently selected bounding box.
<p><em>Note:</em> Deleting is recursive, if you delete a bounding box, all bounding boxes belonging to its child categories will also be deleted.</p>

### Nesting bounding boxes
The program allows you to nest bounding boxes using the `Annotated objects` tree. In the example below the bounding box corresponding to the object `Nose 1` is made a part of the bounding box corresponding to the object `Face 1` by dragging and dropping its tree item on top of `Face 1` object's tree item.
<p align="center">
  <img src="demo-media/boundingboxnesting.gif" height=200 />
  <br>
  <em>Nesting and 'unnesting' a bounding box</em>
</p>

### Nesting categories
You can also make a whole category (including all its child bounding boxes) a child of a target bounding box by dragging and dropping it on target's corresponding tree item.
<p align="center">
  <img src="demo-media/categorynesting.gif" height=200 />
  <br>
  <em>Nesting and 'unnesting' a whole category.</em>
</p>

### Adding a tag to a bounding box
You can tag existing bounding boxes by using the `Tags` panel. To add a new tag to a bounding box, first select it (see Selected state) then click on `New tag` in the `Tags` panel (shortcut <kbd>Ctrl</kbd>+<kbd>T</kbd> (<kbd>Cmd</kbd>+<kbd>T</kbd> on Mac) to focus) and type the tag-name. Finally press <kbd>Enter</kbd> to add the new tag to the tag-list of the selected bounding box. Currently, only the following tag-names will be considered when saving or loading annotations to/from files:
* `difficult`
* `occluded`
* `truncated`
* `pose: ...`
* `action: ...`


For bounding boxes with at least one tag, a
small tag icon will be displayed next to their corresponding tree-item in the `Annotated objects` tree.
<p><em>Note:</em> Tag-names are case-sensitive and must be unique (Nothing happens if you try to add a tag with an already existing tag-name).</p>

### Removing a tag from a bounding box
To remove a tag from the tag-list of a bounding box, select the box then click on the `x`-icon next to the tag you want to delete in the `Tags` panel.

<p align="center">
  <img src="demo-media/tagging.gif" height=425 />
  <br>
  <em>Adding and removing tags from a bounding box</em>
</p>

## Annotations
### Saving annotations
To save all image annotations in your current session click `File` > `Save Annotations...` and choose a target folder for the annotation files. The annotations will be saved as XML files using the [Pascal VOC](http://host.robots.ox.ac.uk/pascal/VOC/) format. For every image that contains at least one bounding box, exactly one XML file will be created. The filename of annotation files follows the pattern: <p align="center">`<image-filename>_<image-file-extension>_A.xml`</p> For example, the annotation file for an image file `dummy.png` would be named `dummy_png_A.xml`.

#### Sample annotation
<p align="center">
  <img src="demo-media/saveexample.png" height=425 />
  <br>
  <em>Sample annotation</em>
</p>

An annotation file containing the following data was produced after annotating a single image with 3 bounding boxes as in the image above and then clicking the `File` > `Save Annotations...` menu-item:
```xml
<annotation>
    <folder>C:\Samples</folder>
    <filename>alexander-popov-Xbh_OGLRfUM-unsplash.jpg</filename>
    <size>
        <width>3000</width>
        <height>2000</height>
        <depth>3</depth>
    </size>
    <object>
        <name>Car</name>
        <difficult>0</difficult> 
        <occluded>0</occluded>
        <pose>Back</pose>
        <truncated>0</truncated>
        <actions>
            <driving>1</driving>
        </actions>
        <bndbox>
            <xmin>1000.22</xmin>
            <xmax>1258.07</xmax>
            <ymin>1272.39</ymin>
            <ymax>1487.27</ymax>
        </bndbox>
        <part>
            <name>Taillight</name>
            <difficult>0</difficult>
            <occluded>0</occluded>
            <pose>Unspecified</pose>
            <truncated>0</truncated>
            <bndbox>
                <xmin>1009.07</xmin>
                <xmax>1046.98</xmax>
                <ymin>1336.85</ymin>
                <ymax>1363.4</ymax>
            </bndbox>
        </part>
        <part>
            <name>Taillight</name>
            <difficult>0</difficult>
            <occluded>0</occluded>
            <pose>Unspecified</pose>
            <truncated>0</truncated>
            <bndbox>
                <xmin>1155.69</xmin>
                <xmax>1203.3</xmax>
                <ymin>1338.54</ymin>
                <ymax>1360.45</ymax>
            </bndbox>
        </part>
    </object>
</annotation>
```
<p><em>Note:</em> The <code>actions</code> element will only be added if the corresponding bounding box contains at least one <code>action</code> tag. The elements <code>difficult, truncated, occluded</code> and <code>pose</code> however will always be added and their values set to defaults ('0' for the first three, 'Unspecified' for the latter) if the corresponding tag was not assigned to the bounding box.</p>

### Importing annotations
You can import existing image annotations from a folder containing XML files in the Pascal VOC format, by clicking
`File` > `Import Annotations...` and selecting the import-directory. If errors occur during the import-process, a dialog window will be displayed, showing you the files which could not be imported as well as a description of the errors. Some of the errors that could occur while loading an annotation from a file include:
* The annotation file could not be opened.
* The file contains data of an annotation to an image file which is not currently loaded in the application.
* The annotation file does not conform to the expected format (e.g.: non-optional XML-elements missing).
  
When importing annotations from existing files, the following XML-elements are optional (No tags will be produced as a result of these lines):
```xml
<difficult>0</difficult>
<occluded>0</occluded>
<pose>Unspecified</pose>
<truncated>0</truncated>
<actions></actions>
```
All other elements occurring in the sample annotation XML-output are mandatory. Importing an XML-file with any missing mandatory elements will result in an error.
<p><em>Note:</em> Some annotation files, such as those contained in the 
<a href="http://host.robots.ox.ac.uk/pascal/VOC/voc2012/">Pascal VOC 2012 dataset</a>, may contain additional XML-elements e.g.: 
<code> source, database, image, segmented ...</code> - currently these elements are ignored.</p>