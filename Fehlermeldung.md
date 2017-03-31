# Fehler Codes
* **Fehler 1:** Die ISBN die beim "Einpflegen" eingegeben wurde, konnte nicht erkannt werden. Erkannt werden nur gültige ISBN-13 Nummern mit richtiger [Prüfziffer](https://de.wikipedia.org/wiki/Internationale_Standardbuchnummer#Formeln_zur_Berechnung_der_Pr.C3.BCfziffer).
* **Fehler 2:** Die ISBN die beim "Einpflegen" eingegeben wurde, ist zu kurz oder zu lang, Sie muss 13 Ziffern lang sein.
* **Fehler 3:** Eine der Daten die eingegeben wurden entsprechen nicht dem vorgegebenen Format, beispielsweise sind Felder lehr oder statt Zahlen Buchstaben eingetragen.
* **Fehler 4:** Die eingegebene ISBN ist keinem Buchtyp zugeordnet.
* **Fehler 5:** Die Buch-Identifikationsnummer ist keinem Buch zugeordnet. Dieser Fehler tritt auf, wenn Sie ein Buch verändern oder den Code neu ausdrucken wollen, aber in der Datenbank der eingegebenen Nummer kein Buch zugeordnet ist.
* **Fehler 6:** Das Buch ist bereits ausgeliehen.
* **Fehler 7:** Der Barcode ist nicht in der Warteschlange und kann nicht gelöscht werden. Dies könnte zum Beispiel daran liegen, dass noch kein Buch ausgeliehen wurde.