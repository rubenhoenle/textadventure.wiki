**Beschreibung des Features:**
Dieses Feature sollte es dem User erlauben, die vorher getätigten Eingaben über die Pfeiltasten (hoch bzw. runter) erneut in die Eingabe zu holen und diese bei Bedarf bearbeiten zu können (wie in einem Terminal in z.B. Linux).

**Problem**
Leider kann man die Eingaben in Java nicht setzen, ohne dass diese direkt eingelesen werden. 
Quellen hierfür:
- https://stackoverflow.com/questions/58890256/edit-a-given-string-over-the-console-in-java?noredirect=1&lq=1
- https://stackoverflow.com/questions/22518594/java-populating-scanner-with-default-value-on-scanner-nextline

**alternativer Lösungsweg:**
Es gibt jedoch einen alternativen Weg, bei dem nicht die Konsole (und somit System.out bzw. System.in verwendet wird), sondern ein eigenes JFrame, in das eine JTextArea platziert wird, auf der Text ausgegeben und eingelesen kann. 
Quelle: https://stackoverflow.com/questions/26501306/jtextfield-records-inputs-history-like-from-terminal

**Grund für die Beerdigung dieses Features:** 
An sich wurde der alternative Lösungsweg soweit implementiert. Es wäre jedoch ein sehr großer Aufwand gewesen, alle Ausgaben über ein Objekt der selbst geschriebenen Terminal Klasse auszugeben und allgemein war dieses Konzept anfällig für Bugs. Da beispielsweise auch der automatische Zeilenumbruch mit diesem Lösungsweg nicht mehr verfügbar gewesen wäre, haben wir uns entschieden, auf dieses Feature zu verzichten.



