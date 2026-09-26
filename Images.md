### Opening an image folder
To open an image folder, click `File` > `Open Folder...` and select the folder which contains the images you want to annotate. The following image formats are supported:
* JPEG
* PNG
* BMP

Alternatively, you can also just drag and drop a folder into the program to load the contained images.

> [!NOTE]
> The program ignores `.txt`, `.json`, `.data`, and `.xml` files present in the image folder (supporting the case where annotation files are placed alongside image files). For other files that cannot be loaded as images an error report will be shown after file parsing completes.

Opening a new folder replaces the current annotations. If categories exist, the program first asks whether they should be kept for the new folder (`Keep existing categories?`). If there are unsaved annotations, it then asks whether you want to save them before the new folder is opened.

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
You can search and select image files in the `Search File` text-field at the top of the right side-panel (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F</kbd> (<kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>F</kbd> on Mac) to focus the file search-field).
Filenames are searched as you type and the first file whose filename starts with the typed string will be selected automatically.

<p align="center">
  <img src="demo-media/filesearching.gif" height=400 />
  <br>
  <em>Searching image files</em>
</p>
