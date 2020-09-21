Das Spielende wird erreicht indem mal alle Haupt-Quests abgeschlossen hat. Eine Haupt-Quest erkennt man daran, dass sie im Quest-Inventar als "Main Quest" markiert wird.

Eine Quest ist eine Haupt-Quest, wenn der Parameter `"mainQuest": true` in einer Quest vorhanden ist.


</br>
</br>

Beispiel für eine Haupt-Quest:


```
{
  "name":"The ancient amulet",
  "textStart":"Find the ancient amulet on the island. It is worth a fortune! I will not steal it. I just bring it to your ship cabin.",
  "textAccept":"Thanks for accepting my task!",
  "textMid":"You did not bring me the amulet yet.",
  "textEnd":"Thanks for bringing me the amulet.",
  "reward":[],
  "completed":false,
  "talkedOnce":false,
  "mainQuest": true,
  "accepted":false,
  "fulfillmentItems":[
   {
     "strength": 0,
     "name": "amulet of cassborough",
     "description": "A precious amulet made of gold and valuable gemstones",
     "place": "lying on a stone altar"
    }],
}
```
