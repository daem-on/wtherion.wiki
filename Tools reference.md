> ### 📝 Note:  
> If you want to edit the options of an existing object of any type, use the select tool to select it and the options panel to modify its options. The Draw, Bézier and Point tools create new objects, they don't modify them.

## ![](https://github.com/daem-on/wtherion/raw/master/assets/tools/tool_select.svg)Select
This is the general selection tool. Click on any object on the active scrap to select it. When you select an object, the object settings panel will appear. You can select multiple objects by clicking and dragging, or by clicking multiple objects with <kbd>⇧Shift</kbd> held down.

You can also move, scale and rotate selections. This can be single or multiple objects. While scaling, you can hold down <kbd>⇧Shift</kbd> to maintain ratio of dimensions, and hold down <kbd>⎇Alt</kbd> to move the scale pivot to the middle of the object.

Point objects cannot be scaled, but they have an orientation control and can be moved. If your mulitple selection includes points, scaling will be disabled.

## ![](https://github.com/daem-on/wtherion/raw/master/assets/tools/tool_detailselect.svg)Detail select
To modify the shape of lines, you need to use the detail select tool. Select any line and its segments will become visible. Select any segment with a left click. If it has handles, the handles will become visible. If it's a corner (the line going through doesn't curve), it doesn't have handles, so no handles are visible.

> ![Image showing handles and a corner](assets/curve-corner.png)  
> This image shows a curve and a corner, only one has visible handles.

To "smooth" segments (i.e. add handles) select the segment, right click to open the context menu, and use *Segment* > *Toggle handles*. In the *Segment* menu you can also split the path at the selected segment, or remove the segment while keeping the connection between its neighbours. To remove the segment and split the path, select the segment and press <kbd>⌦Del</kbd>. To move only one of the handles, while moving it with the left mouse button, hold down <kbd>⎇Alt</kbd>.

## ![](https://github.com/daem-on/wtherion/raw/master/assets/tools/tool_draw.svg)Draw
This tool allows you to draw lines freehand. In addition to the options of the line which you will be drawing, the options panel also has options for the tool:

- *Point distance*: This acts as the resolution of your line, the higher the number, the more accurately it will follow the path you traced. This is because it will be made up of more segments (line points). It's generally a bad idea to have a line with many segments, but after you have finished drawing, you can select the line with the *Select* tool, and use *Context menu* > *Lines* > *Simplify* to reduce the number of segments while keeping the shape.

Other options will be described later.

## ![](https://github.com/daem-on/wtherion/raw/master/assets/tools/tool_bezier.svg)Bézier
This is the conventional line drawing tool used in most vector editor programs. You can set the options of the line you will be drawing on the option panel. 

### Continue line
To continue an existing line, select it, then with the Bézier tool click one of the ends of a line and start drawing its continuation.

### Close line
Click the start of your line while still drawing to automatically close the line.

## ![](https://github.com/daem-on/wtherion/raw/master/assets/tools/tool_point.svg)Point
To create points, click anywhere with this tool. Some options are available on the option panel for the point which will be created.

For station points, the station's `name` setting will be available as *Station reference*. If this contains a `@` character, the number before it will automatically increase.

## ![](https://github.com/daem-on/wtherion/raw/master/assets/tools/tool_inspect.svg)Inspect
This tool provides the same functionality as *XTherion*'s default behaviour, when you move the cursor over something, the status bar on the bottom of the screen will tell you what you're hovering over, or the coordinates otherwise.