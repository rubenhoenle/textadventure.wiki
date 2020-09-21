## Neues Kommando hinzufügen

1. **neue Klasse**: Command-Klasse anlegen im Package "commands"
(z.B. MoveCommand)

2. **Vererbung**: die Klasse erbt von AutoCommand

3. **Patterns**: die Methode getPattern enthält alle möglichen Matches
Das speziefischte Pattern muss dabei an erster Stelle stehen, das "ungenauste" an letzter Stelle.
_Beispiel:_
```
@Override
public String[] getPattern() {
	String[] patterns = {
		"(put|lay)[ down] <item>+ on <target>+",
		"(put down|lay down|drop) <item>+"
	};
	return patterns;
}
```
Erlaubt sind:
- (x|y) = x oder y
- [ word] = optionales Wort
- <item> = beliebiges Wort, das im String "item" gespeichert wird
- <item>+ = beliebig viele Worte, die in der Liste "item" gespeichert werden
- ACHTUNG: bitte nicht <item>+[ down], da evtl nicht erkannt wird, ob das down zum Item gehört
	
4. **Funktionalität**: Die Implementierung des Kommandos erfolgt in der Methode "execute"

5. **Attribute**: Soll z.B. ein Item (<item>+) gematched werden, wird dieses automatisch im Attribut gespeichert. In der Annotation muss derselbe Name stehen wie im Pattern.
_Beispiel:_
```
	@PatternName(key="item")
	public List<String> item;
	@PatternName(key="target")
	public List<String> target;
```	
	
6. **Kommando registrieren**: In der Klasse Zork in der Mathode "registerCommands" die neue Klasse hinzufügen
_Beispiel:_
`commands.register(new MoveCommand());`