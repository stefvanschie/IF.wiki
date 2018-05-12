A static Pane is a pane which allows you to add items in a specific position, relative to the pane. It's the easiest pane there is and it's very similar to how you would normally add items to an inventory. Just specify the item and the position and you're done.

You can create a Static Pane simply by calling the constructor for it:

    StaticPane pane = new StaticPane(new GuiLocation(0, 0), 9, 6);

To add items to the pane, simply call addItem with the desired item and the position in the pane:

    pane.addItem(new GuiItem(new ItemStack(Material.STONE)), new GuiLocation(0, 0));

This adds a block of stone in the top-left corner of the pane. Do note that every position is relative to the pane, so if your pane is at position (1,1) and your item is at position (0,0), your item will ultimately end up in position (1,1). If you want to know exactly how GuiItems work, check the [[Gui Item]] page.

Last thing you can do with this pane is set its rotation. There are four different rotations; 0, 90, 180, 270. These rotations are in degrees. Every rotation that is or exceeds 360 will be trimmed to fall into the bounds [0,360) (e.g. 540 becomes 180). Only panes which have the same length as height can use the rotation (this is due to how two dimensional rotations on a grid work). Each rotation is applied clockwise, if you want a counter-clockwise rotation, you'll have to calculate the amount of degrees the pane would be rotated if you went clockwise. You can set the rotation as follows:

    pane.setRotation(90);

## XML
Everything shown at [[Panes]] can be used on the Static Pane as well.

The element name for a Static Pane is `staticpane` so use that when you want a Static Pane inside your XML file.

    <staticpane x="0" y="0" length="9" height="6"/>

### Optional attributes
There is one optional attribute which is the rotation. If you want to rotate the pane, you can set the `rotate` attribute to the amount of degrees you'd like the pane to be rotated. By default the pane has no rotation (0 degrees).

    <staticpane x="0" y="0" length="9" height="6" rotate="90"/>