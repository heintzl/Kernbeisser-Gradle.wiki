Welcome to the Kernbeisser-Gradle wiki!
## Anleitung zum Aufsetzen des Programmes in Intellij Idea

Als erstes muss eine MariaDB aufgesetzt werden auf der anschließend eine Kernbeisser Datenbank mit
einem Nutzer, der alle Rechte für die Datenbank besitzt, eingerichtet werden muss. Eine Test-Datenbank findet sich im
jeweils aktuellen Release unter Assets: im tar.gz findet sich neben einem Production Build der Software
ein Datenbank-Backup "kernbeisser_demo.sql", das über die mysql-Konsole hergestellt werden kann. 

`sudo mysql -u root -p < kernbeisser_demo.sql`

Anschließend die mysql-Konsole öffnen und Benutzerrechte vergeben mit:

`sudo mysql -u root -p`

`MariaDB [(none)]> grant all on kernbeisser_demo.* to 'Application'@'localhost';`

Nun kann man bei Intellij IDEA auf File->New->Project from Version Control->Git gehen und die
Kernbeisser-Gradle URL und den Ordner wo das Projekt erstellt werden soll eingeben.

Die config.json aus dem production-Ordner in das root-Verzeichnis des Projektes kopieren und den dbAccess 
korrekt ausfüllen (mindestens url, username und passwort - encoding wird vom Programm automatisch auf UTF-8 gesetzt).
Nun ist es möglich die kernbeisser.Main Funktion auszuführen (JDK 8).

## Erstellen eines Production Build mit idea
- Zunächst muss der java code des Intellij-idea-GUI-Designer erstellt werden. Hierfür muss in idea das Setting 
Editor -> GUI Designer -> Generate GUI into: von "Binary class files" auf "Java source code" umgestellt werden.
- Anschließend die Software zunächst mit idea bauen (Build -> Build Project CTRL+F9). Wenn dieser Schritt vergessen wird,
fehlen im Build anschließend das UI! 
- Das eigentliche Production Build wird mit gradle erstellt. Hierfür muss lediglich
der Befehl shadowJar-Job in build.gradle ausgeführt werden. Das fertige Build findet sich anschließend im Ordner libs.
- Das GUI Designer Setting muss anschließend für die weitere Entwicklung wieder auf "Binary class files" umgestellt werden,
da der GUI source code nicht in der Quellcode-Verwaltung gespeichert sein sollte, um die Sourcen übersichtlich zu halten.
Lediglich für major releases wird ein branch erstellt, der die GUI-sourcen enthält, so dass dieser branch ggf. ohne intellij-
Software gebaut werden kann. Diese branches werden nie in den master gemerged!