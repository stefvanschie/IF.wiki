**This page is WIP**

For how a chest gui works, please see [[GUI]]; that page is also a good introduction to GUIs overall.

IF supports a variety of different types of guis, which can be shown to players. Working with these is slightly differently than a normal chests gui, however. Chests have all their item slots aligned in a grid, which we make use of, since the panes we place function on this grid. Yet, not all types of guis have a grid layout, which creates an issue. Hence a component system has been made to solve this. A single gui is split up into multiple inventory components which act as a 'mini gui'. An inventory component can have panes and items, similar to a chest gui, but only represents a part of the entire gui. Different inventory components also function independently, so panes in different inventory components cannot, for example, overlap each other. Each inventory component can be accessed via a getter in that gui. Different guis have different inventory components with different size, so below an overview is shown with the inventory components for each gui type. After accessing such an inventory component, you can add panes to it, just like you'd do with a regular gui.

There are types of guis, however, that despite not being chests, still have their slots in a grid, which we refer to as "merged inventories". These guis act as gui and inventory component in one and work exactly the same as a chest gui. They also merge the player inventory and top inventory together in the same way as chests. The types of guis for which this is the case are barrels, ender chests and shulker boxes. The only difference between these and the chest is that you cannot specify the amount of rows they have; these will always have three top rows (combined with the bottom inventory this would be seven rows in total). This also means that you can't re-adjust the amount of rows unlike the chest gui.

Creating these guis is straightfroward:
```java
BarrelGui barrelGui = new BarrelGui("My barrel");
EnderChestGui enderChestGui= new EnderChestGui("My ender chest");
ShulkerBoxGui shulkerBoxGui = new ShulkerBoxGui("My shulker box");
```
Since this is the only practical difference between these and a chest gui, we will not consider these further down the page.

Each gui that is not a merged gui has a `getPlayerInventoryComponent` which represents an inventory component for the player inventory. Since this is the same across all non-merged guis, we will not discuss this for each individual gui type.
Guis can be constructed by calling their constructor. Each gui type resides in a class named `TypeGui`, where `Type` is the type of the gui.

## Anvil
The anvil gui has three inventory components: first item, second item and result which can be accessed via `getFirstItemComponent`, `getSecondItemComponent` and `getResultComponent` respectively. All of these inventory components represent exactly one item.

![The red border shows the first item component; the blue border shows the second item component; the green border shows the result component](https://i.imgur.com/f0KVmOR.png)

The anvil gui also supports a `getRenameText`, which returns the text currently typed in the name text field of the gui.

## Beacon
The beacon gui has one inventory component: payment item which can be accessed via `getPaymentItem`. This inventory component represents one item.

![The red border shows the payment item component](https://i.imgur.com/ghMstRW.png)

Unlike all other guis, beacon guis do not have a name, so you cannot set a name for them either. To create a beacon gui instead, simply call heir constructor without any arguments.

## Blast furnace, furnace and smoker
The blast furnace, furnace and smoker gui work identically. Each have three inventory components: ingredient, fuel and output which can be accessed via `getIngredientComponent`, `getFuelComponent` and `getOutputComponent`. All of these inventory components represent one item.

![The red border shows the ingredient component; the blue border shows the fuel component; the green border shows the output component](https://i.imgur.com/H03TOGl.png)

## Brewing stand
The brewing stand has five inventory components: first bottle, second bottle, third bottle, potion ingredient and blaze powder which can be accessed via `getFirstBottleComponent`, `getSecondBottleComponent`, `getThirdBottleComponent`, `getPotionIngredientComponent` and `getBlazPowderComponent`. All of these inventory components represent one item.

![The red border shows the first bottle component; the blue border shows the second bottle component; the green border shows the third bottle component; the yellow border shows the potion ingredient component; the purple border shows the blaze powder component](https://i.imgur.com/36khnHo.png)