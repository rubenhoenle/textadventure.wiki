Die Klasse SimpleUserInput stellt verschienene Methoden zur Verfügung, um die Kommunikation mit dem User im Level-Editor zu Vereinfachen:

Beispielhaft sind nun ein paar Methoden aufgelistet:
```
public static WayState addMethodWayState(String name) {
        boolean exit = false;
        while (!exit) {
            System.out.println("Please enter the " + name + ":");
            String input = userInput.nextLine();
            if (EnumUtils.isValidEnum(WayState.class, input)) {
                return WayState.valueOf(input);
            } else {
                System.out.println("'" + input + "' isn't a valid WayState!");
                System.out.println("Valid WayStates are: " + String.join(", ", WayState.getAllNames()));
            }
        }
        return null;
    }
```
Die Methode addMethodWayState(String name) gibt auf der Konsole dem User eine Aufforderung zur Eingabe eines WayStates aus, und überprüft, ob dieser eine valider WayState ist. Ist dies nicht der Fall, so werden dem user die verschiedenen möglichen WayStates ausgegeben.

``` 
 public static Decision storeDialogue(String object) {
        while (true) {
            System.out.println("Enter 'store' to store the " + object
                    + ", 'edit' to enter the details again or 'q' to this operation");
            String input = SimpleUserInput.userInput.nextLine();
            input.toLowerCase();
            switch (input) {
            case "store":
                return Decision.SAVE;
            case "edit":
                return Decision.AGAIN;
            case "q":
                return Decision.ABBORT;
            }
        }
    }
```
Die Methode storeDialogue(String object) gibt einen Dialog aus, ob die Eingaben des Users so übernommen werden sollen oder nicht. Zurückgegeben wird der Enum Decision der Klasse SimpleUserInput.

```
    public static boolean deleteDialogue(String object, String description) {
        while (true) {
            System.out.println("Are you sure, you want delete the " + object + " " + description + "? (yes/no)");
            String input = SimpleUserInput.userInput.nextLine().toLowerCase();
            input.toLowerCase();
            switch (input) {
            case "yes":
                return true;
            case "y":
                return true;
            case "no":
                return false;
            case "n":
                return false;
            default:
                System.out.println("You've entered '" + input + "'.");
            }
        }
    }
```
Die Methode deleteDialogue(String object, String description) gibt einen Dialog aus, ob das Objekt 'object' wirklich gelöscht werden soll oder nicht, der Rückgabewert ist ein Boolean.
