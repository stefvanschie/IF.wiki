Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/Navigator-(Dutch))

## Navigator

Example code for a navigator gui. This gui can for example be used to let the player travel to different places.

![The navigator GUI as produced by the above code snippet](https://i.imgur.com/CnfYvqb.png)

### Code

```java
ChestGui gui = new ChestGui(3, "Navigator");

gui.setOnGlobalClick(event -> event.setCancelled(true));

OutlinePane background = new OutlinePane(0, 0, 9, 3, Priority.LOWEST);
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