# Verwendung der Regalfach-Verwaltung
Mit der Software kann man einzelnes Regalfach verwalten. Dafür dient das Formular links oben mit der Überschrift "Regalfach verwalten."

![](https://github.com/SH1RL0CK/tk_min_warehouse/blob/main/screenshots/compartment_management.png)
## Navigation und Regalfach auslesen
Möchte man ein bestimmtes Regalfach auslesen, kann man zu diesem via den drei Eingabefeldern "Regalnummer", "Regalboden" und "Regalfach" navigieren. Befindet sich in diesem eine Palette, steht neben der Ausagbe "Enthält Palette" ein "Ja", wenn nicht, steht dort ein "Nein." Neben "Produktname", sieht man dann gegebenfalls, welches Produkt auf der Palette gelagert ist und neben "Anzahl des Produkts", wie viel davon.
## Einlagern einer Palette im Regalfach
Möchte man eine Palette in einem Regalfach einlagern, navigiert man zunächst zu dem Fach. Dann wählt man im Drop-Down-Menü "Produktname" den Namen des Produktes auf der Palette aus.
Man hat die Auswahl zwischen folgenden Produkten:
- Eissorten:
    - Schokolade
    - Vanille
    - Erdbeere
    - Stracciatella
- Pizzasorten:
    - Margherita
    - Salami
    - Schinken
    - Hawaii
Mit dem Eingabefeld "Anzahl des Produkts" legt man die Anzahl des Produkts auf der Palette fest. Zum Speichern muss man den Knopf "Palette einlagern" drücken.
## Bearbeiten einer Palette in einem Regalfach
Möchte man eine Palette in einem Regalfach bearbeiten, navigiert man zu dem Regalfach hin. Dann geht man beim Bearbeiten der Palette geanuso vor wie bei dem Einlagern. Zum Speichern drückt man den Knopf "Änderungen speichern."
## Auslagern einer Palette aus einem Regalfach
Möchte man eine Palette aus einem Fach ausalgern, navigiert man zunächst zu dem Fach. Dann drückt man den Knopf "Palette auslagern."
## Position des Regalfachs im virtuellen Lager
Auf der rechten Seite sieht man das Hochregallager virtuell dargestellt. Navigiert man zu einem Fach, sieht man hier durch ein rotes Viereck makiert, wo sich das Regalfach im Lager befindet.

![](https://github.com/SH1RL0CK/tk_min_warehouse/blob/main/screenshots/virtual_warehouse.png)
## Automatische Speicherung
Das gesamte Lager ist in einer Datenbank gespeichert. Alle gespeicherten Änderungen (also Einlagern, Bearbeiten oder Auslagern einer Palette) werden dort hinterlegt und sind auch beim nächsten Start des Programms wieder vorhanden.