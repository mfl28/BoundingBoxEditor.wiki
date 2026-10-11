### Opening an image folder
To open an image folder, click `File` > `Open Folder...` (<kbd>Ctrl</kbd>+<kbd>O</kbd>, <kbd>Cmd</kbd>+<kbd>O</kbd> on Mac) and select the folder which contains the images you want to annotate. The following image formats are supported:
* JPEG
* PNG
* BMP

Alternatively, you can also just drag and drop a folder into the program to load the contained images.

`File` > `Open Recent` lists the last eight opened image folders, most recent first, and reopens a folder with one click. The list is kept when you close the program; `Clear Recent` empties it. If a listed folder no longer exists, a message is shown and it is removed from the list.

> [!NOTE]
> The program ignores `.txt`, `.json`, `.data`, and `.xml` files present in the image folder (supporting the case where annotation files are placed alongside image files). For other files that cannot be loaded as images an error report will be shown after file parsing completes.

Opening a new folder replaces the current annotations. If categories exist, the program first asks whether they should be kept for the new folder (`Keep existing categories?`). If there are unsaved annotations, it then asks whether you want to save them before the new folder is opened. If the folder has [automatically saved annotations](Annotations#automatic-saving) that weren't exported (new in the next release), the program asks whether to restore them.

JPEG images are displayed according to the orientation stored in their EXIF metadata (e.g. photos taken with a rotated camera).

### Changes to the image folder
While a folder is open, the program watches its loaded image files. If they are changed, renamed or deleted by another program, a message is shown and the folder is reloaded. Reloading removes the existing annotations, so if there are unsaved annotations you are first asked whether you want to save them.

### Navigating the images
To navigate the loaded images, you can either use the navigation buttons on the top of the main image panel, use the shortcut keys <kbd>Ctrl</kbd>+<kbd>A</kbd> (<kbd>Cmd</kbd>+<kbd>A</kbd> on Mac) (previous image) and <kbd>Ctrl</kbd>+<kbd>D</kbd> (<kbd>Cmd</kbd>+<kbd>D</kbd> on Mac) (next image) or you can directly click on images in the `Images` side-panel. Holding a navigation shortcut moves quickly through the images; only the image shown when you release the keys is fully loaded.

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
To reset an image to its selected default size (see [Setting the default image size mode](#setting-the-default-image-size-mode)) and re-center it in the main image panel, click on the corresponding `Reset Image Size and Center` icon in the top panel of the main image panel or use the shortcut <kbd>Ctrl</kbd>+<kbd>R</kbd> (<kbd>Cmd</kbd>+<kbd>R</kbd> on Mac).

### Setting the default image size mode
By toggling the `View` > `Maximize Images` menu-item, you can choose between two different modes for the default size of loaded images in the main image panel. If `Maximize Images` is ticked, images will by default be displayed as large as the window size allows while still showing the whole image. If set to off, images will be displayed in a size that is as close as possible to the size it had when it was originally loaded.

The `Images` side-panel can be shown and hidden with the `View` > `Show Images Panel` menu-item.

### Searching image files
You can search image files in the `Search File` text-field at the top of the right side-panel (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F</kbd> (<kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>F</kbd> on Mac) to focus the file search-field).
As you type, the `Images` side-panel only shows the files whose name contains the typed text (ignoring upper and lower case), and the first of them is opened. Press <kbd>Enter</kbd> to leave the search field and keep the search, or <kbd>Esc</kbd> to clear it.

### Filtering images
Click the filter icon next to the `Search File` field to only show some of the images:
* **Status:** `All`, `Annotated` (images with at least one bounding shape) or `Not annotated`.
* **Categories:** only images that contain objects of the checked categories (nested objects count too). With `Any`, an image needs an object of at least one checked category; with `All`, it needs objects of every checked category.

The criteria and the search text are combined. While a filter is active, the filter icon is highlighted and a line below the search field shows how many images match. Click `Clear filter` to show all images again (the search text is cleared separately).

The filter also applies to navigation: the navigation buttons and <kbd>Ctrl</kbd>+<kbd>A</kbd> / <kbd>Ctrl</kbd>+<kbd>D</kbd> skip hidden images, and the image counter at the top counts the shown images. If the current image doesn't match a newly chosen filter, the first matching image is opened. The current image stays in the list while you edit it, even if it stops matching (e.g. when you annotate an image while `Not annotated` is selected); it is hidden once you move on to another image. Opening an image folder resets the filter.

<p align="center">
  <img src="demo-media/image_filter.png" height=400 />
  <br>
  <em>Showing the annotated images that contain boats</em>
</p>
