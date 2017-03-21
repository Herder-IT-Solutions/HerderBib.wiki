
Hier soll eine technische Dokumentation des Codes folgen.

## Übersicht
- Modularisierung/Strukturierung --> Umsetzung von Model-View-Controller, wo ist es anders umgesetzt
- Wartbarkeit (gibt es redundanzen)?
- Erweiterbarkeit
- Was ein SysAdmin wissen sollte...
- Testwerte in der Datenbank
- unterschied Schüler- und Buch-ID

## Datenbank
### "Model"

- Aufbau/Struktur
- Wie findet man sich im code zurecht(wie sind comments zu interpretieren)
- Erweiterbarkeit --> zb.: wie würde man neue Attribute einführen um auch nach Verlag und Autor sortieren zu können?
- Student, Book, Rental Objekte...

![ER-Modell](https://github.com/Herder-IT-Solutions/HerderBib/blob/development/documentation/database/database-ER-model.png)


## Management-Klasse
### "Controller"

- Aufbau/Struktur
- Wie findet man sich im code zurecht(wie sind comments zu interpretieren)
- Erweiterbarkeit
- Einpflegen von Schülerdaten per CSV
- Übergabe von Ausleihbeziehungen als CSV an GUI
- Generierung von IDs --> Prüfziffern erklären --> unterschied Schüler- und Buch-ID
- "Wie wird wo an welcher Stelle zugegriffen?" Zitat Herr Nuck

## GUI
### "View / Controller"
- Aufbau/Struktur (high level) --> z.B. kurze erklärung der Namens-Logik von Elementen
- Wie findet man sich im code zurecht(wie sind comments, so es denn welche gibt, zu interpretieren)
- Erweiterbarkeit
- Rechte/Funktion von Adminzugang
- "Wie wird wo an welcher Stelle zugegriffen?" Zitat Herr Nuck

## Barcode-Generator
### "MVC???"
- Aufbau/Struktur
- Wie findet man sich im code zurecht(wie sind comments zu interpretieren)
- Anpassbarkeit --> zb. an andere Drucker, andere Papiertypen etc.
- Erweiterbarkeit
