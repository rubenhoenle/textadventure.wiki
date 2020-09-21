##Natural language support (NLS)
Der NLS beschreibt im allgemeinen die Technik, die Eingaben zu unterstützen Befehlen zuzuordnen und deren Funktionalität auszuführen.

###Ziel
1. Für den Benutzer

Es soll möglich sein ganze Sätze zu bilden.
Es sollen Synonyme eines Befehls verwendet werden können.
Für falsche/ungenaue Eingaben sollen konkrete Fehlermeldungen augegeben werden.

2. Für den Entwickler

Der Code soll übersichtlich sein.
Die Befehle sollen in eigenen Klassen untergebracht werden.
Es sollen mit minimalen Aufwand neue Befehle hinzugefügt werden können.
Es sollen pro Befehl mehrere Übereinstimmungen mit unterschiedlicher Priorität definiert werden können.

###Grundlage des Natural Language Support
Der NLS basiert auf dem Konzept Finite State Automata (FSA), also endlicher Zustandsautomaten. In einer endlichen Zeit sollen die implementierten FSAs den Zustand MATCH oder NO MATCH erreichen und so eine Übereinstimmung mit der Eingabe anzeigen. Der Startzustand ist dabei immer PENDING. Ist die Überprüfung der Eingabe abgeschlossen werden alle FSAs auf den Zustand PENDING zurückgesetzt bevor der nächste Input kommt.
![grafik.png](/.attachments/grafik-7bce685d-6329-45ff-8090-7bc9aeae3d8e.png)

###Definierte FSAs
- Word FSA: kann ein vorgegebenes Wort zuordnen
- Identifier FSA: matched ein beliebiges Wort und gibt dieses als Ergebnis zurück
- Whitespace FSA: ein oder mehrere Leerzeichen
- Terminating FSA: "Terminater";  Zeichen, dass das Ende eines Input-Strings festlegt

####**Composites**
Composite FSAs enthalten wiederum eine oder mehrere FSAs, die nacheinander geprüft werden.
- Or FSA: Eine der enthaltenen FSAs muss den Status MATCH annehmen. Wurde ein MATCH gefunden, werden die restlichen enthaltenen FSAs nicht geprüft. Ist auch die letzte enthaltene FSA ein NO MATCH, wird der Status der OrFsa auf NO MATCH gesetzt.
- And FSA: Alle enthaltenen FSAs müssen in der vorgegebenen Reihenfolge den Status MATCH annehmen.
- Lazy FSA: Weiß was nach ihr kommt (=Abbruchkriterium) und versucht aufgrund dieses Wissens möglichst wenig Zeichen zu "matchen". Überprüft zuerst das Abbruchkriterium. Wenn dieses nicht zutrifft fällt es auf das Defaultkriterium zurück und prüft anschließend wieder das Abbruchkriterium usw. Da die "Tiefe" vorher nicht bekannt ist, wird die Lazy FSA erst beim Aufruf gebaut.

###Feststellen eines (NO) MATCH
Die FSAs erreichen ihren Endzustand, indem sie die Eingabe Buchstabe für Buchstabe vergleichen und feststellen, ob es eine Differenz zur Vorgabe gibt (--> NO MATCH) oder eine sichere Übereinstimmung festgestellt werden kann (--> MATCH).
Dies passiert in der Methode `processChar`.

###Die Klasse FSA
Die Klasse FSA ist abstrakt und dient als Parent-Klasse für alle anderen FSAs. Die wichtigsten Funktionen ist das vorgeben und setzen des Status (PENDING/MATCH/NO MATCH). Außerdem wird die abstrakte Methode `processChar` vorgegeben, die von allen erbenden Klassen überschrieben werden muss.

###Die Klasse LanguageProcessor
Im Language Processor wird eine FSA gesetzt, die dann von diesem überprüft werden kann (`getCommandFrom(String input)`).
Dazu wird die Methode `processChar` der gesetzten FSA ausgeführt.
Sind Identifier in den FSAs vorhanden, werden deren gesammelte Zeichen als `Optional<DataStorage>` zurückgegeben.

###Die Klasse Commands
In der Klasse `Commands` werden beim Start des Spiels alle gewünschten Kommando-Klassen registriert. In der Methode `register` werden die Pattern des übergebenen Befehls abgefragt und daraus ein Konstrukt von ineinander geschachtelten FSAs gebaut. Dieses wird zusammen mit dem Command in einer HashMap gespeichert.
Wird in der Game-Klasse ein User-Input eingelesen, wird dieser der Instanz der Klasse `Commands` in der Methode `execute` übergeben.
In der Methode `execute` wird wieder um der LanguageProcessor mit der Verarbeitung beauftragt. Dazu werden alle registrierten Kommandos zurchgegangen und auf ein MATCH geprüft.
```
processor.setFsa(entry.getKey());
Optional<DataStorage> result = processor.getCommandFrom(input);
```
Sind im result Daten vorhanden, bedeutet das, dass der Command ein MATCH hatte. Der Command wird ausgeführt (`command.execute()`) und die Schleife unterbrochen. Ansonsten wird die Schleife weitergeführt, bis ein Treffer gefunden wurde. Erzeugt auch die letzte FSA kein Match, wird "Unknown command" ausgegeben.
