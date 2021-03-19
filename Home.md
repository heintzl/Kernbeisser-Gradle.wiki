Welcome to the Kernbeisser-Gradle wiki!
## Anleitung zum Aufsetzen des Programmes in Intellij Idea

Als erstes muss eine MariaDB aufgesetzt werden auf der anschließend eine Kernbeisser Datenbank mit
ein Nutzer der alle Rechte besitzt eingerichtet werden muss.

Nun kann man bei Intellij IDEA auf File->New->Project from Version Control->Git gehen und die
Kernbeisser-Grandle URL und den Ordner wo das Projekt erstellt werden soll eingeben.

Dann ist es möglich die kernbeisser.Main funktion auszuführen(JDK 8), anschließend werden sie nach den zugangsdaten
zur Datenbank fragen hierbei können sie auch ein Dataset übergeben um die daten von dem alten Programm zu
übernehmen.

## Erstellen eines Production Build mit idea
Project Structure -> Artifacts -> Add -> jar -> From Modules with Dependencies
- Main Klasse auswählen: "kernbeisser.Main"
- Bei JAR Files from Libraries "copy to the output directory and link via manifest" auswählen
- Manifest Ordner auswählen: "(ProjectFolder)\src\main\resources\META-INF"
- Ok
- Nun auf kernbeisser.jar gehen META-INF ordner auswählen und die src/main/resources/META-INF/persistence.xml mit dem kleinen Plus hinzufügen.
- Dann noch neben dem META-INF Ordner in der Jar die src/main/resources/log4j2.properties und ~/jasperreports.extension.properties Datei enhinzufügen.
- Ebenfalls neben dem META-INF Ordner einen Ornder "fonts" hinzufügen und mit dem Plus "directory content" den Inhalt des Ordners src/main/resources/fonts hineinpacken
- Im root einen Ornder "reprots" hinzufügen mit dem Inhalt des Ordners reports 
- Schließlich noch der root den Inhalt des production ordner hinzufügen.
- Apply, bauen und fertig.

Artifact Root:
<output root>

kernbeisser.jar

L->META-INF

l L-> persistence.xml

l L-> MANIFEST.MF

L-> log4j2.properties

Gradle Libs..