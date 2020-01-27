Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Custom-Panes)

Je kan ook je eigen panelen maken als je denkt dat de bestaande panelen niet goed werken voor de inventaris die jij wilt maken. Je eigen panelen maken kan lastig zijn, dus hier wordt dit stap voor stap uitgelegd. Je kan ook kijken hoe de ingebouwde panelen in dit framework werken.

Als voorbeeld ga ik laten zien hoe je een `RandomPane` maakt. Je kan aan dit paneel items toevoegen en dan worden ze op een willekeurige plek getoond. We maken eerst een class genaamd `RandomPane` en zorgen dat deze `Pane`, de standaard klasse voor elk paneel, extends.
```java
class RandomPane extends Pane {}
```
Nu moet je een aantal functies en een constructor toevoegen. Laat je IDE de functies en de constructor met de prioriteit genereren. Voor nu kan je alles zo laten als het is.

We zullen ergens de items moeten bewaren wanneer je ze aan het paneel toevoegd, dus hier gaan we een array voor maken.
```java
final GuiItem[] items;
```
Nu moeten we het paneel initialiseren wanneer we een nieuw `RandomPane` maken, dus ga naar de constructor onder de `super` aanroep (als je IDE deze niet heeft gemaakt moet je deze zelf toevoegen, deze moet er zijn) initialiseer de array met de grootte van het paneel. De grootte van het paneel is de lengte vermenigvuldigt met de hoogte.
```java
items = new GuiItem[lengte * hoogte];
```
Nu maken we een functie om een item toe te voegen die op een willekeurige plek in onze array wordt geplaatst.
```java
void itemToevoegen(GuiItem item) {
    items[ThreadLocalRandom.current().nextInt(items.length)] = item;
}
```
Dit voegt het item op een willekeurige plek in ons paneel toe (het is mogelijk dat een item een ander overschrijft, maar dat laten we zo in deze tutorial). We laten het hierbij voor onze eigen functionaliteit voor deze tutorial, maar je kan natuurlijk meer functies hier aan toevoegen om te doen wat je wilt.

Nu moeten we aangeven hoe we deze array van items gaan tonen. Ga naar je `display` method en haal de `super` aanroep weg. Nu gaan we items toevoegen in de juiste plek in de inventaris. Houd er rekening mee dat items die onzichtbaar zijn en items die buiten de GUI zijn, niet getoond moeten worden.

We beginnen met door onze array heen te gaan en bij te houden op welke plek in de array we zijn.
```java
for (int index = 0; index < items.length; index++) {

}
```
Hierin willen we het item nemen waar we zijn en kijken of het bestaat en niet onzichtbaar is.
```java
GuiItem item = items[index];

if (item == null || !item.isVisible()) {
    continue;
}
```
Nu moeten we de juiste x en y coordinaten bereken gebaseerd op onze index. Dit kunnen we doen met behulp van de deel- en modulusoperator.
```java
int x = index % Math.min(length, maximumLengte);
int y = index / Math.min(height, maximumHoogte);
```
Nu willen we kijken of deze locatie binnen de GUI is. Houd er rekening mee dat je de paneel-offset moet toevoegen voor elk item.
```java
if (x + paneelOffsetX > 9 || y + paneelOffsetY > inventaris.getSize() / 9 + 4) {
    continue;
}
```
Nu we aan alle criteria voldoen kunnen we het item in het paneel plaatsen.
```java
inventory.setItem((start.getX() + x + paneelOffsetX) * getLength() + y + paneelOffsetY, item.getItem());
```
Echter kan ons item ook onder de initiële inventaris in de onderste helft terecht komen dat wordt gerepresenteerd door de `PlayerInventory`. Eerst moeten we controleren of ons y-coördinaat buiten de initiële inventaris is.
```java
if (start.getY() + y + paneelOffsetY >= gui.getRows()) {

}
```
Je kan hier een `else`-blok aan hangen en de code die we hiervoor hebben geschreven daar in stoppen, want als we niet in de onderste helft zijn, kunnen we het item in de bovenste helft plaatsen.

In dit `if`-blok moeten we eerst het volgende aanroepen.
```java
gui.setState(Gui.State.BOTTOM);
```
Dit laat ons GUI weten dat we in de onderste helft zijn en het zal nu de spelers' inventarissen onthouden en legen. Roep **niet** `gui.setState(Gui.State.TOP)` aan wanneer je iets in de bovenste helft van de inventaris stopt. Het framework regelt de bovenste helft zelf.

Helaas voor ons is de nummering in de onderste helft van de inventaris iets lastiger om mee te werken. De eerste rij is de hotbar, met rij één tot en met drie de inventaris van de speler van boven naar beneden. Eerst gaan we kijken of ons item in de hotbar geplaatst moet worden.
```java
if (start.getY() + y + paneelOffsetY == gui.getRows() + 3) {

} else {

}
```
In het `if`-blok kunnen we dan het item op de coördinaten `start.getX() + x + paneelOffsetX` plaatsen. Omdat de y hier nul is, kunnen we dat gedeelte helemaal negeren. In het `else`-blok kunnen we de juiste positie als volgt berekenen `(((start.getY() + y + paneelOffsetY) - gui.getRows()) + 1) * 9 + (start.getX() + x + paneelOffsetX)`

Nu zijn we klaar met het `display`-gedeelte dus nu moeten we naar het uitvoeren van klikken gaan. Ga naar de `click` functie en verwijder de `super` aanroep. De `click`-functie is makkelijker, omdat we al gegevens van de item hebben die we kunnen gebruiken.

Eerst kijken we of we wel op een item hebben geklikt.
```java
ItemStack item = event.getCurrentItem();

if (item == null) {
    return false;
}
```
Bij het aangeven van `false` wordt aangegeven dat jij het gewenste item niet hebt gevonden, zodat de code die deze functie heeft aangeroepen kan zoeken naar het volgende item. Bij het aangeven van `true` wordt ervan uitgegaan dat jij het item hebt gevonden en wordt gestopt met zoeken.

Nu moeten we het item vinden op basis van interne gegevens. Dit kan gemakkelijk met `findMatchingItem`.
```java
GuiItem item = findMatchingItem(Arrays.asList(items), itemStack);
```
Nu gaan we kijken of ons item ook daadwerkelijk was gevonden.
```java
if (item == null) {
    return false;
}
```
Nu we het juiste item hebben gevonden, kunnen we de code die hier aan vast hangt aanroepen.
```java
item.getAction().accept(event);

return true;
```
Nu zijn we klaar met de `click`-functie, maar we hebben nog twee functies waar we nog niets mee hebben gedaan: `getItems` and `getPanes`. Voor `getPanes` kan je een lege lijst teruggeven, aangezien we geen panelen hebben.
```java
return new ArrayList<>();
```
Voor `getItems` wil je van je item array een lijst maken.
```java
return Arrays.asList(items);
```
Als je wilt dat je paneel eigenschappen heeft voor bijvoorbeeld oriëntatie of draaien kan je jouw klasse de juiste interface laten implementeren.

En dan ben je nu klaar. Als je je paneel met XML wilt laten werken kan je nog de stappen hieronder volgen.

## XML
Om je paneel te laten werken met XML moeten we deze eerst registreren. Je kan je paneel als volgt registreren.
```java
Gui.registerPane("randompaneel", (instance, element) -> {});
```
De naam is gespecificeerd is de naam die je gaat gebruiken in het XML-bestand, in dit geval `randompaneel`. Nu moeten we dit paneel laden. Ik raad je aan om een losse functie te maken in je klasse hiervoor, omdat dit snel chaotisch wordt in een lambda.
```java
static RandomPane load(Object instance, Element element) {

}
```
Nu moeten we dit eerst in een try/catch-blok stoppen met een `NumberFormatException` (we gaan niet kijken voor de juiste getallen, maar je kan dit doen in je echte functie).
```java
try {

} catch (NumberFormatException exceptie) {
    exceptie.printStackTrace();
    return null;
}
```
In het `try`-blok moeten we eerst ons `RandomPane` maken gebaseerd op de attributen in het XML-bestand. Een attribuut opvragen is heel makkelijk, roep gewoon `getAttribute` aan op je element.
```java
RandomPane paneel = new RandomPane(
    Integer.parseInt(element.getAttribute("lengte")),
    Integer.parseInt(element.getAttribute("hoogte"))
);
```
Er is een makkelijke functie die een aantal standaardwaarden voor je inlaadt dus die gaan we nu aanroepen.
```java
Pane.load(paneel, instance, element);
```
Als je `Orientable`, `Flippable` of `Rotatable` hebt geïmplementeerd kan je voor deze hun respectieve `load`-functie aanroepen om die attributen in te laden.

Het grootste gedeelte is gedaan, maar in het geval dat we een `populate`-attribuut hebben moeten we alles negeren dat we hierna gaan doen, dus we gaan het paneel teruggeven als dat zo is.
```java
if (element.hasAttribute("populate")) {
    return paneel;
}
```
Nu moeten we alle items in dit paneel inladen, dus gaan we een lijst van de kinderen nemen en hier doorheen gaan.
```java
NodeList kinderNodes = element.getChildNodes();

for (int index = 0; index < kinderNodes.getLength(); index++) {
    Node item = kinderNodes.item(index);
}
```
Nu we dat hebben moeten we eerst kijken of ons element inderdaad een element is (nodes en elementen zijn iets anders, maar wij zijn alleen geïnteresseerd in de elementen).
```java
if (item.getNodeType() != Node.ELEMENT_NODE) {
    continue;
}

Element kind = (Element) item;
```
Dit element kunnen we aan ons paneel toevoegen. Het item kunnen we inladen met een interne functie, dus daar hoeven we geen rekening mee te houden.
```java
paneel.itemToevoegen(Pane.loadItem(instance, kind));
```
En nu buiten het `for`-blok kan je het paneel teruggeven en ben je klaar.
```java
return paneel;
```