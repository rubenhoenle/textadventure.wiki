Ein interaktives Objekt kann dazu benutzt werden, dem Spieler eine Quest zu übergeben (mit dem Befehl _investigate <interactiveObjectName>_) oder durch ein bestimmtes Item einen blockierten Weg freizuschalten (mit dem Befehl _use <requiredItemName> on/at <interactiveObjectName>_).

```json
"rooms": [
    {
      ...
      "interactiveObjects": [
        {
          "name": "tree",
          "description": "A big tree stands right before the canyon",
          "place": "right before the canyon",
          "requiredItem": {
            "cloths": [],
            "foods": [],
            "resources": [],
            "tools": [],
            "weapons": [
              {
                "strength": 5,
                "name": "axe",
                "description": "A big axe",
                "place": "lays on the floor",
                "state": "1"
              }
            ]
          },
          "removeRequiredItem": false,
          "quest": {},
          "wayName": "canyon",
          "hint": "Maybe this tree could be used as a bridge"
        }
      ],
      "ways": [
        {
          "direction": "east",
          "from": "hill",
          "to": "ruins",
          "name": "canyon",
          "state": "BLOCKED",
          "description": "Looks there is no bridge over the canyon"
        }
     ...
    },
```
Hier ein Beispiel eines Interactiven Objects mit einer Quest
```json
"rooms": [
    {
      ...
      "interactiveObjects": [
         {
          "name": "message in another bottle",
          "description": "An old bottle with a message in it",
          "place": "floating in the water",
          "requiredItem": {},
          "removeRequiredItem": false,
          "wayName": "",
          "quest": {
            "name": "Kill John Wick",
            "textStart": "You need to kill John Wick!",
            "textAccept": "You accepted the quest!",
            "textMid": "",
            "textEnd": "Successful closed the Quest: Kill John Wick!",
            "reward": [],
            "completed": false,
            "talkedOnce": true,
            "fulfillmentItems": [],
            "accepted": false,
            "autoComplete": true,
            "fulfillmentKill": "John Wick"
          },
          "hint": "I GOT A QUEST"
        }
      ]
     ...
   }
```