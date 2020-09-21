##Attack Characters
Mit dem Attack Kommando kann ein Charakter im Raum angegriffen werden.

Der Befehl ```attack <character>``` dient dazu, den Character im Raum zu suchen und gegen ihn zu kämpfen. Dazu wurde die fight-Methode im Player implamentiert.

###Funktionalität "fight"
Die Fight-Routine läuft rundenbasiert ab. Eine Runde wird durch das "attack"-Kommando gestartet. Folgendes läuft bei einem Kampf zwischen Spieler und Character ab:
1. Berechnen wie viel Schaden dem Spieler zugefügt wird:
Von der Gesundheit des Spielers wird die Stärke des Gegners abgezogen. Ausrüstungsgegnstände wie z.B. ein Helm, schützen den Spieler mit ihrem eingenen Attribut "strength".
2. Berechnen wie viel Schaden dem Gegner zugefügt wird:
Von der Gesundheit des Gegners wird die Stärke des Spielers sowie die Stärke seiner Waffe (falls im Equipment vorhanden) abgezogen.
3. Prüfen, ob der Kampf entschieden ist:
Ist die Gesundheit des Spielers 0, ist das Spiel verloren und der letzte Spielstand wird geladen.
Ist die Gesundheit des Gegners 0, ist dieser besiegt. Es besteht die Möglichkeit, dass ein (wertvolles) Item gedropped wird.
Haben beide Kontrahenten überlebt, kann mit ```attack``` erneut angegriffen werden.

###Hinweise
- es kann nur ein Character auf einmal angegriffen werden.
- falsche Eingaben werden abgefangen.