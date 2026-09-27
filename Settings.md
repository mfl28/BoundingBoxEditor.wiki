### Opening the settings
Open the settings window with `File` > `Settings` or <kbd>Ctrl</kbd>+<kbd>,</kbd> (<kbd>Cmd</kbd>+<kbd>,</kbd> on Mac). The settings are grouped into categories, which you select on the left. `Apply` applies the changes and keeps the window open, `OK` applies them and closes it, `Cancel` discards them. If a setting has an invalid value, the field is highlighted and an error is shown.

### Editor
<p align="center">
  <img src="demo-media/settings_editor.png" height=350 />
  <br>
  <em>Editor settings</em>
</p>

* **Auto-simplify freehand-drawn:** simplifies polygons drawn in `Freehand Drawing-Mode` automatically when you finish drawing them (see [Freehand Drawing-Mode](Bounding-Boxes#freehand-drawing-mode)).
* **Simplification tolerance:** how much the shape of a polygon may change when it is simplified, automatically or with `Simplify` (see [Modifying an existing polygonal box](Bounding-Boxes#modifying-an-existing-polygonal-box)).
* **Show category labels** (new in the next release): shows the name of its category at each bounding box in the main image panel, in the category's color (see [Category labels](Bounding-Boxes#category-labels)). Off by default.

### Inference
The connection to your inference server and the prediction settings, see [Predictions](Predictions#configuration).

### UI
* **Show object popover:** shows a preview of an object's image region when you hover over its item in the `Objects` tree (see [Object preview](Bounding-Boxes#object-preview)).
