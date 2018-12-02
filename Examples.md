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
## Build menu (from Building Game)
### XML
```xml
<gui title="Build menu" rows="5">
  <staticpane x="0" y="0" length="9" height="5">
    <item id="red_rose" x="1" y="1" field="particles" onLocalClick="particlesClick">
      <displayname>&amp;aParticles</displayname>
      <lore>
        <line>&amp;7Add particle effects to your build</line>
      </lore>
    </item>
    <item id="hard_clay" x="3" y="1" field="floor" onLocalClick="floorClick">
      <displayname>&amp;aFloor block</displayname>
      <lore>
        <line>&amp;7Change the block on the floor of your plot</line>
      </lore>
    </item>
    <item id="watch" x="5" y="1" field="time" onLocalClick="timeClick">
      <displayname>&amp;aPlot time</displayname>
      <lore>
        <line>&amp;7Change the time that your plot is viewed at</line>
      </lore>
    </item>
    <item id="water_bucket" x="7" y="1" field="rain" onLocalClick="rainClick">
      <displayname>&amp;aToggle rain</displayname>
      <lore>
        <line>&amp;7Toggle rain on your build plot</line>
      </lore>
    </item>
    <item id="feather" x="1" y="2" field="fly-speed" onLocalClick="flySpeedClick">
      <displayname>&amp;aFlight speed</displayname>
      <lore>
        <line>&amp;7Change the speed which you fly at</line>
      </lore>
    </item>
    <item id="skull_item" damage="3" x="3" y="2" field="heads" onLocalClick="headsClick">
      <displayname>&amp;aHeads</displayname>
      <lore>
        <line>&amp;7Get nice heads to decorate your build</line>
      </lore>
    </item>
    <item id="banner" x="5" y="2" field="banners" onLocalClick="bannersClick">
      <displayname>&amp;aBanners</displayname>
    </item>
    <item id="sapling" x="7" y="2" field="biome" onLocalClick="biomeClick">
      <displayname>&amp;aBiomes</displayname>
      <lore>
        <line>&amp;7Change the biome of your plot</line>
      </lore>
    </item>
    <item id="book" x="4" y="3" onLocalClick="closeMenuClick">
      <displayname>&amp;aClose menu</displayname>
      <lore>
        <line>&amp;7Close the options menu</line>
      </lore>
    </item>
  </staticpane>
</gui>
```