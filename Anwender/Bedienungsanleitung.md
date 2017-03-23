# Grundlagen

## ISBN und IDs

Die ISBN (englisch International Standard Book Number) ist eine Nummer zur eindeutigen Kennzeichnung von Büchern (_aus Wikipedia, der freien Enzyklopädie_). Wenn Sie im Programm also nach der ISBN gefragt werden ist die Buchnummer die auf dem Buch, sowohl las Barcode als auch als Nummer abgedruckt ist, gemeint.
Im Programm können aber auch eigene Barcodes generiert werden. Diese Barcodes geben die Buchnummer oder die Schülernummer an, damit lässt sich jedem vorhandenen Buch und jedem Schüler eine Nummer zuordnen.

# Grundfunktionen
## Ein Buch ausleihen

Um ein Buch auszuleihen wählen Sie im Hauptmenü die erste Registerkarte, **"Ausleihen"** aus. Navigieren Sie ihren Mauszeiger in das obere Eingabefeld und klicken Sie um eine Eingabe durchzuführen. Nun scannen Sie mit dem Barcodescanner den Barcode der dem betreffenden Schüler zugeordnet ist oder geben Sie dessen Schüler-ID per Hand ein. Warten Sie auf den Signalton, dann navigieren Sie in das zweite Eingabefeld. Scannen Sie jetzt bitte die Buch-ID des Buches oder geben Sie diese per Hand ein. **Achtung!** Bitte scannen Sie den von der Schule eingeklebten Barcode und nicht den Barcode der auf dem Buch vom Verlag her gedruckt wurde. Warten Sie auf den Signalton und bestätigen Sie die Daten in dem Sie auf **Ausleihen** drücken.

## Ein Buch zurückgeben

Um ein Buch zurückzugeben wählen Sie im Hauptmenü die zweite Registerkarte, **"Zurückgeben"** aus. Navigieren Sie ihren Mauszeiger in das obere Eingabefeld und klicken Sie um eine Eingabe durchzuführen. Nun scannen Sie mit dem Barcodescanner den Barcode der dem betreffenden Schüler zugeordnet ist oder geben sie dessen Schüler-ID per Hand ein. Warten Sie auf den Signalton, dann navigieren Sie in das zweite Eingabefeld. Scannen Sie jetzt bitte die Buch-ID des Buches oder geben Sie diese per Hand ein. **Achtung!** Bitte scannen Sie den von der Schule eingeklebten Barcode und nicht den Barcode der auf dem Buch vom Verlag her gedruckt wurde. Warten Sie auf den Signalton. Bitte geben Sie zu letzt noch den Zustand des Buches mit dem Schieberegler an. Der Zustand soll in Schulnoten angegeben werden, wobei 1 dem besten Zustand ("wie neu") entspricht und 5 heißt, dass das Buch aussortiert werden soll. Bestätigen Sie ihre Angaben indem Sie auf **Zurückgeben** drücken.

## Neue Bücher in das System eintragen

Wenn Sie eine Reihe neu gekaufter Bücher eines noch nicht vorhandenen Buchtyps in das System einpflegen wollen, wählen Sie bitte im Hauptmenü die 3. Registerkarte **"Einpflegen"** aus. Geben Sie im obersten Eingabefeld den Namen des Buches ein. Bitte geben Sie ihn in dieser Form an: "Name Klasse, Verlag".

Tragen Sie im 2. Eingabefeld die ISBN des Buches ein. Diese befindet sich üblicherweise auf dem Buchrücken. Bitte tragen Sie hier 13 Ziffern ein (ignorieren sie Leerzeichen und Bindestriche).

Wählen Sie auch das Fach des Buches aus der Liste aus.

Nun geben Sie die einzupflegende Anzahl des Buchtyps ein. Wollen Sie also für eine Klasse von 30 Schülern einen neuen Satz Bücher in das System "einpflegen", tätigen sie die Eingaben wie in folgendem Beispiel:

* Name: Standardtrainer Mathematik 5/6, Cornelson 
* ISBN: 9783060039654
* Fach: Mathematik
* Anzahl: 30

Fügen Sie dem Namen bei Bedarf auch die Auflage hinzu. 

Wenn Sie neue Exemplare eines bereits vorhandenen Buchtyps hinzufügen wollen, genügt das Ausfüllen der Felder: ISBN und Anzahl.

Zum Schluss bestätigen Sie ihre Auswahl mit **"Zur Druckwarteschlange hinzufügen"** um die Bücher in die Datenbank aufzunehmen und parallel die Barcodes zu generieren. Es werden der angegebenen Anzahl entsprechend einmalige IDs in Form von Barcodes zum einkleben in die neuen Bücher generiert. Diese können Sie wie folgt ausdrucken.

## Druckfunktion

Öffnen Sie den Tab **"Druckauftrag"**. Hier können Sie die gesamte Druckwarteschlange drucken in dem Sie auf den entsprechenden Knopf drücken. Im unteren Feld wird ihnen angezeigt welche Druckaufträge sich momentan in der Warteschlange befinden.

# Informationen betrachten und verändern

## Schüler

Bitte geben Sie die Schüler-ID-Nummer in das Feld **ID-Nummer** ein und drücken Sie auf **Schüler anzeigen**. Jetzt werden ihnen zu diesem Schüler auch alle weiteren Daten, wie Name oder Klasse angezeigt.
Nun können Sie auche ein Barcode für den Schüler drucken, indem Sie auf **Strichcode in Druckwarteschlange** drücken. damit wird der Barcode der Druckwarteschlange hinzugefügt und wird gedruckt, sobald im Tab **Druckauftrag**, dieser bestätigt wird.

Als Administrator können Sie außerdem die Daten eines Schülers verändern, indem Sie, nachdem Sie auf **Schüler anzeigen** gedrückt haben, die Textfelder bearbeiten. Beachten Sie hierbei, dass Sie die ID-Nummer nicht verändern können. Drücken Sie auf **Daten verändern** um die Änderungen abzuschließen.
## Bücher

Daten eines Buches können Sie bearbeiten, indem Sie die Buchidentifikationsnummer, die jedes Buch einzigartig hat eingeben und auf **Buch anzeigen** drücken. Nun können Sie den Gebrauchszustand des Buches ändern, er wird in Schulnoten angegeben. Speichern Sie ihre Änderung indem Sie auf **Daten verändern** klicken. Beachten Sie, dass Sie die ID-Nummer nicht verändern können. Wenn Sie dieses Buch komplett aus den vorhanden Büchern entfernen wollen, drücken Sie auf **Buch löschen**.

## Buchtypen

Im Tab Buchtyp können Sie Buchtypen anzeigen und verändern. Alle Bücher sind nach ihrer ISBN in Buchtypen gruppiert. Ein Buchtyp ist im Prinzip eine Buchklasse, die mehrere gleiche Bücher enthält. Wenn Sie also ein Mathematikbuch der selben Auflage 30 mal kaufen, so ist der Buchtyp dann dieses Mathebuch.
Wenn Sie die Daten eines Buchtyps anzeigen wollen, müssen Sie zunächst die ISBN eines der Bücher eingeben, dann drücken Sie auf "Buchtyp anzeigen". Jetzt werden ihnen auch der Buchname und das zugehörige Fach angezeigt. Diese beiden Felder können Sie bearbeiten und anschließend durch klicken auf **"Daten verändern"** speichern.

## Ausleihbeziehungen

Dieses Feature wird in Kürze fertiggestellt.

## Administration

Der Administrationsbereich dient der Verwaltung der Datenbank. Sollten Sie Zugang zum Administrator-Passwort erhalten haben, so können Sie dieses im Eingabefeld eintragen. Wenn sie auf den Anmeldeknopf drücken haben Sie Zugriff auf erweiterte Funktionalität wie das Bearbeiten von Schülerdaten.

Außerdem sehen Sie auf dieser Seite ob eine Verbindung mit der Datenbank hergestellt werden konnte. Ist dies nicht der Fall wenden Sie sich Bitte an den zuständigen Systemadministrator.
