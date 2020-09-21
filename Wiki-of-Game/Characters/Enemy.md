Die Enemy-Klasse ist für alle nicht-freundlich gesinnten Charakter gedacht. Diese können den Spieler automatisch beim betretten eines Raumes, über das _"autoAttack"-Flag_, angreifen. Falls der Spieler den Gegner besiegt, kann dieser nützliche Items fallen lassen (_"dropItems"_).
Feindliche Character können, wenn "autoAttak" deaktiviert ist, vom Spieler auch angegriffen werden und dementsprechen auch getötet werden.

Hier ein Beispiel, wie freundlich gesinnte Character einem Raum hinzugefügt werden:

```json
"rooms": [
    {
      "name": "Entrance to the house",
      "description": "this is where the game starts. Type help for guidance"
      "ways": [ {...} ],
      "items": [ {...} ],
      "enemies": [
        {
          "name": "HugoKiller",
          "where": "moving up and down the room",
          "health":  99,
          "strength":  10,
          "points": 8,
          "startStatement": "Ugah ugah!",
          "killStatement": "Ugahhhhhh",
          "killed": false,
          "dropItems": {
            "cloths": [],
            "foods": [],
            "tools": [],
            "weapons": []
          },
          "autoAttack":true
        }
      ],
      "friends": [ {...} ]      
    },

```