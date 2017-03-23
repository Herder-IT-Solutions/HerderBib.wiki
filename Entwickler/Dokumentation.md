
Hier soll eine technische Dokumentation des Codes folgen.

## Übersicht

Das Projekt wurde mithilfe von vier mehr oder weniger unabhängigen Entwicklerteams realisiert. Jedes Team hat sich einem anderen Programmteil gewidmet. Die „Datenbankengruppe“ verwaltet die Unit „DBConnection" und setzt das grundsätzliche Datenbankenmodell um und stellt Funktionen zur Datenabfrage und Manipulation zur Verfügung. Im MVC-Modell würde man ihr die Funktion des „Modells" zuweisen

Die „GUI-Gruppe“ ist zuständig für die Unit „gui“ und somit für die Lazarus Form, den für den Nutzer sichtbaren Teil. Der Name ergibt sich aus dem englischen Graphical User Interface, was eine geläufige Bezeichnung für Benutzeroberflächen ist. Sie stellt Datensätze aus der Datenbank anschaulich dar, lässt den Nutzer Daten manipulieren und sendet diese Nutzerinteraktionen mehr oder weniger direkt an die „Management“ Gruppe. Der GUI fällt einerseits die traditionelle Aufgabe des „Views“ zu, da sie aber auch schon viele Nutzereingaben interpretiert, übernimmt sie teilweise Aufgaben, die ursprünglich in die Zuständigkeit des s.g. „Controllers“ fallen.

Die Management Gruppe (uManagement Unit) bildet das Bindeglied zwischen View und Management, in dem es die Anfragen der GUI entgegennimmt, an DBConnection weiterleitet und gegebenenfalls von dieser wieder Daten an die GUI gibt, damit sie dargestellt werden können. Management übernimmt außerdem die Erstellung der 8-stelligen Schüler- und Buch-IDs samt Prüfziffer und das einpflegen neuer Schülerdatensätze in die Datenbank per CSV-Dateiformat, beides Aufgaben die von der GUI unabhängig sein sollten. Sie lässt sich anhand des MVC-Modells am ehesten als Controller-Gruppe einordnen.

Ebenso als eigenständige Einheit sind die Generierung und der Druck von Schüler- bzw. Buch-Barcodes angelegt. Dies wird in der Unit „uBarcodePrint“ umgesetzt. Sie übernimmt alle Aufgaben, die von dem Nutzerbefehl „Barcodes-Drucken“ und der damit verbundenen Übergabe einer „Druckwarteschlange“ , die von der GUI aggregiert wurde bis zum Druck mehrere Barcodes auf ein dafür vorgesehenes Papier mit Klebebeschichtung.

Diese Modularisierung ermöglicht es all diese Programmteile möglichst unabhängig voneinander warten und auch erweitern zu können. Naturgemäß sind View und Controller immer noch abhängig vom Modell, dessen Änderungen also immer auch Auswirkung auf das restliche Programm haben. Jedoch können komplett neue Nutzeroberflächen gestaltet werden, ohne das Modell zu beeinträchtigen. 
Ebenso ist eine Veränderung der Barcode-Logik denkbar oder sogar eine Umstellung auf QR-Codes, ohne den restlichen Code groß ändern zu müssen.

Kommentierung des Codes…

Warum Lazarus???????

Rolle von Objektorientierung(Student, book, rental objekte) --> hilfe benötigt!!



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

Grundlegend ist die Management Unit dazu gedacht dass die Kommunikation zwischen GUI und Datenbank zu ordnen und zu vereinfachen. Wir stellen der GUI alle Funktionen zusammen, die sie braucht um alle geplanten Eigenschaften der Benutzeroberfläche zu realisieren. Zum einen fassen wir Funktionen aus der DBConnection zusammen und machen aus mehreren Funktionen eine, für die GUI gut nutzbare, Funktion. Zum anderen erweitern wir Funktionen der DBConnection. So erstellen wir die IDs für Bücher und Schüler sowie die dazugehörigen Prüfziffer und kommunizieren diese mit der GUI sowie mit der Datenbank.
Des weiteren haben wir daran gearbeitet dass eine Schülerliste als .csv Datei automatisch eingelesen werden kann.
 
- Wie findet man sich im code zurecht(wie sind comments zu interpretieren)
- Erweiterbarkeit
- Einpflegen von Schülerdaten per CSV
- Übergabe von Ausleihbeziehungen als CSV an GUI
- Generierung von IDs --> Prüfziffern erklären --> unterschied Schüler- und Buch-ID
- "Wie wird wo an welcher Stelle zugegriffen?" Zitat Herr Nuck

## GUI
### Namensgebung von GUI-Elementen
1. Zwei Buchstaben für den Elementtyp (Lb für TLabel, Ed für TEdit, ...)
2. Name des Tabs (Info für den Tab "Informationen betrachten und bearbeiten")
3. Name des Untertabs (Student für den Tab "Schüler")
4. Bezeichner des Elements (der Bedeutung entsprechend)

**LbInfoStudError** ist also das Label das Fehler im Tab Info/Student ausgibt
### Administration

Im Administrationstab kann sich der Administrator einloggen. Der Administratorzugang wird bis jetzt sehr primitiv gelöst, dadurch, dass die Prozedur die bei Logineingabe ausgeführt wird, alle Administrationsfunktionen freischaltet.
### "View / Controller"
- Aufbau/Struktur (high level) 
- Wie findet man sich im code zurecht(wie sind comments, so es denn welche gibt, zu interpretieren)
- Erweiterbarkeit
- "Wie wird wo an welcher Stelle zugegriffen?" Zitat Herr Nuck

## Barcode-Generator
### "MVC???"
- Aufbau/Struktur
- Wie findet man sich im code zurecht(wie sind comments zu interpretieren)
- Anpassbarkeit --> zb. an andere Drucker, andere Papiertypen etc.
- Erweiterbarkeit
