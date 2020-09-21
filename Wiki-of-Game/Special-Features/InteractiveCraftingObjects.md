Mit einem InteractiveCraftingObject kann der Spieler "craften". Dies geht über den Befehl _craft_.

**Wie wird der Spieler auf ein InteractiveCraftingObject aufmerksam?**
Schaut der Spieler sich mit dem Befehl look around in einem Raum um, so bekommt er auch mitgeteilt, dass sich in diesem Raum ein InteractiveCraftingObject befindet (vorausgesetzt es ist eines in diesem Raum vorhanden). 
In diesem Beispiel wird dem Spieler mitgeteilt, dass in diesem Raum ein enchanter steht:
![Bildschirmfoto 2020-09-01 um 18.13.47.png](/.attachments/Bildschirmfoto%202020-09-01%20um%2018.13.47-ae3e8a43-8c35-46c1-abcd-0247194b350a.png)

**Hilfe anzeigen:**
Führt der Spieler den Befehl
_craft <Name des InteractiveCraftingObjects>_
 aus, bekommt er gezeigt, welche Items er mit diesem InteractiveCraftingObject erstellen kann und welche Materialien dafür benötigt werden:
![Bildschirmfoto 2020-09-01 um 18.11.33.png](/.attachments/Bildschirmfoto%202020-09-01%20um%2018.11.33-408ae892-20ae-45fa-b817-bdb73c517d47.png)

**Ein Item craften**
Möchte der Spieler ein Item aus der angezeigten Liste craften, so geht dies mit dem Befehl:
_craft <name des InteractiveCraftingObjects> <Name des zu craftenden Items>_

Hierfür muss der Spieler alle benötigten Materialen im Inventar haben (nicht im equipment!). Die Überprüfung erfolgt hierbei über den Namen des Items und ist Case-Sensitive.


**Wie lege ich ein InteractiveCraftingObject an?**
Ein InteractiveCraftingObject wird im JSON einfach nach folgendem Schema in einem beliebigen Raum platziert. Hierbei können auch mehrere InteractiveCraftingObjects im gleichen Raum platziert werden. 

```json
"rooms": [
   {

   ...

   "interactiveCraftingObjects": [
        {
          "name": "enchanter",
          "description": "An enchantment table that can be used for enchanting weapons.",
          "state": "useable",
          "place": "is standing right of the altar",
          "usage": "It can be used for enchanting weapons.",
          "action": "enchanting",
          "createables": [
            {
              "name": "lightsaber",
              "description": "A lightsaber like master Yoda uses. There is no better weapon than this, I promise!",
              "type": "weapon",
              "itemstate": "",
              "strength": 25,
              "neededMaterials": [
                {
                  "name": "saber",
                  "number": 1
                },
                {
                  "name": "enchanted book",
                  "number": 1
                }
              ]
            }
          ]
        }
      ]

   ...

   }
]
```