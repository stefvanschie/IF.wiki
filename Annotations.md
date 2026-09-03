Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/Annotations-(Dutch))

IF provides annotations that allow you to automatically wire event handlers to a gui. This can be useful to reduce the amount of code required to set up a gui and enforces a better separation between the contents of your gui and its code. Annotations can only be used when extending one of the [[GUI types]].
```java
public class MyGui extends ChestGui {

    public MyGui() {
        super(6, "My gui");
    }
}
```
> [!TIP]
> While extending guis is a common use for annotations, you can also extend guis without making use of annotations.

In this example, we now have an empty chest guis, with six rows, with the title of "My gui". If we now want to define a global click handler, we could do so as follows without making use of annotations.
```java
public class MyGui extends ChestGui {

    public MyGui() {
        super(6, "My gui");

        setOnGlobalClickHandler(event -> handleClick(event));
    }

    public void handleClick(InventoryClickEvent event) {
        event.getWhoClicked().sendMessage("You clicked!");
    }
}
```
However, we can also use annotations to simplify this code to the following.
```java
public class MyGui extends ChestGui {

    public MyGui() {
        super(6, "My gui");
    }

    @GlobalClickHandler
    public void handleClick(InventoryClickEvent event) {
        event.getWhoClicked().sendMessage("You clicked!");
    }
}
```
By specifying the `@GlobalClickHandler` annotation on the method, we automatically declare it as the method that should be invoked when a click happens in this gui.

This principle can be extended to any of the event handlers available for guis. Please see the table below for an overview.

If you want, you can also omit the parameter from the method if you do not need it. Furthermore, you can also specify a superclass of `InventoryClickEvent`, or the appropriate event type for the event handler, to hide any unneeded information.

> [!WARNING]
> Each annotation may only appear on one method within the class.

## Overview
The table below gives an overview of the possible annotations, which event handler they correspond to, and the event type that may be supplied as a parameter.

|Annotation           |Event handler      |Event type           |
|---------------------|-------------------|---------------------|
|`BottomClickHandler` |`setOnBottomClick` |`InventoryClickEvent`|
|`GlobalClickHandler` |`setOnGlobalClick` |`InventoryClickEvent`|
|`OutsideClickHandler`|`setOnOutsideClick`|`InventoryClickEvent`|
|`TopClickHandler`    |`setOnTopClick`    |`InventoryClickEvent`|
|`BottomDragHandler`  |`setOnBottomDrag`  |`InventoryDragEvent` |
|`GlobalDragHandler`  |`setOnGlobalDrag`  |`InventoryDragEvent` |
|`TopDragHandler`     |`setOnTopDrag`     |`InventoryDragEvent` |
|`CloseHandler`       |`setOnClose`       |`InventoryCloseEvent`|