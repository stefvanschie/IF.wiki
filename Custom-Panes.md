Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/Custom-Panes-(Dutch))

You can also create your own custom panes if you feel like the current panes don't work well for the inventory you want to create. Creating Custom Panes can be tricky however, so we'll be going trough how to make your own custom pane in this tutorial, step by step. You can also take a look at the default panes in this framework and see how these work.

As an example I'll be showing how to create a RandomPane. This pane allows you to add items and it will show them in a random position. So, first we create a class named RandomPane and we make it extend Pane, which is a default class for every pane.
```java
class RandomPane extends Pane {}
```
Now you have to add a bunch of methods and a constructor. Just let your IDE add the methods and the constructor with the priority. For now you can just leave everything as it was generated.

So we'll need to be storing the items somewhere when you add them to the pane, so we'll be creating an array for that.
```java
final GuiItem[] items;
```
Alright, so now we need to initialize the pane when we create a new Random Pane, so go to the constructor and underneath the super call (if your IDE hasn't generated this, it needs to be there) initialize the array with the size of the pane. The size of the pane is equal to the length multiplied with the height.
```java
items = new GuiItem[length * height];
```
Alright now we'll be adding a new method to add one of our items and make it add it randomly into the array.
```java
void addItem(GuiItem item) {
  items[ThreadLocalRandom.current().nextInt(items.length)] = item;
}
```
This will add the item somewhere randomly in our pane (it is possible for one item to override the other, but we'll just keep that in this tutorial). That's what we'll be leaving it at in terms of our own custom functionality for this tutorial, however you can of course add tons of methods to this to do whatever you like.

Now we need to tell how to render this array of items. Go over to your `display` method and remove the super call. Now we'll be adding the items in the correct spot in the provided inventory. Keep a few things in mind though: any item that is invisible, should not be rendered and any item outside the GUI, should not be rendered.

Alright, so we want to start by looping over every item we have in our array while remembering the index it had.
```java
for (int i = 0; i < items.length; i++) {

}
```
Inside of here we want to get the item and check whether the item is okay according to the implementation details shown above.
```java
GuiItem item = items[i];

if (item == null || !item.isVisible()) {
  continue;
}
```
Now we want to calculate the correct x and y coordinates based on our index, which we can do by using division and the modulo operator.
```java
int x = index % Math.min(length, maxLength);
int y = index / Math.min(length, maxLength);
```
Now we want to check if these locations are inside the GUI. Keep in mind to apply the pane offset for each item.
```java
if (x + paneOffsetX > 9 || y + paneOffsetY > inventory.getSize() / 9) {
  continue;
}
```
Now since we've met all criteria, we can set the item in the pane.
```java
inventory.setItem((start.getX() + x + paneOffsetX) * getLength() + start.getY() + y + paneOffsetY, item.getItem());
```
However, our pane can also extend beyond the initial given inventory into the bottom-half of the GUI, which is represented by the PlayerInventory. First we have to check if our final y coordinate extends beyond the initial size of the GUI:
```java
if (start.getY() + y + paneOffsetY >= gui.getRows()) {

}
```
You can attach an else-block to this and put the statement we wrote before into there, since if we do not go into the bottom-half we can put it into the normal inventory.

Inside the if block we will first need to call the following:
```java
gui.setState(Gui.State.BOTTOM);
```
This let's our GUI know that we're going into the bottom-half and it will now cache and clear player inventories correctly for us. Do **not** call `gui.setState(Gui.State.TOP)` when you put something in the top-half of the inventory, however. The library will take care of ensuring the top state.

Now, sadly for us, the numbering in the bottom-half of the inventory is a little bit more difficult to work with. The first row is the hotbar with row 1-3 being the inventory of the player from top to bottom. First we're going to check if our intended position is in the bottom area:
```java
if (start.getY() + y + paneOffsetY == gui.getRows() + 3) {

} else {

}
```
In the if block we can then put our item in the inventory at the following coordinates: `start.getX() + x + paneOffsetX`. Since the y is 0 here, we can ignore that part entirely.
In the else statement we can calculate the correct position as follows: `(((start.getY() + y + paneOffsetY) - gui.getRows()) + 1) * 9 + (start.getX() + x + paneOffsetX)`

Alright, now we're done for the display part, now we need to go over to click handling. So go to the `click` method and remove the super call. Now inside the `click` method you have to do the same thing as in the `display` method, but in reverse to get the actual index. However since we're storing our items in a one dimensional array, this will be easier.

So first we want to get the length and height we'll be working with. So just take the minimum of both the maximum value and our own value.
```java
int length = Math.min(this.length, maxLength);
int height = Math.min(this.height, maxHeight);
```
Now we want to take the slot that has been clicked on and transform it to our own location.
```java
int slot = event.getSlot();

int x = (slot % 9) - start.getX() - paneOffsetX;
int y = (slot / 9) - start.getY() - paneOffsetY;
```
Of course, this is more difficult for the bottom-half GUI, so let's go through that. First we have to check if we have clicked in the bottom area which we can do as follows:
```java
if (event.getView().getInventory(event.getRawSlot()).equals(event.getView().getBottomInventory())) {

} else {

}
```
The code we just made for our x and y can be put inside the else clause. In the if clause we want to calculate the x exactly the same, however the y will be slightly different: `((slot / 9) + gui.getRows() - 1) - getY() - paneOffsetY`. Now we're almost done, but we do to the numbering system we still need to verify that we're not in the hotbar (since the above computation fails for the hotbar). To do so we implement the following check:
```java
if (slot / 9 == 0) {

}
```
Inside there we will recalculate the y entirely, with the following expression: `(gui.getRows() + 3) - getY() - paneOffsetY`. And that should be it to accommodate for the bottom-half GUI.

Now that we have the x and y we can check to see if it's inside our pane. If it isn't we can return false to indicate that we haven't processed any click events.
```java
if (x < 0 || x > length || y < 0 || y > height) {
  return false;
}
```
Now we can construct the index of the item in the array.
```java
int index = y * length + x;
```
So first we run some small checks to see if the item we clicked on, is the same as what we expect it to be and if the item isn't invisible.
```java
ItemStack item = items[index].getItem();

if (!item.equals(event.getCurrentItem()) || !item.isVisible()) {
  return false;
}
```
Now that we know for sure that the item is correct, we can run whatever action is specified with this item.
```java
Consumer<InventoryClickEvent> action = items[index].getAction();

if (action != null) {
  action.accept(event);
}

return true;
```
Regardless whether this item has an action or not, we want to return true either way, since, if we return false the system will keep looking for an item which we know for sure isn't there.

Now we have two auto-generated methods which we haven't done yet, `getItems` and `getPanes`. For `getPanes`, you can just return an empty list, since we don't have any panes.
```java
return new ArrayList<>();
```
For `getItems` you want to take your item array and make it into a list.
```java
return Arrays.asList(items);
```

If you'd like to have properties for your pane, such as making it orientable, flippable or rotatable, you can make your class implement the desired Orientable, Flippable or Rotatable interface.

And that's it, if you want to make your pane available with XML, follow the steps below, otherwise you're done.

## XML
Alright to make your pane at least somewhat possible to work with XML we'll first have to register it. You can register your pane like so:
```java
Gui.registerPane("randompane", (instance, element) -> {});
```
The name specified is the name you'll be using inside your XML file, in this case `randompane`. Now you notice that we have to load this thing. I highly recommend you to create a separate method in your class for this, since it gets quite messy inside a lambda quite fast.
```java
static RandomPane load(Object instance, Element element) {

}
```
So first we'll wrap this thing in a try/catch statement with a NumberFormatException (we're not gonna check the values for correct number parsing, although you may do this in production code).
```java
try {

} catch (NumberFormatException exception) {
  exception.printStackTrace();
  return null;
}
```
So inside the try block we'll first have to create our RandomPane, based on the attributes specified in the XML file. Getting an attribute is really simple, just call `getAttribute`.
```java
RandomPane pane = new RandomPane(
  Integer.parseInt(element.getAttribute("length")),
  Integer.parseInt(element.getAttribute("height"))
);
```
Now there is a simple method created which loads a bunch of default values for you, so we're gonna call that now.
```java
Pane.load(pane, instance, element);
```
If you have implemented either Orientable, Flippable or Rotatable, you can now call `Orientable.load`, `Flippable.load` or `Rotatable.load` to directly load the properties that belong to these.

Alright, most stuff is done, however in case we had a `populate` attribute, we'll need to cancel everything that we're gonna do after, so return the pane if that's the case.
```java
if (element.hasAttribute("populate")) {
  return pane;
}
```
Now we need to load all items inside this pane, so we're gonna take a list of children and loop over them.
```java
NodeList childNodes = element.getChildNodes();

for (int i = 0; i < childNodes.getLength(); i++) {
  Node item = childNodes.item(i);
}
```
Now that we have that we need to ensure that our node is indeed an element (nodes and elements slightly differ, but we only care about the elements).
```java
if (item.getNodeType() != Node.ELEMENT_NODE) {
  continue;
}

Element child = (Element) item;
```
Now that we have the element we can add it to our random pane. We can load the item with another internal method, so we don't have to worry about that.
```java
randomPane.addItem(Pane.loadItem(instance, child));
```
And now, outside of the for loop, you can return the pane and you're done.
```java
return pane;
```