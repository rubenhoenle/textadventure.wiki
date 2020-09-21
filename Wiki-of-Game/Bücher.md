Die Klasse Buch ist von Item abgeleitet.

Gegenüber Item enthält sie...
- `private List<String> bookpages` - Die Buchseiten
- `public int getPageAmmount()` - liefert die Anzahl der Seiten
- `public void printPage(int page)` - Gibt genannte Seite aus (Zählung beginnt bei 1)
Die Funktion greift zur Anzeige auf AlienFont.mixedDisplay() zurück.
- `public void openBookReader()` - Befehl, um ein Buch zu öffnen und zu lesen.
- `private void bookReader(String)` - interne Funktion, die das Buch anzeigt und zum Schluss aus der Befehlszeile einen weiteren Befehl erwartet, um eine weitere Seite anzuzeigen oder das Buch zu schließen. Ist nur eine Seite vorhanden, wird nur diese Seite angezeigt und keine weitere Eingabe erwartet.

AlienFont.mixedDisplay()
- greift auf System.out.println() zurück - normale Zeichenketten werden so ausgegeben, als wären sie durch System.out.println() ausgegeben worden. Es ist also z.B. \n für eine neue Zeile möglich. Wenn in der Zeichenkette jedoch [ALFONT] vorkommt, wird ab diesem ein Umbruch eingefügt und der folgende Text in Alienschrift angezeigt, auch mit automatischem Umbruch bei zu langer Schrift. Das nächste [ALFONT] schaltet die Anzeige wieder zurück. Es kann auch mehrfach auf einer Seite zwischen normaler und Alienschrift gewechselt werden.