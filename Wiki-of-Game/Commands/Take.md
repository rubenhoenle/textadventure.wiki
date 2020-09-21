Mit dem Take-Command werden Items, welche sich im gleichen Raum wie der Spieler befinden, dem Inventar des Spielers hinzugefügt. 

Durch den Befehl _"look around"_ kann der Spieler sich eine Liste der verfügbaren Items im Raum anzeigen lassen.

Mit _"take <item name>"_ wird das Item aus der Liste, der sich im Raum befindeten Items, gelöscht und der Liste der Items des Spielerinventars hinzugefügt.
Es können mehrere Items aufgenommen werden, indem die Items mit Komma separiert werden: _"take <item1>, <item2>"_
Falls kein Itemname nach dem "take" übergeben wird erscheint die Meldung: _"You have to use the whole item name to pick it up."_
Falls der Name des Items nicht korrekt übergeben wird, wird eine entsprechende Fehlermeldung mit dem Text _"No item found with name <item name> in room <room name>"_ ausgegeben.