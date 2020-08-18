Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/Examples-(Dutch))

## Navigator
```java
Gui gui = new Gui(3, "Navigator");

gui.setOnGlobalClick(event -> event.setCancelled(true));

OutlinePane background = new OutlinePane(0, 0, 9, 3, Pane.Priority.LOWEST);
background.addItem(new GuiItem(new ItemStack(Material.BLACK_STAINED_GLASS_PANE)));
background.setRepeat(true);

gui.addPane(background);
        
OutlinePane navigationPane = new OutlinePane(3, 1, 3, 1);

ItemStack shop = new ItemStack(Material.CHEST);
ItemMeta shopMeta = shop.getItemMeta();
shopMeta.setDisplayName("Shop");
shop.setItemMeta(shopMeta);

navigationPane.addItem(new GuiItem(shop, event -> {
    //navigate to the shop
}));

ItemStack beacon = new ItemStack(Material.BEACON);
ItemMeta beaconMeta = beacon.getItemMeta();
beaconMeta.setDisplayName("Spawn");
beacon.setItemMeta(beaconMeta);

navigationPane.addItem(new GuiItem(beacon, event -> {
    //navigate to spawn
}));

ItemStack bed = new ItemStack(Material.RED_BED);
ItemMeta bedMeta = bed.getItemMeta();
bedMeta.setDisplayName("Home");
bed.setItemMeta(bedMeta);

navigationPane.addItem(new GuiItem(bed, event -> {
    //navigate to home
}));

gui.addPane(navigationPane);
```
![The navigator GUI as produced by the above code snippet](https://i.imgur.com/CnfYvqb.png)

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

## Custom Pane
A random pane which adds items at a random position into the pane.

```java
class RandomPane extends Pane {

  private final GuiItem[] items;

  public RandomPane(int x, int y, int length, int height, Priority priority) {
    super(x, y, length, height, priority);

    items = new GuiItem[length * height];
  }

  @Override
  public void display(Gui gui, Inventory inventory, PlayerInventory playerInventory, int paneOffsetX, int paneOffsetY, int maxLemgth, int maxHeight) {
    for (int i = 0; i < items.length; i++) {
      GuiItem item = items[i];

      if (item == null || !item.isVisible()) {
        continue;
      }

      int x = index % Math.min(length, maxLength);
      int y = index / Math.min(height, maxHeight);

      if (getY() + y + paneOffsetY >= gui.getRows()) {
      
  gui.setState(Gui.State.BOTTOM);

        if (getY() + y + paneOffsetY == gui.getRows() + 3) {
          playerInventory.setItem(getX() + x + paneOffsetX, item.getItem());
        } else {
          playerInventory.setItem((((getY() + y + paneOffsetY) - gui.getRows()) + 1) * 9 + (getX() + x + paneOffsetX), item.getItem());
        }
      } else {
        if (x + paneOffsetX > 9 || y + paneOffsetY > inventory.getSize() / 9) {
          continue;
        }

        inventory.setItem((getX() + x + paneOffsetX) * getLength() + getY() + y + paneOffsetY, item.getItem());
      }
    }
  }

  @Override
  public boolean click(Gui Gui, InventoryClickEvent event, int paneOffsetX, int paneOffsetY, int maxLength, int maxHeight) {
    ItemStack itemStack = event.getCurrentItem();

    if (itemStack == null) {
      return false;
    }

    GuiItem item = findMatchingItem(Arrays.asList(items), itemStack);

    if (item == null) {
      return false;
    }

    item.callAction(event);

    return true;
  }

  public void addItem(GuiItem item) {
    items[ThreadLocalRandom.current().nextInt(items.length)] = item;
  }

  @Override
  public Collection<GuiItem> getItems() {
    return Arrays.asList(items);
  }

  @Override
  public Collection<Pane> getPanes() {
    return new ArrayList<>();
  }

  @Override
  public void clear() {}
}
```