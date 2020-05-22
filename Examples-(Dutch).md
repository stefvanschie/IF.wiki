Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Examples)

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