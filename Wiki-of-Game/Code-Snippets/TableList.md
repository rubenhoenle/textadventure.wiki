![Bildschirmfoto 2020-08-27 um 08.41.48.png](/.attachments/Bildschirmfoto%202020-08-27%20um%2008.41.48-408f8eda-d7e0-490a-96c3-cc7070d3a8d1.png)

**Anmerkung: Nicht vergessen die Klasse TableList zu importieren :smiley (liegt im Projektordner).**

Code zum Kopieren:

            // Tabelle erstellen
            TableList tabelle = new TableList(spaltenanzahl, "spaltenname1", "spaltenname2").sortBy(0).withUnicode(true);

            // Zeile hinzufügen
            tabelle.addRow("wert spalte 1", "wert spalte 2");

            // Tabelle ausgeben
            tabelle.print();