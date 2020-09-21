Der Level-Editor kann zu Beginn des Spiels gestartet werden:
![image.png](/.attachments/image-4b0cc4b4-841a-4f1c-98d6-1b05fb983869.png)
Sobald man den Editor gestarted hat, kann man den Player oder die verschiedenen Räume bearbeiten:

![image.png](/.attachments/image-2c42456b-20e5-4d30-bccb-72215563443b.png)
Hier kann man die Attribute des Players und des Rooms(Description, name, ways, items..) ändern.

![image.png](/.attachments/image-9054479d-2d90-49f5-b329-65aa83c1bc61.png)
Um die gemachten Änderungen endgültig zu speichern, so dass sie beim nächsten Starten des Spiels verfügbar sind, verlassen Sie die verschiedenen Menüs mit dem Befehlen 'quit' und antworten 'yes', wenn Sie gefragt, werden, ob Sie Ihre Änderungen dauerhaft speichern möchten. Die Änderungen werden dann in die Datei 'database.JSON' geschrieben.

Alle Dateien, die zum Editor gehören sind im Package 'de.dhbw.project.levelEditor' gespeichert, außer die create- und edit-Methoden der Items, die in der jeweiligen Item-Klasse hinterlegt sind.
Um die Kommunikation mit dem User zu vereinfachen existiert die Klasse 'SimpleUserInput', die verschiedene Standard-Methoden zur Abfrage von User-Eingaben enthält.

Der Level-Editor besteht aus folgenden Klassen:


![LevelEditor_Klassendiagramm_Relationships.png](/.attachments/LevelEditor_Klassendiagramm_Relationships-14265928-84a2-4e78-82bd-6c00e186c868.png)

Beispielhafte Menüstrukturen sind:

Klasse Editor:
![LevelEditor_MenüStrukturEditor.png](/.attachments/LevelEditor_MenüStrukturEditor-c1049803-5a38-4f06-ab7c-33ce4c16fc79.png)

Klasse RoomEditor:
![LevelEditor_MenuStructureRoomEditor.png](/.attachments/LevelEditor_MenuStructureRoomEditor-38a39b60-cfda-4e1b-af22-c068d9ab0a34.png)

Klasse PlayerEditor:
![LevelEditor_MenüStrukturPlayerEditor.png](/.attachments/LevelEditor_MenüStrukturPlayerEditor-19bc13ad-50e7-425d-b183-4a41c795dc4c.png)