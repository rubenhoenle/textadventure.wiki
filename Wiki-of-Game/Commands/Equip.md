##Equip Items
Mit dem EquipCommand werden Items, die sich im gleichen Raum wie der Spieler oder in dessen Inventar befinden, dem Equipment des Spielers hinzugefügt.

Der Befehl "equip <item name>" dient dazu, das Item im Inventar und Raum zu suchen und von dort zu entfernen. Es wird der Liste der Items des Spielerquipments hinzugefügt.

Es können mehrere Items gleichzeitig zur Ausrüstung hinzugefügt werden, indem die Items mit Komma separiert werden: "equip <item1>, <item2>"

###Bereiche
Es gibt verschiedene Bereiche, denen ein aufgenommenes Item zugeordnet werden kann:
HEAD, UPPER_BODY, LOWER_BODY, SHOES, WEAPON
Ist für die betreffende Sektion bereits ein Item im Equipment vorhanden, kann kein weiteres mit diesem Typ aufgenommen werden.
Ist an einem Item kein Equipment-Typ hinterlegt, kann es nicht als Ausrüstung equipped werden.

###Fehlermeldungen
Falls kein Itemname nach dem "take" übergeben wird erscheint die Meldung: "You have to use the whole item name to equip it."
Falls der Name des Items nicht korrekt übergeben wird, wird eine entsprechende Fehlermeldung mit dem Text "No item found with name <item name>" ausgegeben.