Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Cycle-Button)

De roteerknop roteert door verschillende panelen in een cyclus wanneer er op wordt geklikt om de gewenste optie aan te geven. Dit werkt anders dan een normale knop. Bij een normale knop klik je erop om een actie uit te voeren; met een roteerknop klik je erop om naar de volgende optie te roteren.

Je kan een roteerknop creëren door de constructor aan te roepen.
```java
CycleButton roteerKnop = new CycleButton(9, 6);
```
Je kan dan een nieuwe optie aan de lijst toevoegen door `addPane` erop aan te roepen en het paneel te specificeren die je als optie wilt zien.
```java
roteerKnop.addPane(mijnPaneel);
```
Als je handmatig naar de volgende optie wilt roteren, kan je `cycle` aanroepen.
```java
roteerKnop.cycle();
```

[[/images/gifs/cycle-button.gif|A gif of a cycle button]]

## XML
Alles dat in [Panelen](https://github.com/stefvanschie/IF/wiki/Panes-(Dutch)) is getoond kan ook hier gebruikt worden.

Je kaan een roteerknop creëren door het `cyclebutton`-element te gebruiken.
```xml
<cyclebutton x="0" y="0" length="9" height="6"/>
```
Hierin kan he de verschillende panelen specificeren die gebruikt moeten worden als opties. De volgorde van de panelen in het XML-bestand is hetzelfde als in de roteerknop.
```xml
<cyclebutton x="0" y="0" length="9" height="6">
  <staticpane x="0" y="0" length="9" height="6"/>
</cyclebutton>
```