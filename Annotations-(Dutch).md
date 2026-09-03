Talen: [Engels (English)](https://github.com/stefvanschie/IF/wiki/Annotations)

IF bevat annotaties waarmee je automatisch speleracties, zoals klikken, kunt koppelen aan een gui. Dit kan handig zijn om de hoeveelheid code die nodig is om een gui op te zetten te verminderen en forceert een betere verdeling tussen de inhoud van je gui en de code. Annotaties kunnen alleen gebruikt worden wanneer je een klasse gebruikt die een extensie is van één van de [gui soorten](https://github.com/stefvanschie/IF/wiki/GUI-types-%28Dutch%29).

```java
public class MijnGui extends ChestGui {

    public MijnGui() {
        super(6, "Mijn gui");
    }
}
```

> [!TIP]
> Alhoewel het aanmaken van klassen die een extensie zijn van guis gebruikelijk is voor annotaties, kan je deze ook zonder annotaties gebruiken.

In dit voorbeeld hebben we een lege kist-gui met zes rijen en de naam "Mijn gui". Als we nu een methode willen definieren die een globale klik verwerkt, zouden we dat als volgt kunnen doen zonder annotaties.

```java
public class MijnGui extends ChestGui {

    public MijnGui() {
        super(6, "Mijn gui");

        setOnGlobalClickHandler(event -> guiKlik(event));
    }

    public void guiKlik(InventoryClickEvent event) {
        event.getWhoClicked().sendMessage("Je hebt geklikt!");
    }
}
```
Echter kunnen er ook annotaties gebruikt worden om de code als volgt te versimpelen.
```java
public class MijnGui extends ChestGui {

    public MijnGui() {
        super(6, "Mijn gui");
    }

    @GlobalClickHandler
    public void guiKlik(InventoryClickEvent event) {
        event.getWhoClicked().sendMessage("Je hebt geklikt!");
    }
}
```

Door de `@GlobalClickHandler` annotatie aan de methode toe te voegen wordt deze methode automatisch aangeroepen als er in deze gui wordt geklikt.

Dit principe kan toegepast worden voor elk event voor de guis. Zie de tabel hier beneden voor een overzicht.

De parameter kan ook weggelaten worden van de methode als je deze niet nodig hebt. Daarnaast kan je ook een superklasse van `InventoryClickEvent`, of een ander soort event dat bij de gebruikte annotatie hoort, specificeren, om onnodige informatie te verbergen.

> [!WARNING]
> Elke annotatie mag maar op één methode in een klasse gebruikt worden.

## Overzicht
De onderstaande tabel geeft een overzicht van de mogelijke annotaties, welk event erbij hoort, en welk soort event gebruikt kan worden als parameter.


|Annotatie            |Event              |Soort event          |
|---------------------|-------------------|---------------------|
|`BottomClickHandler` |`setOnBottomClick` |`InventoryClickEvent`|
|`GlobalClickHandler` |`setOnGlobalClick` |`InventoryClickEvent`|
|`OutsideClickHandler`|`setOnOutsideClick`|`InventoryClickEvent`|
|`TopClickHandler`    |`setOnTopClick`    |`InventoryClickEvent`|
|`BottomDragHandler`  |`setOnBottomDrag`  |`InventoryDragEvent` |
|`GlobalDragHandler`  |`setOnGlobalDrag`  |`InventoryDragEvent` |
|`TopDragHandler`     |`setOnTopDrag`     |`InventoryDragEvent` |
|`CloseHandler`       |`setOnClose`       |`InventoryCloseEvent`|