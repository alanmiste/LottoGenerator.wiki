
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


***

## CommandLineParserTest

1. **testParseArguments_NormalCase()**: 
   - Prüft einen normalen Fall für die Argumentanalyse.
   - Erstellt eine Instanz von `CommandLineParser`.
   - Erstellt ein Array von Dummy-Argumenten.
   - Erstellt ein erwartetes Array von Argumenten.
   - Ruft `parseArguments()` auf, um die Argumente zu analysieren.
   - Vergleicht die erwarteten und tatsächlichen Arrays, um zu überprüfen, ob die Analyse korrekt durchgeführt wurde.

2. **testParseArgumentsEmptyArray()**: 
   - Prüft den Fall, dass keine Argumente vorhanden sind.
   - Erstellt eine Instanz von `CommandLineParser`.
   - Erstellt ein leeres Array von Argumenten.
   - Ruft `parseArguments()` auf, um die Argumente zu analysieren.
   - Vergleicht die erwarteten und tatsächlichen Arrays, um zu überprüfen, ob die Analyse korrekt durchgeführt wurde.

3. **testParseArgumentsSingleArgument()**: 
   - Prüft den Fall, dass nur ein Argument vorhanden ist.
   - Erstellt eine Instanz von `CommandLineParser`.
   - Erstellt ein Array mit einem Argument.
   - Ruft `parseArguments()` auf, um das Argument zu analysieren.
   - Vergleicht die erwarteten und tatsächlichen Arrays, um zu überprüfen, ob die Analyse korrekt durchgeführt wurde.

4. **testParseArgumentsWithCommas()**: 
   - Prüft den Fall, dass ein Argument Kommata enthält.
   - Erstellt eine Instanz von `CommandLineParser`.
   - Erstellt ein Array mit einem Argument, das Kommata enthält.
   - Ruft `parseArguments()` auf, um das Argument zu analysieren.
   - Vergleicht die erwarteten und tatsächlichen Arrays, um zu überprüfen, ob die Analyse korrekt durchgeführt wurde.

5. **testParseArgumentsWithSpecialCharacters()**: 
   - Prüft den Fall, dass ein Argument Sonderzeichen enthält.
   - Erstellt eine Instanz von `CommandLineParser`.
   - Erstellt ein Array mit einem Argument, das Sonderzeichen enthält.
   - Ruft `parseArguments()` auf, um das Argument zu analysieren.
   - Vergleicht die erwarteten und tatsächlichen Arrays, um zu überprüfen, ob die Analyse korrekt durchgeführt wurde.

6. **testParseArgumentsWithMixedCase()**: 
   - Prüft den Fall, dass ein Argument Groß- und Kleinschreibung enthält.
   - Erstellt eine Instanz von `CommandLineParser`.
   - Erstellt ein Array mit einem Argument, das eine Mischung aus Groß- und Kleinschreibung enthält.
   - Ruft `parseArguments()` auf, um das Argument zu analysieren.
   - Vergleicht die erwarteten und tatsächlichen Arrays, um zu überprüfen, ob die Analyse korrekt durchgeführt wurde.

7. **testParseArgumentsWithInvalidInputs()**: 
   - Prüft den Fall, dass ungültige Argumente analysiert werden.
   - Erstellt eine Instanz von `CommandLineParser`.
   - Erstellt ein Array mit ungültigen Argumenten.
   - Ruft `parseArguments()` auf, um die Argumente zu analysieren.
   - Vergleicht die erwarteten und tatsächlichen Arrays, um zu überprüfen, ob die Analyse korrekt durchgeführt wurde.

Diese Tests werden durchgeführt, um sicherzustellen, dass die Funktion `parseArguments()` korrekt ausgeführt wird und angemessen auf verschiedene Eingabezustände reagiert.


***

## EurojackpotGeneratorTest

1. **testGenerateNumbersExcludedNumbers()**: 
   - Erstellt eine Instanz von `EurojackpotGenerator`.
   - Erstellt eine Menge von ausgeschlossenen Zahlen.
   - Ruft `generateNumbers()` auf, um die Zahlen zu generieren, und übergibt die Menge der ausgeschlossenen Zahlen.
   - Überprüft, ob die generierten Zahlen die ausgeschlossenen Zahlen nicht enthalten.

2. **testGenerateNumbersCorrectFormat()**: 
   - Erstellt eine Instanz von `EurojackpotGenerator`.
   - Ruft `generateNumbers()` auf, um die Zahlen mit einer leeren Menge zu generieren.
   - Überprüft das korrekte Format der generierten Zahlen.
   - Überprüft, ob die generierten Zahlen zum richtigen Bereich gehören.

3. **testGenerateNumbersNoExclusions()**: 
   - Erstellt eine Instanz von `EurojackpotGenerator`.
   - Ruft `generateNumbers()` auf, um die Zahlen ohne Ausnahmen zu generieren.
   - Überprüft die richtige Anzahl der generierten Zahlen.
   - Überprüft, ob die Zahlen zum richtigen Bereich gehören.
   - Überprüft, ob keine duplizierten Zahlen vorhanden sind.

4. **testGenerateNumbersWithExclusions()**: 
   - Erstellt eine Instanz von `EurojackpotGenerator`.
   - Erstellt eine Menge von ausgeschlossenen Zahlen.
   - Ruft `generateNumbers()` auf, um die Zahlen mit der Menge der ausgeschlossenen Zahlen zu generieren.
   - Überprüft die richtige Anzahl der generierten Zahlen.
   - Überprüft, ob die Zahlen zum richtigen Bereich gehören.
   - Überprüft, ob keine duplizierten Zahlen vorhanden sind.
   - Überprüft, ob die ausgeschlossenen Zahlen nicht in den generierten Zahlen enthalten sind.

5. **testGenerateNumbersCorrectSize()**: 
   - Erstellt eine Instanz von `EurojackpotGenerator`.
   - Ruft `generateNumbers()` auf, um die Zahlen ohne Ausnahmen zu generieren.
   - Überprüft die richtige Anzahl der generierten Zahlen.

6. **testGenerateNumbersOrdered()**: 
   - Erstellt eine Instanz von `EurojackpotGenerator`.
   - Ruft `generateNumbers()` auf, um die Zahlen ohne Ausnahmen zu generieren.
   - Überprüft die richtige Reihenfolge der generierten Zahlen.

7. **testGenerateNumbersWithInvalidExclusions()**: 
   - Erstellt eine Instanz von `EurojackpotGenerator`.
   - Erstellt eine Menge von ungültigen ausgeschlossenen Zahlen.
   - Ruft `generateNumbers()` auf, um die Zahlen mit der Menge der ungültigen ausgeschlossenen Zahlen zu generieren.
   - Überprüft die richtige Anzahl der generierten Zahlen.
   - Überprüft, ob die Zahlen zum richtigen Bereich gehören.
   - Überprüft, ob keine duplizierten Zahlen vorhanden sind.
   - Überprüft, ob die ungültigen ausgeschlossenen Zahlen nicht in den generierten Zahlen enthalten sind.


***

## LottoGeneratorTest

1. **testGenerateNumbers()**: 
   - Erstellt eine Instanz von `LottoGenerator`.
   - Erstellt eine Menge von ausgeschlossenen Zahlen.
   - Ruft `generateNumbers()` auf, um die Zahlen zu generieren, und übergibt die Menge der ausgeschlossenen Zahlen.
   - Teilt die generierten Zahlen in ein Array auf.
   - Überprüft, ob die richtige Anzahl von Zahlen generiert wurde.
   - Überprüft, ob die generierten Zahlen im gültigen Bereich (1-49) liegen.
   - Überprüft, ob die generierten Zahlen eindeutig sind.
   - Überprüft, ob die generierten Zahlen keine ausgeschlossenen Zahlen enthalten.

2. **testGeneratedNumbersInRange()**: 
   - Erstellt eine Instanz von `LottoGenerator`.
   - Erstellt eine Menge von ausgeschlossenen Zahlen.
   - Ruft `generateNumbers()` auf, um die Zahlen zu generieren, und übergibt die Menge der ausgeschlossenen Zahlen.
   - Teilt die generierten Zahlen in ein Array auf.
   - Überprüft, ob die generierten Zahlen im gültigen Bereich (1-49) liegen.

3. **testGeneratedNumbersUnique()**: 
   - Erstellt eine Instanz von `LottoGenerator`.
   - Erstellt eine Menge von ausgeschlossenen Zahlen.
   - Ruft `generateNumbers()` auf, um die Zahlen zu generieren, und übergibt die Menge der ausgeschlossenen Zahlen.
   - Teilt die generierten Zahlen in ein Array auf.
   - Überprüft, ob die generierten Zahlen eindeutig sind.

4. **testExcludedNumbersNotGenerated()**: 
   - Erstellt eine Instanz von `LottoGenerator`.
   - Erstellt eine Menge von ausgeschlossenen Zahlen.
   - Ruft `generateNumbers()` auf, um die Zahlen zu generieren, und übergibt die Menge der ausgeschlossenen Zahlen.
   - Teilt die generierten Zahlen in ein Array auf.
   - Überprüft, ob die generierten Zahlen keine ausgeschlossenen Zahlen enthalten.


***

## UnluckyNumbersManagerTest

1. **testLoadUnluckyNumbersFromFile()**: 
   - Erstellt eine temporäre Datei mit einigen unglücklichen Zahlen.
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Ruft `loadUnluckyNumbersFromFile()` auf, um die unglücklichen Zahlen aus der Datei zu laden.
   - Vergleicht die geladenen Zahlen mit den erwarteten Zahlen.
   - Reinigt die temporäre Datei nach dem Test.

2. **testSaveUnluckyNumbersToFile()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt unglückliche Zahlen hinzu.
   - Ruft `saveUnluckyNumbersToFile()` auf, um die unglücklichen Zahlen in eine Datei zu speichern.
   - Überprüft, ob die gespeicherten Zahlen mit den erwarteten Zahlen übereinstimmen, indem die Datei gelesen wird.

3. **testAddUnluckyNumber()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt unglückliche Zahlen hinzu.
   - Überprüft, ob die hinzugefügten Zahlen korrekt sind.

4. **testAddUnluckyNumber_InvalidNumber()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt eine ungültige Zahl hinzu.
   - Überprüft, ob die ungültige Zahl nicht hinzugefügt wurde.

5. **testRemoveUnluckyNumber()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt unglückliche Zahlen hinzu.
   - Entfernt eine unglückliche Zahl.
   - Überprüft, ob die entfernte Zahl korrekt entfernt wurde.

6. **testRemoveNonExistingUnluckyNumber()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt unglückliche Zahlen hinzu.
   - Entfernt eine nicht vorhandene unglückliche Zahl.
   - Überprüft, ob die nicht vorhandene Zahl nicht entfernt wurde.

7. **testIsValidNumberValid()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Überprüft, ob gültige Zahlen als gültig erkannt werden.

8. **testIsValidNumberInvalid()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Überprüft, ob ungültige Zahlen als ungültig erkannt werden.

9. **testGetUnluckyNumbers()**: 
   - Erstellt eine Instanz von `UnluckyNumbersManager`.
   - Fügt unglückliche Zahlen hinzu.
   - Ruft `getUnluckyNumbers()` auf, um die unglücklichen Zahlen zu erhalten.
   - Überprüft, ob die zurückgegebenen Zahlen korrekt sind.


***

## LoggerTest

1. **Importieren von Paketen und Bibliotheken:**
   Die Datei beginnt mit dem Importieren von Paketen und Bibliotheken, die für JUnit-Tests benötigt werden.

2. **Definition des Logdateinamens:**
   Es wird eine Variable definiert, die den Namen der Logdatei enthält, die in den Tests verwendet werden soll.

3. **Lesen des Inhalts der Logdatei:**
   Die Funktion `readLogFile()` wird definiert, um den Inhalt der Logdatei aus dem System zu lesen.

4. **Testen des Ereignisprotokolls:**
   In diesem Test wird ein Ereignis mit der Funktion `Logger.logEvent()` protokolliert und dann überprüft, ob es ordnungsgemäß protokolliert wurde.

5. **Testen des Fehlerprotokolls:**
   In diesem Test wird ein Fehler mit der Funktion `Logger.logError()` protokolliert und dann überprüft, ob er ordnungsgemäß protokolliert wurde.

6. **Testen der Erstellung der Logdatei:**
   In diesem Test wird überprüft, ob die Logdatei ordnungsgemäß erstellt wurde, indem die Funktion `Files.exists()` verwendet wird.

7. **Testen des Ereignisprotokolls mit korrektem Datums-/Uhrzeitformat:**
   In diesem Test wird überprüft, ob das Ereignisprotokoll mit dem korrekten Datums-/Uhrzeitformat protokolliert wurde.

8. **Testen des Ereignisprotokolls beim Beenden der Anwendung:**
   In diesem Test wird überprüft, ob das Ereignisprotokoll beim Beenden der Anwendung protokolliert wurde.

9. **Überprüfen, ob der Inhalt der Logdatei nicht leer ist:**
   In diesem Test wird überprüft, ob der Inhalt der Logdatei nicht leer ist, indem die Funktion `assertNotNull()` verwendet wird.
