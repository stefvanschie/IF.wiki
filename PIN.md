Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/PIN-(Dutch))

## PIN

Example code for a PIN gui. Players can enter their PIN code by clicking on the numbers in the top part of the gui.

[[/images/pin.png|A PIN gui, showing a dropper-based gui with the heads numbered one through nine to be used as input for the player's PIN]]

### Code
```java
DropperGui gui = new DropperGui("PIN");

gui.setOnGlobalClick(event -> event.setCancelled(true));

Label input = new Label(3, 3, Font.LIGHT_GRAY);

input.setText("123456789", (character, item) -> new GuiItem(item, event -> {
    //player clicked on character
}));

gui.getContentsComponent().addPane(input, Slot.fromXY(0, 0));
```

### XML
```xml
<droppergui title="PIN" onGlobalClick="cancelClick">
  <component name="contents">
    <label x="0" y="0" length="3" height="3" font="light_gray" text="123456789" onClick="characterClick" />
  </components>
</droppergui>
```