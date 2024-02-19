## EurojackpotGenerator.java

Der Code in der Datei EurojackpotGenerator.java generiert Zahlen für das Eurojackpot-Spiel. Hier ist eine schrittweise Erklärung des Codes:

1. **Protokollierung des Starts der Zahlen-Generierung**: Beginnt mit der Protokollierung des Starts der Eurojackpot-Zahlen-Generierung in der Ereignisprotokolldatei mit der Funktion `logEvent()` aus der Datei Logger.java.

2. **Erzeugung einer Menge von Eurojackpot-Zahlen**: Erzeugt eine Menge (`Set`) von Eurojackpot-Zahlen mit `TreeSet`.

3. **Generierung der Eurojackpot-Zahlen**: Generiert Eurojackpot-Zahlen wie folgt: Generiert 5 Zahlen aus 50 Zahlen und dann zusätzlich zwei weitere Zahlen aus 10 Zahlen.

4. **Ausschluss von ausgeschlossenen Zahlen**: Die Zahlen, die in der Menge `excludedNumbers` enthalten sind, werden von der Generierung ausgeschlossen.

5. **Protokollierung der generierten Zahlen**: Nach der Generierung der Zahlen werden sie mit der Funktion `logEvent()` in der Ereignisprotokolldatei erfasst.

6. **Rückgabe der generierten Zahlen**: Die Menge der Zahlen wird in eine formatierte Zeichenfolge umgewandelt, die zurückgegeben wird.
