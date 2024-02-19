# Erklärung der Unit-Tests

***

## MainTest

1. **testAddUnluckyNumbers()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Ruft die Methode `addUnluckyNumbers()` in `Main.java` auf, um unglückliche Zahlen (die als Parameter übergeben wurden) zu `UnluckyNumbersManager` hinzuzufügen.
   - Überprüft, ob die Zahlen erfolgreich zu `UnluckyNumbersManager` hinzugefügt wurden.

2. **testAddInvalidUnluckyNumbers()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Versucht, ungültige unglückliche Zahlen (die als Parameter übergeben wurden) zu `UnluckyNumbersManager` hinzuzufügen, indem die Methode `addUnluckyNumbers()` in `Main.java` aufgerufen wird.
   - Überprüft, ob die ungültigen Zahlen nicht zu `UnluckyNumbersManager` hinzugefügt wurden.

3. **testRemoveUnluckyNumbers()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt einige unglückliche Zahlen zu `UnluckyNumbersManager` hinzu.
   - Ruft die Methode `removeUnluckyNumbers()` in `Main.java` auf, um einige Zahlen aus `UnluckyNumbersManager` zu entfernen.
   - Überprüft, ob die Zahlen erfolgreich aus `UnluckyNumbersManager` entfernt wurden.

4. **testRemoveInvalidUnluckyNumbers()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt einige unglückliche Zahlen zu `UnluckyNumbersManager` hinzu.
   - Versucht, ungültige unglückliche Zahlen (die als Parameter übergeben wurden) aus `UnluckyNumbersManager` zu entfernen, indem die Methode `removeUnluckyNumbers()` in `Main.java` aufgerufen wird.
   - Überprüft, ob die vorhandenen unglücklichen Zahlen nicht aus `UnluckyNumbersManager` entfernt wurden und die ungültigen Zahlen ebenfalls nicht entfernt wurden.

5. **testDisplayUnluckyNumbers()**: 
   - Leitet die Ausgabe von `displayUnluckyNumbers()` in `Main.java` um, um sie mit dem erwarteten Ausgabewert zu vergleichen.

6. **testMainWithInvalidGameType()**: 
   - Leitet die Fehlerausgabe von der Hauptmethode `main()` in `Main.java` um, wenn ein ungültiger Spieltyp übergeben wird, und überprüft dann, ob die erwartete Fehlermeldung vorhanden ist.

7. **testMainWithDefaultGameType()**: 
   - Leitet die Ausgabe von der Hauptmethode `main()` in `Main.java` um, wenn die Anwendung ohne Parameter gestartet wird, und überprüft dann, ob die erwartete Nachricht vorhanden ist.

8. **testMainWithEurojackpot()**: 
   - Leitet die Ausgabe von der Hauptmethode `main()` in `Main.java` um, wenn "eurojackpot" als Parameter übergeben wird, und überprüft dann, ob die erwartete Nachricht vorhanden ist.
