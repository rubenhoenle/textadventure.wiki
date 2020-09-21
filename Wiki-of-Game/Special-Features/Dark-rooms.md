**Was ist ein dunkler Raum?**
Einen dunklen Raum kann der Spieler nur betreten, wenn er eine aktive (bzw. angeschaltete) Lampe in seinem Inventar hat. Schaltet der Spieler die Lampe aus, solange er sich in einem dunklen Raum befindet, kann er keine Aktion durchführen, außer die Lampe wieder anzuschalten. Danach sind alle Aktionen wieder möglich, die der Raum bzw. das Spiel anbieten.

**Was ist, wenn der Spieler seine Lampe "dropt", solange er in einem dunklen Raum ist?**
Dies ist nicht möglich. Der Spieler kann kein Item droppen, das als Lampe erkannt ist (auch nicht aktive Lampen), solange er in einem dunklen Raum ist.

**Wie wird eine Lampe erstellt bzw. ins Spiel eingefügt?**
Eine Lampe kann als ganz normales Item in die JSON database eingefügt werden. Optimalerweise ist handelt es sich beim Typ um ein _Tool_. Der Name der Lampe (Itemname) muss jedoch zusätzlich in der Klasse Constants in die Liste LAMP_NAMES eingefügt werden (Achtung: Case sensitive!).
`public static final List<String> LAMP_NAMES = new ArrayList<>(
            Arrays.asList("freshly polished lamp", "oil lamp", "oil lamp", "pocket lamp"));`
Hinweis: Sind mehrere Lampen mit dem gleichen Namen im Spiel vorhanden (siehe _oil lamp_), muss der Name dieser mehrfach in diese Liste eingefügt werden (also für jede Lampe 1x der Name, egal ob dieser schon in der Liste enthalten ist).

**Einen dunklen Raum erstellen:**
Man keinen Raum dunkel machen, indem man im JSON im Raum das Attribut isDark auf true setzt. 
`"isDark": "true"`
Wird das Attribut auf false gesetzt, so ist der Raum hell (ganz normal). Wird das Attribut nicht gesetzt, ist der Raum automatisch hell.
