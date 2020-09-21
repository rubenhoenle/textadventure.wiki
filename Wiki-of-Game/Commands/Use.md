**Überblick**
Mit dem Use-Command werden Items, welche sich im Inventar befinden müssen, an einem Interactiven Objekt angewendet.

Mit dem Befehl "_use <itemName> on/at <interactiveObjectName>_" kann der Spieler blockierte Wege freischalten oder ein Item an einer vorhergesehenen Stelle verwenden, um ein anderes Item zu bekommen.

**Details**
Mit dem Befehl "_use <itemName> on/at <interactiveObjectName>_" wird, je nach Settings am Interactiven Objekt, das Item aus dem Inventar entfernt.
Bei erfolgreicher Verwendung des Items am Interaktiven Objekt, wird ein Weg-Status eines Weges (in beiden möglichen Richtungen) auf ACTIVE gesetzt und ist somit begehbar.
Falls das Interaktive Objekt nicht dafür vorgesehen ist einen Weg freizuschalten, keine Quest zu übergeben, dann kann ein Item am Objekt verwendet werden, um ein anderes zu generieren.

**Fehlermeldungen**
Es erscheinen entsprechende Fehlermeldungen, wenn zuwenig Informationen dem Befehl übergeben wurden (zB fehlernder Item- oder InteractiveObjekt-Name) oder falls das entsprechende Item nicht im Inventar gefunden werden kann oder sich das Interactive Objekt nicht im selben Raum wie der Spieler befindet.