Die Kernbeißer Software einzurichten, braucht ein paar Schritte.
# Java VM installieren
Benötigt wird Java 8 (gleich bedeutend mit 1.8). Wer es noch nicht installiert hat, findet eine 100% freie Version hier: https://adoptopenjdk.net/upstream.html?variant=openjdk8&jvmVariant=hotspot **{muss es JDK sein oder reicht JRE?}**
# Datenbanksystem MariaDB installieren...
Statt MariaDB (Download hier: https://mariadb.org/download/) kann auch MySQL verwendet werden. Andere Datenbanksysteme funktionieren vielleicht auch, sofern sie eine jdbc Unterstützung haben
## ... und einrichten
Am Datenbankserver als Administrator anmelden, eine Datenbank (oder Schema) namens "kernbeisser" erstellen, einen user namens "Application" erstellen und diesem volle Zugriffsrechte auf kernbeisser gewähren
# Musterdaten bekommen
Diese wurden vor kurzem per Mail Kernbeißer-intern verteilt. Wer sie nicht hat, kennt evtl. jemanden, der jemanden kennt.
# Kernbeißer Software entpacken...
Die Kernbeißer Software hat keine spezielle Installationsroutine. Sie kommt als zip-Datei und muss lediglich entpackt werden
## ... und einrichten
Im Installationsverzeichnis gibt es eine Datei config.json. In dieser steht die Zeile

  `"DBAccess":{"Username":"Application","URL":"jdbc:mysql://localhost/kernbeisser"},`

Diese ändern in 

  `"DBAccess":{"Username":"Application","URL":"jdbc:mysql://localhost/kernbeisser","Password":"{geheim}"},`

und statt `{geheim}` das Passwort des oben in der Datenbank erstellten users "Application" eintragen. Je nach verwendetem Datenbanksystem muss u.U auch der URL geändert werden. _Hinweis: Das darf nur zum Testen so gemacht werden. Im Echtbetrieb steht das Passwort natürlich nicht lesbar an dieser Stelle..._
# Der erste Start: Grundeinrichtung
Im Installationsverzeichnis StarteKernbeisser.bat aufrufen. Beim ersten Start wird die Grundeinrichtung der Datenbank vorgenommen, dafür muss die Datei package.json aus den oben erwähnten Musterdaten ausgewählt werden, außerdem auf keinen Fall vergessen, einen Standard Admin zu erzeugen und sich das Passwort einzuprägen (es muss nicht stark sein, solange es nur ein Testlauf mit der Software ist...)
Wenn die Daten eingelesen sind, kann mit dem Benutzernamen "admin" und dem eben vergebenen Passwort die erste Anmeldung erfolgen.
# Viel Spaß
bei den ersten Gehversuchen mit der Software!
# Optional: Kornkraft Katalog einlesen
Nach der ersten Anmeldung kann optional noch der komplette Kornkraft Katalog eingelesen werden - z.B. für den Test von Gebindevorbestellungen. Hierzu den Menüpunkt "Programmeinstellungen bearbeiten" aufrufen und den Wert `UPDATE_CATALOG_FROM_INTERNET` von `false` auf `true` umstellen. Beim nächsten Start wird der Katalog aus dem Internet heruntergeladen (falls eine Verbindung besteht). Das kann einen Moment dauern. Danach ist der Katalog in der Datenbank hinterlegt und die Einstellung kann auf `false` zurück gesetzt werden.
