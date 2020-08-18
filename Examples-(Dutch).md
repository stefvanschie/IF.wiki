Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Examples)

## Navigator
```java
Gui gui = new Gui(3, "Navigator");

gui.setOnGlobalClick(event -> event.setCancelled(true));

OutlinePane achtergrond = new OutlinePane(0, 0, 9, 3, Pane.Priority.LOWEST);
achtergrond.addItem(new GuiItem(new ItemStack(Material.BLACK_STAINED_GLASS_PANE)));
achtergrond.setRepeat(true);

gui.addPane(achtergrond);
        
OutlinePane navigatiePaneel = new OutlinePane(3, 1, 3, 1);

ItemStack winkel = new ItemStack(Material.CHEST);
ItemMeta winkelMeta = winkel.getItemMeta();
winkelMeta.setDisplayName("Winkel");
winkel.setItemMeta(winkelMeta);

navigatiePaneel.addItem(new GuiItem(winkel, event -> {
    //navigeer naar de winkel
}));

ItemStack baken = new ItemStack(Material.BEACON);
ItemMeta bakennMeta = baken.getItemMeta();
bakenMeta.setDisplayName("Spawn");
baken.setItemMeta(bakenMeta);

navigatiePaneel.addItem(new GuiItem(baken, event -> {
    //navigeer naar spawn
}));

ItemStack bed = new ItemStack(Material.RED_BED);
ItemMeta bedMeta = bed.getItemMeta();
bedMeta.setDisplayName("Thuis");
bed.setItemMeta(bedMeta);

navigatiePaneel.addItem(new GuiItem(bed, event -> {
    //navigeer naar huis
}));

gui.addPane(navigatiePaneel);
```
![Het navigator GUI zoals geproduceerd door bovenstaand stukje code](https://i.imgur.com/CnfYvqb.png)

## GUI met meerdere pagina's
### Code
```java
Gui gui = new Gui(plugin, 6, "Pagina's!");

PaginatedPane paneel = new PaginatedPane(0, 0, 9, 5);

//pagina één
StaticPane paginaEen = new StaticPane(0, 0, 9, 5);
paginaEen.addItem(new GuiItem(new ItemStack(Material.BONE), event -> event.getWhoClicked().sendMessage("Bot")), 0, 0);
paneel.addPane(0, paginaEen);

//pagina twee
StaticPane paginaTwee = new StaticPane(0, 0, 9, 5);
paginaTwee.addItem(new GuiItem(new ItemStack(Material.GLASS), event -> event.getWhoClicked().sendMessage("Glas")), 0, 0);
paneel.addPane(1, paginaTwee);

//pagina drie
StaticPane paginaDrie = new StaticPane(0, 0, 9, 5);
paginaDrie.addItem(new GuiItem(new ItemStack(Material.BLAZE_ROD), event -> event.getWhoClicked().sendMessage("Blaze stok")), 0, 0);
paneel.addPane(2, paginaDrie);

gui.addPane(paneel);

//pagina selectie
StaticPane terug = new StaticPane(2, 5, 1, 1);
StaticPane vooruit = new StaticPane(6, 5, 1, 1);

terug.addItem(new GuiItem(new ItemStack(Material.ARROW), event -> {
  paneel.setPage(paneel.getPage() - 1);

  if (paneel.getPage() == 0) {
    terug.setVisible(false);
  }

  vooruit.setVisible(true);
  gui.update();
}), 0, 0);

terug.setVisible(false);

vooruit.addItem(new GuiItem(new ItemStack(Material.ARROW), event -> {
  paneel.setPage(paneel.getPage() + 1);

  if (paneel.getPage() == paneel.getPages() - 1) {
    vooruit.setVisible(false);
  }

  terug.setVisible(true);
  gui.update();
}), 0, 0);

gui.addPane(terug);
gui.addPane(vooruit);

gui.show((HumanEntity) sender);
```

### XML
```xml
<gui rows="6" title="Pagina's!">
  <paginatedpane x="0" y="0" length="9" height="5">
    <page>
      <staticpane x="0" y="0" length="9" height="5">
        <item x="0" y="0" id="bone" onLocalClick="botKlik"/>
      </staticpane>
    </page>
    <page>
      <staticpane x="0" y="0" length="9" height="5">
        <item x="0" y="0" id="glass" onLocalClick="glasKlik"/>
      </staticpane>
    </page>
    <page>
      <staticpane x="0" y="0" length="9" height="5">
        <item x="0" y="0" id="blaze_rod" onLocalClick="blazeStokKlik"/>
      </staticpane>
    </page>
  </paginatedpane>
  <staticpane x="2" y="5" length="1" height="1" visible="false">
    <item x="0" y="0" id="arrow" onLocalClick="terugKlik"/>
  </staticpane>
  <staticpane x="6" y="5" length="1" height="1">
    <item x="0" y="0" id="arrow" onLocalClick="vooruitKlik"/>
  </staticpane>
</gui>
```

## Eigen paneel
Een willekeurig paneel die items op een willekeurige plek in het paneel plaatst.

```java
class WillekeurigPaneel extends Pane {

  private final GuiItem[] items;

  public WillekeurigPaneel(int x, int y, int lengte, int hoogte, Priority prioriteit) {
    super(x, y, lengte, hoogte, prioriteit);

    items = new GuiItem[lengte * hoogte];
  }

  @Override
  public void display(Gui gui, Inventory inventaris, PlayerInventory dlspelerInventaris, int paneelOffsetX, int paneelOffsetY, int maximumLengte, int maximumHoogte) {
    for (int index = 0; index < items.length; index++) {
      GuiItem item = items[i];

      if (item == null || !item.isVisible()) {
        continue;
      }

      int x = index % Math.min(lengte, maximumLengte);
      int y = index / Math.min(hoogte, maximumHoogte);

      if (getY() + y + paneelOffsetY >= gui.getRows()) {
      
  gui.setState(Gui.State.BOTTOM);

        if (getY() + y + paneelOffsetY == gui.getRows() + 3) {
          spelerInventaris.setItem(getX() + x + paneelOffsetX, item.getItem());
        } else {
          spelerInventaris.setItem((((getY() + y + paneelOffsetY) - gui.getRows()) + 1) * 9 + (getX() + x + paneelOffsetX), item.getItem());
        }
      } else {
        if (x + paneelOffsetX > 9 || y + paneelOffsetY > inventaris.getSize() / 9) {
          continue;
        }

        inventaris.setItem((getX() + x + paneelOffsetX) * getLength() + getY() + y + paneelOffsetY, item.getItem());
      }
    }
  }

  @Override
  public boolean click(Gui gui, InventoryClickEvent event, int paneelOffsetX, int paneelOffsetY, int maximumLengte, int maximumHoogte) {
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

  public void itemToevoegen(GuiItem item) {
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