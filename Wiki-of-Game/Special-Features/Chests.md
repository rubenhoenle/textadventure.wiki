# **Wozu dient eine Chest und welche Arten von Chests gibt es?**
Eine Chest kann in einem Raum platziert werden, um darin Items aufzubewahren. Platziert man eine Kiste über die JSON database, so kann man ggf. auch Items angeben, die sich schon beim Spielstart in der Chest befinden (falls gewünscht).
Man unterscheidet hierbei zwei Arten von Chests:
- Die **"normale" Chest**:
Die "normale" Chest hat eine Größe, die bestimmt, wie viele Items sie aufnehmen kann. Items die in eine "normale" Chest gelegt werden bzw. in einer solchen liegen, sind nur in dieser Chest verfügbar. 
- Die **mystery Chest**:
Die Größe der mystery Chest ist im gesamten Spiel auf 30 Items begrenzt. Items die in eine mystery Chest gelegt werden bzw. in einer solchen liegen, sind auch in allen anderen mystery Chests verfügbar.


# **Wie kann ich eine Chest benutzen?**
- Ein Item in eine Chest legen: _put <item> in <chest>_
- Den Inhalt einer Kiste anzeigen: _investigate <chest>_
- Ein Item aus einer Chest herausnehmen _take <item> from chest_

Anmerkung: Diese Befehle funktionieren sowohl für "normale" Chests als auch für mystery Chests. Beim Anzeigen des Inhalts einer Kiste wird zusätztlich die Größe der Chest sowie der verbleibende Platz darin angezeigt.

# **Wie lege ich eine Chest im JSON an?**
```json
"rooms": [
   {
      "name": "room",
      "description": "Just a random room.",
      "defaultItemLocation": "default Location",
      "ways": [],
      "items": {},
      "interactiveCraftingObjects": [],
      "chests": [
        {
          "name": "chest",
          "description": "A chest to store things in it.",
          "place": "is standing in the corner",
          "mysteryChest": true,
          "size": 15,
          "items": {
              "cloths": [],
              "foods": [],
              "resources": [],
              "tools": [],
              "weapons": [],
              "books": []
          }
        }
      ]
   } 
]
```

# **Anmerkungen**
- Eine Größe einer "normalen" Chest kann über das Attribut _size_ angepasst werden. Wird das Attribut nicht angegeben, so wird die Größe automatisch auf 10 gesetzt.
- Um eine mystery Chest zu erstellen, muss das Attribut _mysteryChest_ auf true gesetzt werden. Setzt man dieses auf false wird eine "normale" Chest erstellt. Wird das Attribut nicht angegeben, wird automatisch eine "normale" Chest erstellt.
- Die Größe einer mystery Chest ist auf 30 Items fixiert. **Dies kann nicht individuell für einzelne mystery Chests geändert werden.**
- Möchte man die Größe aller mystery Chests im Spiel von 30 Items erhöhen bzw. verringern, so geht dies über die Variable _MYSTERY_CHEST_SIZE_ in der Klasse _Constants_.