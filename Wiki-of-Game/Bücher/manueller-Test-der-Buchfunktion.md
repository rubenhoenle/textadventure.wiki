1. in database.json unter player.inventory.books diese Einträge hinzufügen:

{"name": "test",
"description": "test",
"place": "somewhere",
"pages": []
},
{"name": "test test",
"description": "test test",
"place": "somewhere else",
"pages": [
"Text to be implemented"]},
{"name": "test test test",
"description": "test test test",
"place": "anywhere",
"pages": [
"Dies ist eine Testseite.\nDies ist unbekannte Schrift[ALFONT]01234 abcdefghijklmnopq[ALFONT]",
""]}

2. Spiel starten

Alle Kommandos sollen unabhängig davon funktionieren, ob die Bücher im Inventar sind oder im gleichen Raum. Deswegen können auch die Bücher abgelegt und gelesen werden, wenn sie im Raum liegen.

3. Befehl `read <nicht vorhandener Gegenstand>`
Ausgabe "Found no item with this name"
4. Befehl `read <Nicht-Buch-Item>` (z.B. am Strand `read life jacket`)
Ausgabe "This is not a book"
5. Befehl `read test`
Ausgabe "test has no pages."
6. Befehl `read test test`
Ausgabe
\----------------------
Text to be implemented
\----------------------
7. Befehl `read test test test`
Ausgabe
You are reading the test test test.
Enter a number between 1 and 2 to read a page.
Enter 'close' to put test test test away.
8. Befehl `<ungültige Eingaben: Text oder Nummer ungleich 1 und 2>`
Ausgabe
No page was found with this number.
Please enter a number between 1 and 2
9. Befehl `1`
Ausgabe
```
-------------------------------------------------------------------------------------------------

Dies ist eine Testseite.
Dies ist unbekannte Schrift


# #  # #  # #  # #  # #           ###  ###  ###       ###  ###  ###            ###  ###  ###  ###  
                                       #         ###   #    #   # #  #    ###   #        #      #  
                    #             ###  ##    ##  ###   #   ###  ###  #    ##   ###  ###   ##  ##   
     #    # #  ###  ###      ###  #     #   ##   ###  ##    #   #    ###  #    ###  ##    ##  ##   


     ###  ###  
###       ###  
# #  ###  ###  
###  # #   #

-------------------------------------------------------------------------------------------------
 
Page 1 of 2.
Enter 'close' to put test test test away.
```
Insbesondere ein gewisser Umbruch der speziellen Schrift, und ein Umbruch nach `Testseite.` sollten vorhanden sein
10. Befehl `2`
Ausgabe
This page is empty.
Page 2 of 2.
Enter 'close' to put test test test away.
11. Befehl `close|put away|exit|stop`
Beendet die Anzeige des Buches und das Spiel kann weiter gespielt werden


# Test der Übersetzung

1. in database.json unter player.inventory.books diese Einträge hinzufügen:

{"name": "test",
"description": "test test test",
"place": "anywhere",
"pages": ["[ALFONT]Dies ist eine Testseite"],
"translatable":true
}

2. Spiel starten
3. Befehl `translate test`
Ausgabe
```You are trying to translate the test.
Enter 'read' to read the text.
Enter 'translation <translation>' to translate the text.
To translate the text successfully, the first 12 letters
 must be correctly translated
 use for example 'translation the quick brown fox jumps over the lazy dog'.
Enter 'help' to learn how to translate the text.
Enter 'close' to put test away.
```


3. Befehl `read`
```
-----------------------------------------------------------------------------------------------

###            ###           ###  ###                ###           ###       ###  ###  ###       
     #    ###   #       #     #    ##      ###  #      #  ###       ##  ###   #    ##   #   ###  
 ##  #    ###  # #      #    # #   ##      ###  #    ##   ###       ##  ###  # #   ##  # #  ###  
##   ###  ###  # #      ###  # #  ##       ###  ###  ##   ###      ##   ###  # #  ##   # #  ###  


     ###       
#     ##  ###  
#     ##  ###  
###  ##   ###  

-----------------------------------------------------------------------------------------------
```
4. Befehl `translation`
```
Input was not recognized.
Enter 'read' to read the text.
Enter 'translate' to translate the text.
To translate the text successfully, at least 12 letters
 must be correctly translated.
Enter 'close' to put test away.
```
5. Befehl `translation `
You did not enter the required amount of translated chars
6. Befehl `translation aw`
You did not enter the required amount of translated chars
7. Befehl `translation dies ist ein test`
The translation was not correct
8. Befehl `translation dies ist eine testsei`
Correct! The translation was successfull.

9. Befehl `read test`
```
-----------------------------------------------------------------------------------------------

 D    I    E    S        I    S    T        E    I    N    E        T    E    S    T    S    E   
###            ###           ###  ###                ###           ###       ###  ###  ###       
     #    ###   #       #     #    ##      ###  #      #  ###       ##  ###   #    ##   #   ###  
 ##  #    ###  # #      #    # #   ##      ###  #    ##   ###       ##  ###  # #   ##  # #  ###  
##   ###  ###  # #      ###  # #  ##       ###  ###  ##   ###      ##   ###  # #  ##   # #  ###  


 I    T    E   
     ###       
#     ##  ###  
#     ##  ###  
###  ##   ###  

-----------------------------------------------------------------------------------------------
```
10. Befehl `translate test`
This item can't be translated!


# Übersetzung mit Belohnung
Es soll möglich sein, bei erfolgreicher Übersetzung auch differenzierte Items (z.B. eine Resource, ein essbares Objekt...) im Raum erscheinen zu lassen. 

1. in database.json unter player.inventory.books diese Einträge hinzufügen:
{"name": "test",
"description": "test test test",
"place": "anywhere",
"pages": ["[ALFONT]Dies ist eine Testseite"],
"translatable":true,
"translationRewards": {
    "foods": [
	        {
		    "strength": 1234,
		    "name": "fruit",
		    "description": "A very delicous fruit",
		    "location": "lies on the ground"
		}
          ]
}
}

2. Befehl `translate test`
```
You are trying to translate the test.
Enter 'read' to read the text.
Enter 'translation <translation>' to translate the text.
To translate the text successfully, the first 12 letters
 must be correctly translated
 use for example 'translation the quick brown fox jumps over the lazy dog'.
Enter 'help' to learn how to translate the text.
Enter 'close' to put test away.
```
3. Befehl `translation dies ist eine testseite`
```
Correct! The translation was successfull.

The translation of the text yielded the following items:
 - A fruit
The items were dropped on the ground.
```
4. Befehl `look around`
[...]
A 'fruit' is lying on the floor.
[...]
5. Befehl `health`
Health: 20 | Strength: 5 | Protection: 0
6. Befehl `eat fruit`
The 'fruit' tasted delicious!
7. Befehl `health`
Health: 1254 | Strength: 5 | Protection: 0

