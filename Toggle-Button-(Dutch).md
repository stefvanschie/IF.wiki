Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Toggle-Button)

Een wisselknop wisselt tussen twee staten: ingeschakeld en uitgeschakeld (deze kunnen echter geïnterpreteerd worden hoe je wilt, zoals aan/uit, ja/nee, etc.). Deze twee staten worden gewisseld door op de knop te klikken.

Om zo'n wisselknop te maken roep je de constructor aan:
```java
TogleButton wisselKnop = new ToggleButton(9, 6);
```
Je kan ook programmatisch tussen deze twee opties wisselen door de `toggle` methode aan te roepen.
```java
wisselKnop.toggle();
```
Om te kijken of de wisselknop op dit moment aan of uit staat kan je `isEnabled` aanroepen. Deze retourneert `true` als de wisselknop aan staat en `false` als deze uit staat.
```java
boolean aan = wisselKnop.isEnabled();
```

Je kan er ook voor zorgen dat de speler de knop niet meer kan gebruiken met `allowToggle`.
```java
wisselKnop.allowToggle(false);
```

[[/images/gifs/toggle-button.gif|A GIF showing the functionality of a toggle button]]

## XML
Alles van [Panes](https://github.com/stefvanschie/IF/wiki/Panes-(Dutch)) kan hier ook gebruikt worden.

Een wisselknop maken kan gedaan worden met `togglebutton`.
```xml
<togglebutton x="0" y="0" length="9" width="6"/>
```

### Optionele attributen
Je kan de standaardstaat specificeren met het `enabled`-attribuut en deze op `true` of `false` te zetten.
```xml
<togglebutton x="0" y="0" length="9" height="6" enabled="true"/>
```