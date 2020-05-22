Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/Examples-(Dutch))

## Multi-page GUI
### Code
```java
Gui gui = new Gui(plugin, 6, "Pages!");

PaginatedPane pane = new PaginatedPane(0, 0, 9, 5);

//page one
StaticPane pageOne = new StaticPane(0, 0, 9, 5);
pageOne.addItem(new GuiItem(new ItemStack(Material.BONE), event -> event.getWhoClicked().sendMessage("Bone")), 0, 0);
pane.addPane(0, pageOne);

//page two
StaticPane pageTwo = new StaticPane(0, 0, 9, 5);
pageTwo.addItem(new GuiItem(new ItemStack(Material.GLASS), event -> event.getWhoClicked().sendMessage("Glass")), 0, 0);
pane.addPane(1, pageTwo);

//page three
StaticPane pageThree = new StaticPane(0, 0, 9, 5);
pageThree.addItem(new GuiItem(new ItemStack(Material.BLAZE_ROD), event -> event.getWhoClicked().sendMessage("Blaze rod")), 0, 0);
pane.addPane(2, pageThree);

gui.addPane(pane);

//page selection
StaticPane back = new StaticPane(2, 5, 1, 1);
StaticPane forward = new StaticPane(6, 5, 1, 1);

back.addItem(new GuiItem(new ItemStack(Material.ARROW), event -> {
  pane.setPage(pane.getPage() - 1);

  if (pane.getPage() == 0) {
    back.setVisible(false);
  }

  forward.setVisible(true);
  gui.update();
}), 0, 0);

back.setVisible(false);

forward.addItem(new GuiItem(new ItemStack(Material.ARROW), event -> {
  pane.setPage(pane.getPage() + 1);

  if (pane.getPage() == pane.getPages() - 1) {
    forward.setVisible(false);
  }

  back.setVisible(true);
  gui.update();
}), 0, 0);

gui.addPane(back);
gui.addPane(forward);

gui.show((HumanEntity) sender);
```
### XML
```xml
<gui rows="6" title="Pages!">
  <paginatedpane x="0" y="0" length="9" height="5">
    <page>
      <staticpane x="0" y="0" length="9" height="5">
        <item x="0" y="0" id="bone" onLocalClick="boneClick"/>
      </staticpane>
    </page>
    <page>
      <staticpane x="0" y="0" length="9" height="5">
        <item x="0" y="0" id="glass" onLocalClick="glassClick"/>
      </staticpane>
    </page>
    <page>
      <staticpane x="0" y="0" length="9" height="5">
        <item x="0" y="0" id="blaze_rod" onLocalClick="blazeRodClick"/>
      </staticpane>
    </page>
  </paginatedpane>
  <staticpane x="2" y="5" length="1" height="1" visible="false">
    <item x="0" y="0" id="arrow" onLocalClick="backwardClick"/>
  </staticpane>
  <staticpane x="6" y="5" length="1" height="1">
    <item x="0" y="0" id="arrow" onLocalClick="forwardClick"/>
  </staticpane>
</gui>
```