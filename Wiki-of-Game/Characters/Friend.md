Die Friend-Klasse ist für alle freundlich gesinnten Charakter gedacht. Diese könnten im späteren Verlauf auch kleinere Aufgaben/Quests für den Spieler haben. 
Freundliche Character können, wie es dem Spieler beliebt, auch angegriffen werden und dementsprechen auch getötet werden.

Hier ein Beispiel, wie freundlich gesinnte Character einem Raum hinzugefügt werden:

```json
"rooms": [
    {
      "name": "Entrance to the house",
      "description": "this is where the game starts. Type help for guidance"
      "ways": [ {...} ],
      "items": [ {...} ],
      "enemies": [ {...} ],
      "friends": [
        {
          "name": "nice",
          "where": "leaning on the wall",
          "health":  99,
          "strength":  10,
          "points": -5,
          "startStatement": "heho!",
          "killStatement": "Why mee???",
          "killed": false,
          "quest": [
            {
              "name": "quest",
              "textStart": "questStartText",
              "textAccept": "questAcceptText",
              "textMid": "questMidText",
              "textEnd": "questEndText",
              "reward": [
                {
                  "strength": 0,
                  "name": "sail",
                  "description": "a sewn sail",
                  "type": "resource"
                }
              ],
              "completed": false,
              "talkedOnce": false,
              "mainQuest": false,
              "fulfillmentItems": [
                {
                  "strength": 0,
                  "name": "bedsheet",
                  "description": "A bedsheet which could be useful.",
                  "place": "is lying on the bed"
                }
              ],
              "accepted": false
            }
           ]
        }
      ]      
    },
```