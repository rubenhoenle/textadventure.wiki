Freundliche Charaktere können Quests anbieten.

Ablauf einer Quest:

1.1 Man redet mit dem Charakter.
2.1. Man besorgt die Items, welche der Charakter für den Abschluss der Quest benötigt.
2.2 Man tötet den Character, welcher für den Abschluss der Quest erforderlich ist.
3.1 Man redet erneut mit dem Charakter.
4.1 Man erhält neue Items als Quest Reward.

Oder:
1.1 Man erhält eine Quest von einem InteractivenObjekt.
2.1 Man besogt die Items, die für den Abschluss benötigt werden.
2.2 Man tötet den Character, die für den Abschluss benötigt werden.
3.1 Die Quest wird automatisch geschlossen.

Durch das Abschließen von Quests können Punkte, die mit dem Befehl _"stats"_ abgerufen werden können, gesammelt werden.

**WICHIG:
bei den rewards immer den "type" mit angeben:**
- **cloth**
- **food**
- **resource**
- **tool**
- **weapon**
- **book**

**"mainQuest": nur verwenden, wenn die quest unbedingt notwendig für das Erreichen des Spielziels ist.**


Hier ein Beispiel, wie Quests in einem Raum hinzugefügt werden:


```json
"friends":[
        {
          .......

          "quests":[
            {
              "name":"The life of a jacket",
              "textStart":"You need to search for a life jacket!",
              "textAccept":"Thanks for accepting my quest!",
              "textMid":"You did not bring me the life jacket yet!",
              "textEnd":"Thanks for bringing me the life jacket!",
              "removeFulfillmentItems": true,
              "reward":[
                 {
                  "strength": 0,
                  "name": "backpack",
                  "description": "a backpack where you can store some additional items",
                  "place": "is lying in the sand",
                  "equipment": "UPPER_BODY",
                  "type": "cloth",
                  "state": "0"
                }
               ],
              "completed":false,
              "talkedOnce":false,
              "mainQuest": false,
              "fulfillmentKill": "CharacterName",
              "fulfillmentItems":[
                 {
                  "strength": 0,
                  "name": "life jacket",
                  "description": "a life jacket from your sunken ship",
                  "place": "floating in the water",
                  "equipment": "UPPER_BODY",
                  "state": "0",
                  "type": "cloth"
                 }
                ],
              "accepted":false,
              "autoComplete":false,
              "points": 5
            }]
          .......
        }],
```
