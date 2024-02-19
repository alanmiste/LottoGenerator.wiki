## Main.java

Main.java ist der Einstiegspunkt für die Ausführung der Anwendung und führt die folgenden Schritte aus:

1. Beginnt mit der Protokollierung des Anwendungsstarts im Ereignisprotokoll unter Verwendung der `logEvent()`-Funktion aus der Datei Logger.java.

2. Erstellt eine Instanz von `CommandLineParser`, um die an die Anwendung übergebenen Parameter zu analysieren.

3. Verwendet `CommandLineParser` zur Analyse der Parameter und speichert das Ergebnis in `parsedArgs`.

4. Erstellt eine Instanz von `LotteryGenerator` und wählt den Spieltyp (Lotto 6aus49 oder Eurojackpot) basierend auf dem ersten übergebenen Parameter aus.

5. Wenn zusätzliche Parameter vorhanden sind (wie "-add", "-remove" oder "-display"), führt er den entsprechenden Befehl aus und verwaltet die unglücklichen Zahlen mithilfe der Funktionen `addUnluckyNumbers()`, `removeUnluckyNumbers()` und `displayUnluckyNumbers()`.

6. Lädt die unglücklichen Zahlen aus ihrer Textdatei mit `UnluckyNumbersManager` und zeigt sie an, wenn der Befehl "-display" vorhanden ist.

7. Generiert die Zahlen mithilfe des entsprechenden Zahlen-Generators (Lotto oder Eurojackpot) mit `generateNumbers()`.

8. Zeigt die generierten Zahlen dem Benutzer an und protokolliert sie im Ereignisprotokoll mit `logEvent()`.

Diese Schritte bieten dem Benutzer ein Erlebnis beim Ausführen und Verwalten von Zahlen in der Lotterieanwendung.
