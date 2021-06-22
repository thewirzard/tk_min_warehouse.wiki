# Überwachung der Temperatursensoren
Das gesamte Lager wird von 10 Temperatursensoren überwacht. Wichtig ist, dass die dort gemessene Temperatur nicht über -18°C steigen darf.
## Tabelle mit den Sensoren
Der aktuelle Zustand der Sensoren kann in der Tabelle unten links mit der Überschrift "Temperatursensoren" überwacht werden. Dort sieht man die ID der Sensoren, den Zeitpunkt der letzten Messung und die zu letzte gemess Temperatur. In der Spalte "Nachricht", sieht man, ob die zuletzt gemessene Temperatur unter -18°C liegt oder nicht.

![](https://github.com/SH1RL0CK/tk_min_warehouse/blob/main/screenshots/temperature_sensors_table.png)
## Information bei zu hoher Temperatur
Steigt die Temperatur bei einem der Sensoren auf über -18°C, erhält der Nutzer eine Benachrtichtigung, die ihn darüber informiert, welcher Sensor eine zu hohe Temperatur misst.

![](https://github.com/SH1RL0CK/tk_min_warehouse/blob/main/screenshots/temperature_sensor_message.png)
## Simulation der Messergebnisse
Da aktuell keine echten Sensoren an das System angeschlossen sind, werdem die Ergebnisse simuliert. Alle 5 Sekunden werden zufällige Temperaturen erzeugt. Mit einer Wahrscheinlichkeit von 1 zu 1000 liegt das Ergebnis eines Sensors hier über -18°C.