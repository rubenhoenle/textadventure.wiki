##Labyrinth
In der Klasse Zork.class wird zu Beginn des Spiels ein zufälliges Labyrinth generiert (Methode ```generateGenericLabyrinth()```). Beim Speichern eines laufenden Spiels wird das Labyrinth im JSON mitgespeichert und beim Laden wieder erstellt. Bei Beginn eines neuen Spiels wird ein neues Labyrinth erstellt.

###Parameter
Im Moment besteht des Labyrinth aus fünf Räumen. Durch Setzen der Variable ```amountRooms```, kann die Anzahl beliebig erhöht/verringert werden.
Startpunkt ist die erste Ebene des Ahornbaums (```low branches of maple tree```). Der Einstiegspunkt kann verändert werden, indem das Attribut ```entryString``` auf den Namen des gewünschten Raums geändert wird. 

###Aufbau
Entsprechend der Anzahl werden gleichartige Räume generitert. Ebenfalls zufällig wird eine Richtung und ein anderer Raum im Labyrinth für einen Weg aus dem Raum ausgewählt. Damit sich keine abgeschlossenen Schleifen bilden und man wieder aus dem Labyrinth hinaus kommt, werden die Räume zudem im Kreis verbunden. Der Ausstiegspunkt ist derselbe wie der Einstieg ins Labyrinth.

Um sich orientieren zu können und den Ausgang zu finden, wird beim Wechseln der Räume die Nummer mit angegeben.