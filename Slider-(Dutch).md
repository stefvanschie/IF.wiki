Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Slider)

Een schuiver lijkt op een percentagebalk, want het toont een gedeelte van een geheel. Het verschil is dat een schuiver handmatig aangepast kan worden door de gebruiker. Dit kan gedaan worden door op de schuiver te klikken om het percentage aan te passen.

Om een schuiver te maken, kan je de constructor aanroepen.
```java
Slider schuiver = new Slider(9, 6);
```
Je kan dan, als je wil, de waarde veranderen door `setValue` aan te roepen Houd er rekening mee dat deze waarde een kommagetal is in het bereik van (0,1).
```java
schuiver.setValue(0.5F);
```
De oriëntatie kan ook verandert worden van de standaard horizontale staat naar een verticale staat waarin de schuiver van boven naar beneden gaat.
```java
schuiver.setOrientation(Orientable.Orientation.VERTICAL);
```
Je kan ook de schuiver omdraaien zodat deze van rechts naar links of, als de oriëntatie verticaal is, van beneden naar boven opvult. Dit kan bereikt worden door `flipHorizontally` of `flipVertically` aan te roepen.
```java
schuiver.flipHorizontally(true);
schuiver.flipVertically(true);
```

[[/images/gifs/slider.gif|A gif of a slider]]

## XML
Alles in [Panes](https://github.com/stefvanschie/IF/wiki/Panes-(Dutch)) kan ook hier gebruikt worden.

Om een schuiver te maken kan je het 1`slider`-element gebruiken.
```xml
<slider x="0" y="0" length="9" height="6"/>
```
Je kan ook een standaardwaarde specificeren door het `value`-attribuut aan te passen.
```xml
<slider x="0" y="0" length="9" height="6" value="0.5"/>
```
Je kan ook de oriëntatie specificeren met het `orientation`-attribuut.
```xml
<slider x="0" y="0" length="9" height="6" orientation="vertical"/>
```
En specificeren dat het omgedraait moet worden met de `flipHorizontally` -en `flipVertically`-attributen.
```xml
<slider x="0" y="0" length="9" height="6" flipHorizontally="true"/>
<slider x="0" y="0" length="9" height="6" flipVertically="true"/>
```