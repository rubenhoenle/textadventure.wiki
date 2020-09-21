Die Klasse ItemList ist dazu da, um verschiedene Kind-Klassen der abstrakten Klasse Item zu speichern, da GSON standardmäßig keinen Polymorphismus in der JSON-Datei unterstützt.

Die Klasse ItemList findet Verwendung z.B. beim Inventar eines Raumes("roomItemList") oder dem Inventar des Players("inventory").

Beispiel-Implementierung für JSON:
```json
"items": {
        "cloths":[],
        "foods":[
          {
            "strength": 0,
            "name": "bread",
            "description": "A deliciously smelling bread.",
            "place": "is lying on a old wooden table"
          }
        ],
	    "resources":[
          {
            "strength": 0,
            "name": "old diary",
            "description": "A diary from someone.",
            "place": "is lying on a old wooden table"
          },
          {
            "strength": 0,
            "name": "bag of gold",
            "description": "A small bag full of gold.",
            "place": "is lying on a old wooden table"
          }
        ],
        "tools":[],
        "books":[],
        "weapons":[
          {
            "strength": 9,
            "name": "axe",
            "description": "A sharp axe which could cut a tree.",
            "place": "is hanging on the wall",
            "equipment": "WEAPON"
          }
        ]
      }`