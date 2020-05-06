Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Font)

Een font is een groep tekens met een specific thema dat kan worden gebruikt met het [labelcomponent](https://github.com/stefvanschie/IF/wiki/Label-(Dutch)) om tekst te visualiseren. Deze fonts gebruiken hoofden om het gebruikte teken aan te geven. Verschillende fonts hebben een verschillende hoeveelheid tekens en niet elk teken is per se beschikbaar. Dit is waarom elk font ook een standaardteken heeft dat wordt gebruikt voor het geval het gewenste teken niet bestaat.

Informatie over het standaardteken en de tekens beschikbaar voor een font kunnen worden gevonden op hun individuele pagina's. Er zijn op dit moment 33 fonts beschikbaar.
* [Aardefont](https://github.com/stefvanschie/IF/wiki/Dirt-Font-(Dutch))
* [Berkenhoutenplankenfont](https://github.com/stefvanschie/IF/wiki/Birch-Planks-Font-(Dutch))
* [Blauwe font](https://github.com/stefvanschie/IF/wiki/Blue-Font-(Dutch))
* [Bruine font](https://github.com/stefvanschie/IF/wiki/Brown-Font-(Dutch))
* [Cyane font](https://github.com/stefvanschie/IF/wiki/Cyan-Font-(Dutch))
* [Diamantenfont](https://github.com/stefvanschie/IF/wiki/Diamond-Font-(Dutch))
* [Eikenhoutenfont](https://github.com/stefvanschie/IF/wiki/Oak-Log-Font-(Dutch))
* [Eikenhoutenplankenfont](https://github.com/stefvanschie/IF/wiki/Oak-Planks-Font-(Dutch))
* [Gele font](https://github.com/stefvanschie/IF/wiki/Yellow-Font-(Dutch))
* [Gouden font](https://github.com/stefvanschie/IF/wiki/Gold-Font-(Dutch))
* [Grijze font](https://github.com/stefvanschie/IF/wiki/Gray-Font-(Dutch))
* [Groene font](https://github.com/stefvanschie/IF/wiki/Green-Font-(Dutch))
* [Jungleplankenfont](https://github.com/stefvanschie/IF/wiki/Jungle-Planks-Font-(Dutch))
* [Keistenenfont](https://github.com/stefvanschie/IF/wiki/Cobblestone-Font-(Dutch))
* [Kwartsfont](https://github.com/stefvanschie/IF/wiki/Quartz-Font-(Dutch))
* [Letterkubusfont](https://github.com/stefvanschie/IF/wiki/Letter-Cube-Font-(Dutch))
* [Lichtblauwe font](https://github.com/stefvanschie/IF/wiki/Light-Blue-Font-(Dutch))
* [Lichtgrijze font](https://github.com/stefvanschie/IF/wiki/Light-Gray-Font-(Dutch))
* [Lichtgroene font](https://github.com/stefvanschie/IF/wiki/Lime-Font-(Dutch))
* [Magenta font](https://github.com/stefvanschie/IF/wiki/Magenta-Font-(Dutch))
* [Monitorfont](https://github.com/stefvanschie/IF/wiki/Monitor-Font-(Dutch))
* [Oranje font](https://github.com/stefvanschie/IF/wiki/Orange-Font-(Dutch))
* [Paarse font](https://github.com/stefvanschie/IF/wiki/Purple-Font-(Dutch))
* [Pluche font](https://github.com/stefvanschie/IF/wiki/Plush-Font-(Dutch))
* [Pompoenenfont](https://github.com/stefvanschie/IF/wiki/Pumpkin-Font-(Dutch))
* [Regenboogfont](https://github.com/stefvanschie/IF/wiki/Rainbow-Font-(Dutch))
* [Rode font](https://github.com/stefvanschie/IF/wiki/Red-Font-(Dutch))
* [Roze font](https://github.com/stefvanschie/IF/wiki/Pink-Font-(Dutch))
* [Sparrenhoutenplankenfont](https://github.com/stefvanschie/IF/wiki/Spruce-Planks-Font-(Dutch))
* [Stenenfont](https://github.com/stefvanschie/IF/wiki/Stone-Font-(Dutch))
* [Watermeloenenfont](https://github.com/stefvanschie/IF/wiki/Watermelon-Font-(Dutch))
* [Witte font](https://github.com/stefvanschie/IF/wiki/White-Font-(Dutch))
* [Zwarte font](https://github.com/stefvanschie/IF/wiki/Black-Font-(Dutch))

Je kan ook je eigen font maken als je dit wilt en dat wordt hier uitgelegd.

## Eigen fonts
Als de bestaande fonts niet voor je werken of als je liever een andere wilt die nog niet bestaat kan je jouw eigen font maken. Er zijn twee verschillende manieren om dit te doen: je kan een CSV-bestand maken dat wordt gebruikt als de bron van je font; of je kan de items handmatig specificeren.

### CSV-bestanden gebruiken
Als je een CSV-bestand voor je font wilt gebruiken, moet je eerst een CSV-bestand maken. Dit CSV-bestand moet uit twee kolommen bestaan. De linkerkolom is voor het teken dat je probeert te gebruiken. Als je speciale tekens wilt gebruiken die mogelijk tot encoding-problemen leiden, mag je ze representeren als een Unicode-teken in het `\uHHHH`-formaat. In de rechterkolom specificeer je de waarde van de URL naar het hoofd dat je probeert te gebruiken op https://textures.minecraft.net/. Als je bijvoorbeeld de volgende URL hebt, `http://textures.minecraft.net/texture/a044e9d19bef47933aff42bce4b458f431315090d613f54b6e795da59db9d0de`, is de waarde die je specificeert, `a044e9d19bef47933aff42bce4b458f431315090d613f54b6e795da59db9d0de`. Elk teken moet op een eigen rij staan.

Nu kan je je font ergens toevoegen. Het is aan te raden om maar een instantie van je font in het geheugen te houden zodat je het CSV-bestand niet meerdere keren hoeft uit te lezen. Je kan het font maken door een nieuw `CSVFont` te maken.
```java
Font font = new CSVFont(' ', "mijn-csv-bestand.csv");
```
In de eerste parameter specificeer je het standaardteken om te gebruiken voor het geval dat het gewenste teken niet gevonden is. In het tweede argument specificeer je het pad naar je CSV-bestand.

Als je jouw font in een XML-bestand wilt gebruiken, kan je deze registreren door `registerFont` aan te roepen.
```java
Font.registerFont("mijn fontnaam", font);
```
Hier is het eerste argument de naam van je font en het tweede argument is je font.

### Handmatig items specificeren
Je kan ook een font creëren zonder CSV-bestanden te gebruiken. Om dit te doen moet je eerst een klasse maken die de standaardklasse `Font` extends.
```java
public class MyFont extends Font {

    @Override
    public ItemStack getDefaultItem() {}

    @Override
    public ItemStack toItem(char character) {}

}
```
Laten we eerste beginnen met het maken van de `getDefaultItem` functie. Hier geef je het item dat gebruikt moet worden als het gespecificeerde teken niet gevonden kon worden. Alhoewel je met CSV-bestanden alleen hoofden kan specificeren, kan je nu elk item specificeren die je wilt.

Nu kunnen we naar de `toItem` functie. Deze functie moet het juiste item voor het opgevraagde teken teruggeven, of `null` als deze niet is gevonden. Het is aan te raden om een indeling te maken tussen de tekens en de items zodat je makkelijk het gewenste item kan opzoeken, maar je kan deze functie implementeren zoals je wilt.

Als je klaar bent mag je het font registreren zodat deze gebruikt kan worden in XML-bestanden. Je kan deze registreren door `registerFont` aan te roepen.
```java
Font.registerFont("mijn fontnaam", font);
```
Hier is het eerste argument jouw fontnaam en het tweede argument jouw font.