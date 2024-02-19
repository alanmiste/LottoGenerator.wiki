## Main.java

Main.java ist der Einstiegspunkt für die Ausführung der Anwendung und führt die folgenden Schritte aus:

1. Beginnt mit der Protokollierung des Anwendungsstarts im Ereignisprotokoll unter Verwendung der `logEvent()`-Funktion aus der Datei Logger.java.

2. Erstellt eine Instanz von `CommandLineParser`, um die an die Anwendung übergebenen Parameter zu analysieren.

3. Verwendet `CommandLineParser` zur Analyse der Parameter und speichert das Ergebnis in `parsedArgs`.

4. Erstellt eine Instanz von `LotteryGenerator` und wählt den Spieltyp (Lotto 6aus49 oder Eurojackpot) basierend auf dem ersten übergebenen Parameter aus.

5. Wenn zusätzliche Parameter vorhanden sind (wie "-add", "-remove" oder "-display"), führt er den entsprechenden Befehl aus und verwaltet die unglücklichen Zahlen mithilfe der Funktionen `addUnluckyNumbers()`, `removeUnluckyNumbers()` und `displayUnluckyNumbers()`.


***


## CommandLineParser.java

Der Code in der Datei CommandLineParser.java analysiert die Parameter, die an die Anwendung von der Befehlszeile übergeben wurden, und wandelt sie in ein Array von Zeichenketten um. Hier ist eine schrittweise Erklärung des Codes:

1. Erzeugt ein Objekt vom Typ ArrayList, um die analysierten Parameter zu speichern.

2. Verwendet eine for-Schleife, um jedes Element im Array args zu analysieren und es zur ArrayList hinzuzufügen.

3. Anschließend wird die ArrayList in ein Array von Zeichenketten mithilfe der toArray()-Methode umgewandelt.

4. Schließlich werden die analysierten Parameter mithilfe der logEvent()-Methode aus der Datei Logger.java protokolliert.


6. Lädt die unglücklichen Zahlen aus ihrer Textdatei mit `UnluckyNumbersManager` und zeigt sie an, wenn der Befehl "-display" vorhanden ist.

7. Generiert die Zahlen mithilfe des entsprechenden Zahlen-Generators (Lotto oder Eurojackpot) mit `generateNumbers()`.

8. Zeigt die generierten Zahlen dem Benutzer an und protokolliert sie im Ereignisprotokoll mit `logEvent()`.

Diese Schritte bieten dem Benutzer ein Erlebnis beim Ausführen und Verwalten von Zahlen in der Lotterieanwendung.

***

## LotteryGenerator.java

Der Code in dieser Datei definiert eine Schnittstelle namens `LotteryGenerator`. Hier ist eine schrittweise Erklärung des Codes:

1. **Die Schnittstelle `LotteryGenerator`**: Diese Schnittstelle definiert die einzige Methode, die benötigt wird, um Lotterienummern zu generieren.

2. **Die Methode `generateNumbers`**: Diese Methode muss von jeder Klasse implementiert werden, die diese Schnittstelle implementieren möchte. Sie akzeptiert eine Menge von ausgeschlossenen Zahlen als Parameter und gibt eine Zeichenfolge zurück, die die generierten Zahlen enthält.


***

## EurojackpotGenerator.java

Der Code in der Datei EurojackpotGenerator.java generiert Zahlen für das Eurojackpot-Spiel. Hier ist eine schrittweise Erklärung des Codes:

1. **Protokollierung des Starts der Zahlen-Generierung**: Beginnt mit der Protokollierung des Starts der Eurojackpot-Zahlen-Generierung in der Ereignisprotokolldatei mit der Funktion `logEvent()` aus der Datei Logger.java.

2. **Erzeugung einer Menge von Eurojackpot-Zahlen**: Erzeugt eine Menge (`Set`) von Eurojackpot-Zahlen mit `TreeSet`.

3. **Generierung der Eurojackpot-Zahlen**: Generiert Eurojackpot-Zahlen wie folgt: Generiert 5 Zahlen aus 50 Zahlen und dann zusätzlich zwei weitere Zahlen aus 10 Zahlen.

4. **Ausschluss von ausgeschlossenen Zahlen**: Die Zahlen, die in der Menge `excludedNumbers` enthalten sind, werden von der Generierung ausgeschlossen.

5. **Protokollierung der generierten Zahlen**: Nach der Generierung der Zahlen werden sie mit der Funktion `logEvent()` in der Ereignisprotokolldatei erfasst.

6. **Rückgabe der generierten Zahlen**: Die Menge der Zahlen wird in eine formatierte Zeichenfolge umgewandelt, die zurückgegeben wird.


***

## LottoGenerator.java

Der Code in dieser Datei generiert Zahlen für das Spiel "Lotto 6aus49". Hier ist eine schrittweise Erklärung des Codes:

1. **Klasse `LottoGenerator`**: Diese Klasse implementiert das Interface `LotteryGenerator` und generiert Lottozahlen.

2. **Die Methode `generateNumbers`**: Diese Methode generiert Lottozahlen. Sie generiert 6 zufällige Zahlen zwischen 1 und 49, unter Ausschluss der Zahlen in der ausgeschlossenen Menge. Dann werden die generierten Zahlen protokolliert und in eine Zeichenfolge konvertiert.

3. **Die Variable `lottoNumbers`**: Diese Variable wird verwendet, um die generierten Lottozahlen zu speichern.

4. **Die Schleife**: Eine Schleife wird verwendet, um sicherzustellen, dass 6 eindeutige Zahlen generiert werden.

5. **Ereignisprotokoll**: Der Beginn und das Ende des Lottozahlen-Generierungsprozesses werden im Ereignisprotokoll festgehalten.


***

## UnluckyNumbersManager.java

Der Code in dieser Datei verwaltet das Hinzufügen, Entfernen und Speichern von unglücklichen Zahlen in einer Textdatei. Hier ist eine schrittweise Erklärung des Codes:

1. **Klasse `UnluckyNumbersManager`**: Diese Klasse verwaltet den Prozess des Umgangs mit unglücklichen Zahlen.

2. **Die Konstante `UNLUCKY_NUMBERS_FILE`**: Diese Konstante enthält den Namen der Datei, in der die unglücklichen Zahlen gespeichert sind.

3. **Die Variable `unluckyNumbers`**: Diese Variable wird verwendet, um die Menge der unglücklichen Zahlen zu speichern.

4. **Die Methode `loadUnluckyNumbersFromFile`**: Diese Methode lädt die unglücklichen Zahlen aus der Datei und speichert sie in der Menge `unluckyNumbers`.

5. **Die Methode `saveUnluckyNumbersToFile`**: Diese Methode speichert die unglücklichen Zahlen aus der Menge `unluckyNumbers` in die Datei.

6. **Die Methode `addUnluckyNumber`**: Diese Methode fügt eine unglückliche Zahl zur Menge `unluckyNumbers` hinzu, nachdem die Gültigkeit der Zahl überprüft wurde.

7. **Die Methode `removeUnluckyNumber`**: Diese Methode entfernt eine unglückliche Zahl aus der Menge `unluckyNumbers`, nachdem überprüft wurde, ob sie vorhanden ist.

8. **Die Methode `isValidNumber`**: Diese Methode überprüft die Gültigkeit einer Zahl im Hinblick auf den gültigen Bereich der unglücklichen Zahlen.

9. **Die Methode `getUnluckyNumbers`**: Diese Methode gibt die Menge der unglücklichen Zahlen zurück.


***

## Logger.java

Der Code in der Datei Logger.java zeichnet Ereignisse und Fehler in einer Textdatei auf. Hier ist eine schrittweise Erklärung des Codes:

1. **Die Konstanten `LOG_FILE_NAME` und `LOG_DIRECTORY`**: Diese Konstanten enthalten den Dateinamen und den Pfad, in dem das Ereignis- und Fehlerprotokoll gespeichert wird.

2. **Die Variablen `dateTimeFormatter` und `now`**: Diese Variablen bestimmen das Format des aktuellen Datums und der aktuellen Uhrzeit.

3. **Die Methode `logEvent`**: Diese Methode zeichnet ein neues Ereignis in das Protokoll auf, zusammen mit dem aktuellen Datum und der aktuellen Uhrzeit.

4. **Die Methode `logError`**: Diese Methode zeichnet Fehlermeldungen im Protokoll auf, zusammen mit einer spezifischen Fehlermeldung.

5. **Die Methode `createLogFileIfNotExists`**: Diese Methode erstellt die Protokolldatei, wenn sie noch nicht vorhanden ist.


***

