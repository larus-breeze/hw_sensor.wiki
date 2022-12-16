
* 5V, 3V3 und 3.3VA Spannungen sind alle da.
* Der STM32 Controller meldet sich via USB DFU Bootloader
* Der STM32 läßt sich programmieren und das RTOS läuft sauber durch.
* Der USB-Serial Wandler für den ESP32 funktioniert
* Die vom USB-Booster generierte Spannung liegt an den RJ45 Buchsen an, da der Verpolungsschutzmosfet Stromfluss nach "außen" nicht verhindert. Das wurde nicht bedacht und sollte korrigiert werden. Der USB-Booster hat eine Strombegrenzung daher sollte hier nichts kaputt gehen.
* Die uSD Schnittstelle arbeitet korrekt
* ...