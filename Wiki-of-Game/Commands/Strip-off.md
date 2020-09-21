**Überblick**
Mit dem Strip-Off-Command werden Items, welche sich im Equipment des Spielers befinden, dem Inventar hinzugefügt.

Mit dem Befehl "show equipment" oder "equipment" kann sich der Player eine Liste seiner Items im Equipment anzeigen lassen.

**Details**
Mit dem Befehl "strip off <item name>" wird das Item aus dem Equipment des Players entfernt und dem Inventar hinzugefügt.
Es können mehrere Items ins Inventar verschoben werden, indem die Items mit Komma separiert werden: "strip off <item1>, <item2>"

**Fehlermeldungen**
Wird kein Name nach "strip off" eingegeben, so erscheint der Hinweis "You have to name an item you want to strip off. Hint: use the command 'show equipment'.".
Wird hingegen der Name eines Items angegeben, das nicht im Equipment enthalten ist, erscheint die Meldung "The item <item name> was not found in the equipment and cannot be stripped off.".