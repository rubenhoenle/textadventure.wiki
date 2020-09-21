**Überblick**
Mit dem Drop-Command werden Items, welche sich im Inventar oder dem Equipment des Spielers befinden, dem aktuellen Raum, in dem sich der Spieler aufhält, hinzugefügt.

Mit dem Befehl "show inventory"/"inventory" oder "show equipment"/"equipment" kann sich der Player eine Liste seiner Items im Inventar anzeigen lassen.

**Details**
Mit dem Befehl "drop <item name>" wird das Item aus dem Inventar oder dem Equipment des Players entfernt und dem aktuellen Raum hinzugefügt.
Es können mehrere Items abgelegt werden, indem die Items mit Komma separiert werden: "drop<item1>, <item2>"
Dabei wird die default-Location aus dem aktuellem Raum abgefragt und als Location im Attribut "place" gesetzt. Dies verhindert, dass eine Flasche, die ursprünglich im Fluss geschwommen ist und nun auf einer Blumenwiese abgelegt wird, dort immer noch unbeabsichtigt im Fluss schwimmt.

**Fehlermeldungen**
Wird kein Name nach "drop" eingegeben, so erscheint der Hinweis "You have to name an item you want to drop. Hint: use the command 'show inventory'.".
Wird hingegen der Name eines Items angegeben, das nicht im Inventory oder Equipment enthalten ist, erscheint die Meldung "The item <item name> was not found in the inventory or equipment and cannot be dropped.".