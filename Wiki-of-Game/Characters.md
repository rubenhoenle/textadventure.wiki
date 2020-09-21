Um es dem Spieler zu ermöglichen mit anderen Spielfiguren zu interagieren, um mit ihnen unter anderem zu reden bzw anzugreifen, wurden zwei neue Klassen eingeführt:
- Enemy
- Friend

Diese Klassen können einem Raum hinzugefügt werden, in dem sich die Charakter dann befinden und bei einem _"look around"_-Befehl auch aufgelistet werden.

Durch das Töten von Figuren können Punkte, die mit dem Befehl _"stats"_ abgerufen werden können, gesammelt werden. Wenn man allerdings befreundete Character tötet bekommt man im Gegensatz zu feindlichen Figuren, werden Punkte dem Stand abgezogen.

```json
"rooms": [
    {
      ...
      "enemies": [ {...} ],
      "friends": [ {...} ],
      ...    
    }, 
```