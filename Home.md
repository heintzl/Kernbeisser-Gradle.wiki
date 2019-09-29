Welcome to the Kernbeisser-Gradle wiki!
## Anleitung zum Aufsetzen des Programmes in Intellij Idea

Als erstes muss eine MariaDB aufgesetzt werden auf der anschließend eine Kernbeisser Datenbank mit
ein Nutzer der alle Rechte besitzt eingerichtet werden muss.

Nun kann man bei Intellij IDEA auf File->New->Project from Version Control->Git gehen und die
Kernbeisser-Grandle URL und den Ordner wo das Projekt erstellt werden soll eingeben.

Dann ist es möglich die kernbeisser.Main funktion auszuführen(JDK 8), anschließend werden sie nach den zugangsdaten
zur Datenbank fragen hierbei können sie auch ein Dataset übergeben um die daten von dem alten Programm zu
übernehmen.