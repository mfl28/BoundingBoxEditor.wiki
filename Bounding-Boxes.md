### States
A bounding box (rectangular or polygonal) can at any given time be in any of the following three states:
1. __Selected__ (opaque fill and move/resize handles visible):
   Select a bounding box by either directly clicking on it in the main image panel or by clicking on its corresponding item in the `Objects` tree.
2. __Highlighted__ (opaque fill): Highlight a bounding box by either hovering directly over it in the main image panel or by hovering over its corresponding item in the `Objects` tree.
3. Neither selected nor highlighted (transparent fill)

<p align="center">
  <img src="demo-media/states.png" height=200 />
  <br>
  <em>The bounding box states 1 (selected), 2 (highlighted) and 3 (neither)</em>
</p>

### Category labels
> [!NOTE]
> New in the next release.

To see the category of each bounding box directly in the image, switch on `Settings` > `Editor` > `Show category labels`. The category name is then shown at each bounding box in the color of its category. Labels are hidden together with their bounding box and always stay within the image.

### Hiding and unhiding a bounding box
To temporarily hide a bounding box, either right click the box itself or its corresponding item in the `Objects` tree and then choose `Hide` in the context menu. You can also click on the rectangular icon on the box's tree-item to toggle its visibility on and off.
Another way of hiding the currently selected box is by using the shortcut <kbd>Ctrl</kbd>+<kbd>H</kbd> (<kbd>Cmd</kbd>+<kbd>H</kbd> on Mac) and unhiding it with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> on Mac; in version 3.0.0 and earlier <kbd>Ctrl</kbd>+<kbd>V</kbd>). 
To hide and unhide all bounding boxes at once, use the eye off/on icons on the left side of the main image panel toolbar, the `Hide all` and `Show all` context-menu entries, or the shortcuts <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>H</kbd> (<kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>H</kbd> on Mac) and <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>V</kbd> (<kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>V</kbd> on Mac).
To hide all bounding boxes except the selected one, use the `Hide others` context-menu entry or the shortcut <kbd>Shift</kbd>+<kbd>H</kbd>.
<p><em>Note:</em> Hiding is recursive, if you hide a bounding box, all bounding boxes belonging to its child categories will also be hidden.</p>

### Hiding and unhiding a category
You can click on the rectangular icon on a category's tree-item to toggle the visibility of all assigned bounding boxes on and off. Alternatively right click the category's tree-item and click `Hide` in the context-menu.

<p align="center">
  <img src="demo-media/hiding.gif" height=500 />
  <br>
  <em>Hiding and unhiding bounding boxes</em>
</p>
 
### Deleting a bounding box
To delete a bounding box, either right click the box itself or its corresponding item in the `Objects` tree and then choose `Delete` in the context menu. Alternatively you can press the <kbd>Delete</kbd>-key to delete the currently selected bounding box. A deleted bounding box can be restored with undo (see below).
<p><em>Note:</em> Deleting is recursive, if you delete a bounding box, all bounding boxes belonging to its child categories will also be deleted.</p>

### Undoing and redoing changes
Changes to the bounding boxes of an image can be undone with `Edit` > `Undo` or <kbd>Ctrl</kbd>+<kbd>Z</kbd> (<kbd>Cmd</kbd>+<kbd>Z</kbd> on Mac) and redone with `Edit` > `Redo` or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> on Mac). This covers all kinds of changes: drawing, moving, resizing, editing vertices, deleting, simplifying, nesting, changing categories and tags, and predictions. After undoing or redoing a step, the affected bounding box is selected, so its handles (or a polygon's vertices) are shown.

<p align="center">
  <img src="demo-media/edit_menu.png" height=70 />
  <br>
  <em>The Edit menu</em>
</p>

* Every image keeps its own history of up to 50 steps while the image folder is open, so you can switch to another image and back and still undo your changes. Opening another folder or importing annotations clears the histories.
* While a polygon is being drawn, undo removes its most recently placed vertex; once no vertices are left, the unfinished polygon is removed.
* Making a new change after undoing discards the steps that could have been redone.
* If a category was deleted after its last bounding box was, undoing brings the category back together with the bounding box.

### Copying and pasting a bounding box
> [!NOTE]
> New in the next release.

To copy the selected bounding box, press <kbd>Ctrl</kbd>+<kbd>C</kbd> (<kbd>Cmd</kbd>+<kbd>C</kbd> on Mac). <kbd>Ctrl</kbd>+<kbd>V</kbd> (<kbd>Cmd</kbd>+<kbd>V</kbd> on Mac) pastes a copy of it, including its nested bounding boxes and its tags, into the shown image and selects it. The copy is placed at the same position relative to the image, so you can, for example, copy a box and paste it into the next image, even if that image has a different size. Pasting can be undone.

### Moving a bounding box with the keyboard
> [!NOTE]
> New in the next release.

The arrow keys move the selected bounding box by one pixel of the image, <kbd>Shift</kbd> + arrow keys by ten pixels. Like other changes, this can be undone.

### Nesting bounding boxes
The program allows you to nest bounding boxes using the `Objects` tree. In the example below the bounding box corresponding to the object `Nose 1` is made a part of the bounding box corresponding to the object `Face 1` by dragging and dropping its tree item on top of `Face 1` object's tree item.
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

### Changing the category of an existing bounding box
You can change the assigned category of an existing bounding box by right-clicking on the box itself or on its corresponding item in the `Objects` tree and clicking on the `Change Category` context-menu entry, or by selecting the box and pressing <kbd>Shift</kbd>+<kbd>C</kbd>. A small window pops up that lets you choose the new category out of the currently existing categories in the `Categories` panel.

<p align="center">
  <img src="demo-media/category_change.gif" height=425 />
  <br>
  <em>Changing the category of an existing bounding box.</em>
</p>

### Adding and removing tags to and from a bounding box
You can tag existing bounding boxes by using the `Tags` panel. To add a new tag to a bounding box, first select it (see [States](#states)) then click on `New Tag` in the `Tags` panel (shortcut <kbd>Ctrl</kbd>+<kbd>T</kbd> (<kbd>Cmd</kbd>+<kbd>T</kbd> on Mac) to focus) and type the tag-name. Finally press <kbd>Enter</kbd> to add the new tag to the tag-list of the selected bounding box. Currently, only the following tag-names will be considered when saving or loading annotations to/from files:

* `difficult`
* `occluded`
* `truncated`
* `pose: ...`
* `action: ...`


For bounding boxes with at least one tag, a
small tag icon will be displayed next to their corresponding tree-item in the `Objects` tree.
<p><em>Note:</em> Tag-names are case-sensitive and must be unique (Nothing happens if you try to add a tag with an already existing tag-name).</p>

To remove a tag from the tag-list of a bounding box, select the box then click on the `x`-icon next to the tag you want to delete in the `Tags` panel.

<p align="center">
  <img src="demo-media/tagging.gif" height=425 />
  <br>
  <em>Adding and removing tags to and from a bounding box</em>
</p>

### Saving a bounding box as an image
To save the image region of a bounding box as a separate PNG image, right click the box or its item in the `Objects` tree and choose `Save as Image...`, or select the box and press <kbd>Shift</kbd>+<kbd>I</kbd>. For polygonal boxes, the area outside the polygon is transparent.

### Object preview
When you hover over an item in the `Objects` tree, a small preview of the corresponding image region is shown next to it after a short delay. The preview can be switched off in the settings (`Settings` > `UI` > `Show object popover`).

## Shape specific functions - Rectangular Bounding Boxes
### Drawing a new rectangular bounding box
To create a new rectangular bounding box, you first have to select the category it should be assigned to in the `Categories` panel, and make sure that you are in `Rectangle Drawing-Mode` (<kbd>Ctrl</kbd>+<kbd>1</kbd>, <kbd>Cmd</kbd>+<kbd>1</kbd> on Mac). 
<p align="center">
  <img src="demo-media/rectangle_drawing_mode.png" height=30 />
  <br>
  <em>Rectangle Drawing Mode selected</em>
</p>

Then draw the bounding box on the image in the main image panel by clicking, dragging and then releasing the primary mouse button. The newly created bounding box will be automatically selected and a corresponding entry in the `Objects` tree will be created.

<p align="center">
  <img src="demo-media/rectangle_drawing.gif" height=425 />
  <br>
  <em>Drawing a rectangular bounding box</em>
</p>

*Note*: Annotated images can be recognized in the `Images` side-panel by a bold-face image title and a highlighted left border.

### Resizing and moving a rectangular bounding box
To be able to resize a bounding box, it has to be selected first, then you can drag the resize handles to change the size. To move a bounding box, click inside it, then drag your mouse.

<p align="center">
  <img src="demo-media/moving_resizing.gif" height=500 />
  <br>
  <em>Moving and resizing a bounding box</em>
</p>

## Shape specific functions - Polygonal Bounding Boxes
### Drawing a new polygonal bounding box

There are two methods to create polygonal bounding boxes: You can either successively create the vertices of the polygon by clicking on the image (`Polygon Drawing-Mode`) or you can use the `Freehand Drawing-Mode`.

#### Polygon Drawing-Mode

To create a new polygonal bounding box by vertices-selection, you first have to select the category the polygon should be assigned to in the `Categories` panel, and make sure that you are in `Polygon Drawing-Mode` (<kbd>Ctrl</kbd>+<kbd>2</kbd>, <kbd>Cmd</kbd>+<kbd>2</kbd> on Mac). 
<p align="center">
  <img src="demo-media/polygon_drawing_mode.png" height=25 />
  <br>
  <em>Polygon Drawing Mode selected</em>
</p>

Then create a new polygonal bounding box by subsequently clicking on the image with the primary mouse button to create connected vertices. Notice that the first and currently last vertex are highlighted to indicate that a new vertex will be created between them. Once you are finished, right click anywhere on the image to finalize the polygon. While drawing, <kbd>Ctrl</kbd>+<kbd>Z</kbd> (<kbd>Cmd</kbd>+<kbd>Z</kbd> on Mac) removes the most recently placed vertex.
A corresponding entry in the `Objects` tree will be created automatically.

<p align="center">
  <img src="demo-media/polygon_drawing.gif" height=425 />
  <br>
  <em>Drawing a polygonal bounding box</em>
</p>

*Note*: Polygonal bounding boxes cannot be moved as a whole.

#### Freehand Drawing-Mode

To freehand-draw a polygonal box, select the `Freehand Drawing-Mode` (<kbd>Ctrl</kbd>+<kbd>3</kbd>, <kbd>Cmd</kbd>+<kbd>3</kbd> on Mac) then click and hold the primary mouse-button, then drag to draw the polygon outline. When you are done, release the primary mouse-button and the polygon will be created. Note that by default, a topological simplification algorithm is applied to the vertices in order to remove "redundant" vertices according to some distance tolerance. This tolerance can be changed in the settings (`Settings` > `Editor` > `Simplification tolerance`). The automatic simplification can also be turned off (`Settings` > `Editor` > `Auto-simplify freehand-drawn`). 

### Modifying an existing polygonal box
After a polygonal box was created you can still modify its shape and add or delete vertices. You may move existing vertices by clicking and dragging them using the primary mouse button. To add new vertices you must first select a path of vertices by middle-clicking on consecutive vertices of the polygon. Then either <kbd>Shift</kbd>+middle-click inside the polygon or right click on the polygon and then click the `Add Vertices` entry in the context menu. This will add one new vertex between each pair of selected vertices. To delete selected vertices, either press <kbd>Shift</kbd>+<kbd>Delete</kbd> or use the `Remove Vertices` context menu entry. You can simplify a selected polygon (i.e. simplifying its shape by removing vertices) via its context-menu's `Simplify` entry or by using the shortcut <kbd>Shift</kbd>+<kbd>S</kbd>. The simplification will be performed using the current settings in `Settings` > `Editor` > `Polygons`. You can change the tolerance via the `Simplification tolerance` slider. A lower tolerance leads to less changes of the shape of the polygon (e.g. a tolerance of 0 [lowest setting] means that the simplification will not alter the shape of the polygon but will still remove redundant vertices), a higher tolerance can lead to significant changes in the shape of the polygon. 

<p align="center">
  <img src="demo-media/polygon_adding_vertices.gif" height=425 />
  <br>
  <em>Modifying a polygonal bounding box</em>
</p>

## Shape specific functions - Pixel masks
> [!NOTE]
> New in the next release.

A mask marks the exact pixels of an object (instance segmentation), e.g. to create training data for segmentation models. Like boxes and polygons, a mask belongs to a category and appears in the `Objects` tree; it can be selected (by clicking one of its pixels), hidden, deleted, copied and pasted, moved (by dragging it or with the arrow keys), nested, tagged, and saved as an image. Undo and redo cover all changes. The [object preview](#object-preview) and [saving as an image](#saving-a-bounding-box-as-an-image) show only the mask's pixels.

<p align="center">
  <img src="demo-media/masks.png" width=900 />
  <br>
  <em>Two masks in the mask drawing mode (the upper one selected), with the mask tools in the toolbar</em>
</p>

Masks can be saved and loaded in the [COCO](Annotations#saving-annotations-in-coco-format) and [PNG mask](Annotations#saving-annotations-as-png-masks) formats; the other formats can't contain masks.

### Painting a mask
Select the category of the object in the `Categories` panel and the `Mask Drawing-Mode` (<kbd>Ctrl</kbd>+<kbd>4</kbd>, <kbd>Cmd</kbd>+<kbd>4</kbd> on Mac). Then paint the object with the primary mouse button; a circle under the pointer shows the brush. A stroke paints
* into the selected mask, if it has the selected category (so that you can continue the mask you last painted);
* otherwise, into the mask of the selected category under the pointer;
* otherwise, it starts a new mask.

To start a new mask next to or on top of an existing one of the same category, click the `+` button in the toolbar or press <kbd>N</kbd> before painting.

Change the brush size with the slider in the toolbar or with <kbd>[</kbd> and <kbd>]</kbd>. The size is measured on the screen, so zoom in to paint fine details. You can zoom and pan while painting; the stroke goes on where the pointer is afterwards.

### Erasing
Hold <kbd>Shift</kbd> while painting, or switch on the eraser in the toolbar (<kbd>E</kbd>), to erase from the selected mask or, if none is selected, from the mask under the pointer. A mask that is erased completely is removed.

<p><em>Note:</em> In the mask drawing mode, strokes over other shapes paint instead of selecting them. To select or move a shape there, use the <code>Objects</code> tree, or switch to another drawing mode.</p>
