Languages: [Dutch (Nederlands)](https://github.com/stefvanschie/IF/wiki/Updating-from-previous-versions-(Dutch))

Here's a list of API breaking changes which have been introduced which requires changing when updating to a newer version. Do note that if you update from multiple versions ago, you'll need to follow all steps for every update in between as well (e.g. when updating from 0.1.0 to 0.3.0 you'd need to follow both the steps in 0.2.0 and 0.3.0).

## 0.2.0

Every XML attribute previously called `onClick` now needs to be called `onLocalClick`. Also all method calls previously named `setOnClick` have been renamed to `setOnLocalClick`.

## 0.3.0

GuiLocation is completely removed. All instances where this class was used are now replaced by constructors which take in two integers, instead of one GuiLocation. Pane has been moved from `pane.util` to `pane`. x and y for panes are no longer mandatory; while currently existing code continues to work, you might want to change your custom panes to accept this behavior as well. Custom panes that are flippable, orientable or rotatable can now use the provided interfaces for this.

## 0.3.2

Every pane now needs a clear method. This method should clear any panes/items added to the pane. If your pane doesn't have items/panes, you can simply keep this method empty.

## 0.4.0

The display and click methods have been updated with the display method having an additional Gui and PlayerInventory parameter and the click method having an additional Gui parameter.
Inside Gui, onLocalClick was renamed to onTopClick with the same holding true for XML. Inside the panes onLocalClick was changed to onClick, same for XML.

## 0.6.0

In `Pane` `setOnLocalClick` has been changed to `setOnClick`. When adding a custom property, `registerProperty` should be used instead of adding to `getPropertyMappings`. The methods to retrieve a callback (`getOnClose`, `getAction`, `getOnTopClick`, etc.) have been replaced with a method that directly calls the callback with error handling functionality.

## 0.7.0

In `GuiItem` the `copy` method now also copies the internal `UUID`.