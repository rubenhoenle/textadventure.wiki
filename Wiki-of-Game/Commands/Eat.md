##Eat Food
Mit dem Eat Kommando kann ein Item der Klasse Food gegessen werden.

Der Befehl ```eat <food>``` dient dazu, den ein Item im Inventar und im Raum zu suchen und zu essen.

###Funktionalität
Wurde ein Item gefunden, wird geprüft, ob es eine Instanz der Klasse ```Food``` ist. Ist dies der Fall, wird die Stärke des Items zur Gesundheit des Spielers addiert. Anschließend wird das Item aus dem Inventar/Raum entfernt.

###Hinweise
- es können mehrere Items auf einmal gegessen werden
- falsche Eingaben werden abgefangen