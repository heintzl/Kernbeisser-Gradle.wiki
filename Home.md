Willkommen beim Kernbeisser-Gradle wiki!

Hier findet sich alles mögliche an Information und Dokumentation zum Projekt - das wichtigste zuerst...
## Installation der Kernbeißer-Software
1. Installation von Java JDK 1.8, z.B.
   + für Debian-Linux:  
   `sudo apt update`  
   `sudo apt-get install openjdk-8-jrk`
   + für Windows: Links auf https://github.com/ojdkbuild/ojdkbuild folgen

2. Installation von MariaDB, z.B.:
   + für Debian-Linux:  
   `sudo apt update`  
   `sudo apt install mariadb-server`  
   `sudo mysql_secure_installation`
   + für Windows: Links auf https://mariadb.com/de/downloads/ folgen

3. Download des aktuellen Release der Kernbeißer-Software hier: https://github.com/julikiller98/Kernbeisser-Gradle/releases (s. unter Assets: kernbeisser_vXXX.tar.gz)
Das Paket enthält neben dem Java Build (meistens) auch eine Demo-Datenbank als .sql-Datei, die in die MariaDB eingespielt werden kann
(Achtung: Bereits vorhandene Versionen der Datenbank werden gelöscht!)
   + Linux Konsole: `sudo mysql -u root -p < kernbeisser_demo.sql`
   + Windows Konsole: `"%ProgramFiles%\MariaDB 10.{X}\bin\mysql" -u root -p < kernbeisser_demo.sql`

4. Anschließend die mysql-Konsole öffnen einen Applikations-Benutzer erstellen und Benutzerrechte vergeben mit:  
`sudo mysql -u root -p` bzw. `"%ProgramFiles%\MariaDB 10.{X}\bin\mysql" -u root -p`  
`MariaDB [(none)]> create user 'Application'@'localhost' identified by 'meinSupersicheresPasswort';`  
`MariaDB [(none)]> grant all on kernbeisser_demo.* to 'Application'@'localhost';`

5. Die Software in ein beliebiges Verzeichnis entpacken, unter Linux muss evtl. das Startskript als "Ausführbar" gekennzeichnet werden:  
`sudo chmod +x kernbeisser.sh`

6. Passwort des Applikations-Benutzers in `config.json` einstellen:  
`"password": "meinSupersicheresPasswort",`

7. Starten der Software aus dem Verzeichnis:
   + Linux: `./kernbeisser.sh eingeben oder über einen Launcher starten`
   + Windows: `StarteKernbeisser.bat` ausführen

## Anleitung zur Bearbeitung des Programms in Intellij Idea

_(IntelliJ Idea sollte als Entwicklungsumgebung eingesetzt werden, da die meisten Views mit dem IntelliJ GUI-Designer erstellt wurden)_

Schritte 1-4 der Installationsanleitung oben ausführen.

Nun kann man bei Intellij IDEA auf File->New->Project from Version Control->Git gehen, und dort die
Kernbeisser-Gradle URL und den Ordner eingeben, in dem das Projekt erstellt werden soll.

Die config.json aus dem production-Ordner in das root-Verzeichnis des Projektes kopieren und den dbAccess 
korrekt ausfüllen (mindestens url, username und passwort - encoding wird vom Programm automatisch auf UTF-8 gesetzt).
Nun ist es möglich, das Programm zu kompilieren und die kernbeisser.Main Funktion auszuführen (JDK 8).

## Erstellen eines Production Build mit idea
- Zunächst muss der java code des Intellij-idea-GUI-Designer erstellt werden. Hierfür muss in idea das Setting 
Editor -> GUI Designer -> Generate GUI into: von "Binary class files" auf "Java source code" umgestellt werden.
- Anschließend die Software zunächst mit idea bauen (Build -> Build Project CTRL+F9). Wenn dieser Schritt vergessen wird,
fehlen im Build anschließend Teile des Codes für das UI! 
- Das eigentliche Production Build wird mit gradle erstellt. Hierfür muss lediglich
der shadowJar-Job in build.gradle ausgeführt werden. Das fertige Build findet sich anschließend im Ordner libs.
- Das GUI Designer Setting muss anschließend für die weitere Entwicklung wieder auf "Binary class files" umgestellt werden,
da der GUI source code nicht in der Quellcode-Verwaltung gespeichert sein sollte, um die Sourcen übersichtlich zu halten.
Lediglich für major releases wird ein branch erstellt, der die GUI-sourcen enthält, so dass dieser branch ggf. ohne intellij-
Software gebaut werden kann. Diese branches werden nie in den master gemerged!