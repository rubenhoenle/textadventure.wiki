Das Projekt wird mit dem Java Build-Tool **maven** gebaut.

Hinzugefügte maven-Plugins im Projekt:
- formatter-maven-plugin (Version 2.12.0): 
Formatiert den Sourcecode automatisch beim ausführen von dem maven-Buildbefehl "install"
- maven-assembly-plugin (Version 3.3.0): 
Baut das Projekt automatisch mit allen verwendeten Dependencies, damit die .jar-Datei alleine ausführbar ist.

Verwendete maven-Dependencies im Projekt:
- Mockito (Version 3.4.6): Wird verwendet um Mocks für Unittests zu erstellen
- PowerMock (Version 2.0.2): Erweitert die Mock-Möglichkeiten um private Funktionen 
- jUnit (Version 4.11): Wird verwendet um Unittests zu ermöglichen
- gson (Version 2.8.6): Wird verwendet um die Arbeit mit einer .json-Datei zu vereinfachen.

Mit `mvn clean install` wird das Projekt from scretch neu gebaut, formatiert, getestet und im "target"-Ordner abgelegt.
 