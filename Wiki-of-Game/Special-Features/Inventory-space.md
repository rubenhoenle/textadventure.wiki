Der Spieler hat einen begrenzten Inventarplatz. Am Anfang kann er nur 10 Items mit sich tragen.

- Für jedes weitere Item was er versucht zu nehmen wird ein Text zurückgegeben, dass es aktuell nicht möglich ist, da das Inventar voll ist.
- Wenn der Spieler versucht eine Quest abzuschließen ohne genügend Platz für die Quest-Rewards zu haben kann die Quest nicht abgeschlossen werden und der Spieler wird darauf hingewiesen, wie viele Items er noch ablegen muss.
- Der Spieler kann kein Equipment ausziehen, wenn er ein volles Inventar hat. Er muss dazu erst Platz für das Equipment schaffen. Auch dazu gibt es eine passende Meldung.
- wenn das Inventar des Spielers bereits voll ist, kann er keine Items aus einer Truhe nehmen, bis er Platz im Inventar geschaffen hat.


**Erweiterung:**

Eine Inventarerweiterung ist aktuell nur mit dem "backpack" von der Quest "The life of a jacket" möglich. Jedoch können beliebig viele Items in die json hinzugefügt werden:


```
{
   "strength": 0,
   "name": "backpack",
   "description": "a backpack where you can store some additional items",
   "place": "is lying in the sand",
   "equipment": "UPPER_BODY",
   "type": "cloth",
   "itemstate": "0",
   "addInventorySpace": 25
}
```

In diesem Beispiel gibt das "backpack" einen zusätzlichen inventory space von 25.
Diese 25 werden nun zum inventory space des Spielers hinzugefügt (10+25).
Nun kann der Spieler 35 Items im Inventar tragen.