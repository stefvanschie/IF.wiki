Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/PIN)

## PIN

Voorbeeldcode voor een PIN-gui. Spelers kunnen hun PIN-code invoeren door op de getalen in het bovenste gedeelte van de gui te klikken.

[[/images/pin.png|Een PIN-gui: een dropper gui met hoofden genummerd één tot en met negen die worden gebruikt om de spelers PIN-code mee in te voeren]]

### Code
```java
DropperGui gui = new DropperGui("PIN");

gui.setOnGlobalClick(event -> event.setCancelled(true));

Label invoer = new Label(03, 3, Font.LIGHT_GRAY);

invoer.setText("123456789", (character, item) -> new GuiItem(item, event -> {
    //player clicked on character
}));

gui.getContentsComponent().addPane(input, Slot.fromXY(0, 0));
```

### XML
```xml
<droppergui title="PIN" onGlobalClick="annuleerKlik">
  <component name="contents">
    <label x="0" y="0" length="3" height="3" font="light_gray" text="123456789" onClick="cijferKlik" />
  </components>
</droppergui>
```