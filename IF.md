Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/IF-(Dutch))

IF (Inventory Framework) is a pane-based inventory framework which allows you to easily create and manipulate GUIs. It's also possible to load entire GUIs from an XML file as a convenient way to create GUIs without cluttering your code too much.

## Panes

So what are panes exactly? A pane is a subsection of a GUI which can have a custom offset, length and height. A pane can cover any part of the GUI and panes can overlap each other. In this picture below, all colored areas are examples of panes.  
![A picture showing an inventory spanning six rows with multiple differently colored outlines of rectangles around a group of inventory slots](https://i.ibb.co/G3FY4hn6/68747470733a2f2f692e696d6775722e636f6d2f30306b4151696c2e706e67.png)  
There are two types of panes. The first one are panes which hold items, where everything inside the pane is an item in a specific slot. The second one are panes which hold other panes, and don't hold any items themselves. There are pages for every individual built-in pane, but you can also create panes yourself if you feel like the current solutions don't feed your need.

So why do we use panes? The reasoning behind this design choice is that it allows you to combine different elements in any way you like. A lot of other inventory frameworks only allow for a certain type of GUI, such as a Paginated GUI, or one with buttons. By dividing each of these into panes, you can combine multiple elements in any way you like. Want to split a GUI in one with pages and one with just items? Go ahead, just make two different panes.

## XML files

So the GUIs you make, can be created inside XML files. In every page there are sections specifying how you create and modify each element in the XML file and a page on how the XML format works.