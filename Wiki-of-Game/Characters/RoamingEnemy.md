Die Roaming Enemy Klasse erbt von der Enemy Klasse.
Der Unterschied besteht darin dass die RoamingEnemies den Raum wechseln können.
Dies wird aus der game.play Methode ausgeführt.
Dem RoamingEnemy wird ein Pfad mit gegeben der die Räume abbildet die er nacheinander durchläuft.
Dies Tut er bis er besigt wurde.

Hier ein Beispiel, wie freundlich gesinnte Character einem Raum hinzugefügt werden:

```json
"rooms": [
    {
      "name": "Entrance to the house",
      "description": "this is where the game starts. Type help for guidance"
      "ways": [ {...} ],
      "items": [ {...} ],
      "roamingEnemies": [
        {
          "name": "HugoKiller",
          "where": "moving up and down the room",
          "health":  99,
          "strength":  10,
          "startStatement": "Ugah ugah!",
          "killStatement": "Ugahhhhhh",
          "killed": false,
          "dropItems":  {
            "cloths": [],
            "foods": [],
            "tools": [],
            "weapons": []
          },
          "autoAttack": true,
          "points": 7,
          "path": ["beach", "camp site"]
        }
      ],
      "friends": [ {...} ]      
    },

```