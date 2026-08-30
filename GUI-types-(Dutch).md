Talen: [[Engels (English)|https://github.com/stefvanschie/IF/wiki/GUI-types]]

Om te zien hoe een kist-gui werkt, zie de [[GUI|https://github.com/stefvanschie/IF/wiki/GUI-(Dutch)]] pagina; die pagina is ook een goede introductie voor guis in het algemeen.

IF ondersteunt verschillende soorten guis die getoond kunnen worden aan spelers. Met deze werken is echter iets anders dan normale kist-guis. Kisten hebben al hun slots in een rooster waar we gebruik van maken, omdat de panelen die we plaatsen functioneren op dit rooster. Echter hebben niet alle soorten guis een roostervorm. Hierom is een component-systeem gemaakt om dit op te lossen. Een enkele gui is opgesplitst in meerde gui-componenten die een soort 'mini gui' vormen. Een gui-component kan panelen en items hebben, net zoals een kistgui, maar representeert maar een klein gedeelte van de gehele gui. Verschillende gui-componenten functioneren ook onafhankelijk, dus panelen in verschillende gui-componenten kunnen bijvoorbeeld niet over elkaar heen vallen. Elk gui-component kan opgeroepen worden in de gui. Verschillende guis hebben verschillende gui-componenten met verschillende groottes, dus hier beneden is een overzicht van de gui-componenten voor elk soort gui. Nadat je zo'n gui-component hebt opgeroepen kan je hier panelen aan toevoegen net zoals met een gewone gui.

Er zijn echter soorten guis die, ondanks dat ze geen kisten zijn, nog steeds hun slots in een rooster hebben. Deze noemen we "samengevoegde guis". Deze guis zijn een gui en gui-component in één en werken exact hetzelfde als een kist-gui. Ze voegen ook de spelerinventaris en gewone inventaris samen op dezelfde manier als kisten. De soorten guis waarvoor dit het geval is zijn vaten, enderkisten en shulkerdozen. Het enige verschil tussen dezen en de kist is dat je niet het aantal rijen kan specificeren; deze zullen altijd drie rijen boven hebben (gecombineerd met de spelerinventaris is dit zeven rijen in totaal). Dit betekent ook dat je de hoeveelheid rijen niet later kan aanpassen zoals bij de kist-gui.

Deze guis creëren is eenvoudig:
```java
BarrelGui vatGui = new BarrelGui("Mijn vat");
EnderChestGui enderkistGui = new EnderChestGui("Mijn enderkist");
ShulkerBoxGui shulkerdoosGui = new ShulkerBoxGui("Mijn shulkerdoos");
```
Omdat dit het enige praktische verschil is tussen dezen en een kist-gui, worden dezen niet verder besproken.

Elk gui dat niet een samengevoegde gui is heeft een `getPlayerGuiComponent` die een gui-component geeft voor de spelerinventaris. Omdat dit hetzelfde is voor elk niet-samengevoegde gui, zullen we deze niet behandelen. Guis kunnen gemaakt worden door de constructor aan te roepen. Elk soort gui bevindt zich een een klasse genaamd `SoortGui`, waar `Soort` de (Engelse) naam is van het soort gui.

### Aambeeld
Het aambeeld-gui heeft drie gui-componenten: eerste item, tweede item en resultaat die kunnen worden opgeroepen via `getFirstItemComponent`, `getSecondItemComponent` en `getResultComponent`. Al deze gui-componenten bevatten precies één slot.

![De rode rand toont het eerste-itemcomponent; de blauwe rand toont het tweede-itemcomponent; de groene rand toont het resultaat-component](https://i.imgur.com/f0KVmOR.png)

Het aambeeld-gui ondersteunt ook een `getRenameText`, die de tekst die op dit moment in het aambeeld is getypet retourneert. Als de invoer voor de naam wordt veranderd kan je dit detecteren doormiddel van `setOnNameInputChanged`.
```java
AnvilGui gui = new AnvilGui("Aambeeld");
gui.setOnNameInputChanged(nieuweNaam -> {
  //codering om uit te voeren als de naaminvoer verandert
});
```

De indicator die aangeeft hoeveel de uitvoering kost kan worden aangepast met `setCost`. Houd er rekening mee dat dit alleen visueel is, er zal nooit ervaring van de speler worden weggenomen.

### Baken
Het baken-gui heeft één gui-component: betaalitem die kan worden opgeroepen via `getPaymentItemComponent`. Dit gui-component bevat één slot.

![De rode rand toont het betaalitem-component](https://i.imgur.com/ghMstRW.png)

In tegenstelling tot alle andere guis, baken-guis hebben geen naam en je kan ze dus ook geen naam geven. Om een bakengui te maken, roep de constructor aan zonder argumenten.

### Hoogoven, oven en roker
De hoogoven-, oven- en roker-gui werken identiek. Elke heeft drie gui-componenten: ingrediënt, brandstof en uitkomst die kunnen worden opgeroepen via `getIngredientComponent`, `getFuelComponent` en `getOuputComponent`. Al deze gui-componenten hebben één slot.

![De rode rand toont het ingrediënt-component; de blauwe rand toont het brandstof-component; de groene rand toont het uitkomst-component](https://i.imgur.com/H03TOGl.png)

### Brouwstandaard
De brouwstandaard heeft vijf gui-componenten: eerste fles, tweede fles, derde fles, drankingrediënt en blazepoeder die kunnen worden opgeroepen via `getFirstBottleComponent`, `getSecondBottleComponent`, `getThirdBottleComponent`, `getPotionIngredientComponent` en `getBlazePowderComponent`. Al deze gui-componenten hebben één slot.

![De rode rand toont het eerste-flescomponent; de blauwe rand toont het tweede-flescomponent; de groene rand toont het derde-flescomponent; de gele rand toont het drankingrediënt-component; de paarse rand toont het blazepoeder-component](https://i.imgur.com/36khnHo.png)

### Kartografietafel
De kartografietafel heeft drie gui-componenten: kaart, papier en uitkomst die kunnen worden opgeroepen via `getMapComponent`, `getPaperComponent` en `getOuputComponent`. Al deze gui-componenten hebben één slot.

![De rode rand toont het kaartcomponent; de blauwe rand toont het papiercomponent; de groene rand toont het uitkomstcomponent](https://i.imgur.com/0Md2A86.png)

### Werkbank
De werkbank heeft twee gui-componenten: invoer en uitkomst die kunnen worden opgeroepen via `getInputComponent` en `getOuputComponent`. De invoer heeft een drie-bij-drie gebied van slots en de uitkomst heeft één slot.

![De rode rand toont het invoercomponent; de blauwe rand toont het uitkomstcomponent](https://i.imgur.com/8fPtLbQ.png)

### Dispenser en dropper
De dispenser en dropper werken identiek. Elk heeft één gui-component: inhoud die kan worden opgeroepen via `getContentsComponent`. Deze heeft een drie-bij-drie gebied van slots.

![De rode rand toont het inhoud-component](https://i.imgur.com/n59HEbM.png)

### Betoveringstafel
De betoveringstafel heeft één gui-component: invoer die kan worden opgeroepen via `getInputComponent`. Deze heeft één slot.

![De rode rand toont het invoercomponent](https://i.imgur.com/e0ZiA5g.png)

### Slijpsteen
De slijpsteen heeft twee gui-componenten: items en resultaat die kunnen worden opegroepen via `getItemsComponent` en `getResultComponent`. De eerste heeft een één-bij-twee gebied van slots en de tweede heeft één slot.

![De rode rand toont het items-component; de blauwe rand toont het resultaatcomponent](https://i.imgur.com/Rvjnk9c.png)

### Trechter
De trechter heeft één gui-component: slots die kan worden opgeroepen via `getSlotsComponent`. Deze heeft een vijf-bij-één gebied van slots.

![De rode rand toont het slots-component](https://i.imgur.com/7Qhm2tz.png)

### Handelaar
De handelaar heeft één gui-component: input die kan worden opgeroepen via `getInputComponent`. Deze heeft een twee-bij-één gebied van slots.

![De rode rand toont het input-component](https://i.imgur.com/JtaxLJv.png)

Je kan ook ruilen aan de handelaar toevoegen via `addTrade`. Deze ruil kan eventueel ook een korting hebben door aan te geven hoeveel korting deze ruil heeft. Bijvoorbeeld, als een item van vijf naar twee stuks is afgeprijsd, is de korting drie.
Je kan ook de ervaring en niveau van een handelaar aanpassen, via `setExperience` en `setLevel`. De ervaring wordt getoond in een balk aan de bovenkant. Houd er rekening mee dat de hoeveelheid ervaring een handelaar kan hebben verschilt afhankelijk van het niveau van de handelaar. Als een handelaar geen ruilen heeft, zal de ervaringsbalk niet worden getoond. Het niveau wordt tekstueel getoond aan het einde van de titel van de gui en bepaalt hoeveel ervaring kan worden gespecificeerd.

### Moderne smeedstafel
_De moderne smeedstafel is alleen beschikbaar vanaf Minecraft versie 1.19.4._

De moderne smeedstafel heeft twee gui-componenten: de invoer en het resultaat die kunnen worden opgeroepen via `getInputComponent` en `getResultComponent`. Het invoercomponent bestaat uit een gebied van drie-bij-één slots. Het resultaatcomponent bestaat uit één slot.

[[/images/modern-smithing-table.png|Het rode gebied toont het invoercomponent; het blauwe gebied toont het resultaatcomponent.]]

### Klassieke smeedstafel
_De klassieke smeedstafel is alleen beschikbaar vanaf Minecraft versie 1.16 tot en met 1.19.4. Voor hogere versies, gebruik de [moderne smeedstafel](https://github.com/stefvanschie/IF/wiki/GUI-types-%28Dutch%29#moderne-smeedstafel)_.

De klassieke smeedstafel heeft drie gui-componenten: eerste item, tweede item en resultaat die kunnen worden opgeroepen via `getFirstItemComponent`, `getSecondItemComponent` en `getResultComponent`. Deze hebben allemaal één slot.

![De rode rand toont het eerste-item-component; de blauwe rand toont het tweede-item-component; de groene rand toont het resultaatcomponent](https://i.imgur.com/ngNfaVa.png)

### Steenzaag
De steenzaag heeft twee gui-componenten: invoer en resultaat die kunnen worden opgeroepen via `getInputComponent` en `getResultComponent`. Deze hebben beiden één slot.

![De rode rand toont het invoercomponent; de blauwe rand toont het resultaatcomponent](https://i.imgur.com/sL5mX09.png)

### Vervaardigingsmachine
_De vervaardigingsmachine is alleen beschikbaar in Minecraft versie 1.20.3 en hoger._

De vervaardigingsmachine heeft één gui-component: invoer, die kan worden aangeroepen via `getInputComponent`. De invoer bestaat uit een gebied van drie-bij-drie slots.

[[/images/crafter.png|Het rode gebied toont het invoercomponent.]]

### Weefgetouw
Het weefgetouw heeft vier componenten: banier, kleurstof, patroon en uitkomst die kunnen worden aangeroepen via `getBannerComponent`, `getDyeComponent`, `getPatternComponent` en `getOutputComponent`. Deze hebben alle vier één slot.

[[/images/loom.png|Het rode gebied toont het baniercomponent; het blauwe gebied toont het kleurstofcomponent; het groene gebied toont het patrooncomponent; en het gele gebied toont het uitkomstcomponent]]

## XML
Er zijn twee manieren om de soort gui te veranderen wanneer je met XML werkt. De eerste optie is om niet het soort gui te specificeren in het XML-bestand, maar dit te specificeren wanneer je het XML-bestand laadt. In dit geval wordt het soort gui waarmee je het XML-bestand laadt het soort gui dat wordt gebruikt. Bijvoorbeeld, een XML-bestand laden via `CraftingTableGui.load` zal een gui van een werkbank maken. De tweede optie is om het soort gui in het XML-bestand te specificeren. Dit kan gedaan worden door het `type`-attribuut toe te voegen aan de `XML`-tag. Dit bepaald welk soort gui het XML-bestand representeert.
```xml
<gui title="Mijn kartografietafel" type="cartography-table" />
```
Zowel het soort in het XML-bestand als in de codering specificeren is ook toegestaan, maar je kan geen XML-bestand zonder type inladen via `Gui.load`: tenminste één van de opties moet aanwezig zijn.

Om een specifiek gui-component te gebruiken in een XML-bestand moet je een nieuwe tag aan het `gui`-element toevoegen. Deze `tag` moet `component` heten en moet een `naam`-attribuut hebben die de naam van het guicomponent specificeert. De componentnamen zijn op dezelfde manier geschreven als op deze pagina met streepjes in plaats van spaties.
```xml
<gui title="Mijn betoveringstafel" type="enchanting-table">
  <component name="input">
    <staticpane x="0" y="0" length="2" height="1" />
  </component>
</gui>
```