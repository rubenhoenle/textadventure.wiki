Kann in **`InventoryCommand.java`** gefunden werden.

**Funktion:**
Die Show Inventory Funktion dient dazu, dass Inventar des Spielers aus der **`database.json`** Datei auszugeben. Dabei werden alle Items, die sich aktuell im Inventar befinden zurückgeliefert. 




Um jedes Item aus der **`database.json`** Datei auszugeben, wird eine for-Schleife durchlaufen:
```
for (int i = 0; i < game.player.getInventory().size(); i++){
    //Code
}
```

Die Häufigkeit der Durchläufe hängt von der Anzahl der Items im Inventar ab: `game.player.getInventory().size()`


</br>

**Code in der for-Schleife:**


```
System.out.println(
                 game.player.getInventory().get(i).getName() 
                + " - " 
                + game.player.getInventory().get(i).getDescription());

            if (game.player.getInventory().get(i).getStrength() != 0)
                System.out.println(" '- Strength: " + game.player.getInventory().get(i).getStrength());
```
Name: `game.player.getInventory().get(i).getName()` 
Item Beschreibung: `game.player.getInventory().get(i).getDescription()`
Stärke: `game.player.getInventory().get(i).getStrength()`


</br>

**Ausgabe in der Konsole:**

"Itemname" - "Beschreibung"
'- "Stärke des Items"