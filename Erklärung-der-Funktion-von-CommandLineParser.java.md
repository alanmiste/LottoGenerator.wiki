## CommandLineParser.java

Der Code in der Datei CommandLineParser.java analysiert die Parameter, die an die Anwendung von der Befehlszeile übergeben wurden, und wandelt sie in ein Array von Zeichenketten um. Hier ist eine schrittweise Erklärung des Codes:

1. Erzeugt ein Objekt vom Typ ArrayList, um die analysierten Parameter zu speichern.

2. Verwendet eine for-Schleife, um jedes Element im Array args zu analysieren und es zur ArrayList hinzuzufügen.

3. Anschließend wird die ArrayList in ein Array von Zeichenketten mithilfe der toArray()-Methode umgewandelt.

4. Schließlich werden die analysierten Parameter mithilfe der logEvent()-Methode aus der Datei Logger.java protokolliert.
