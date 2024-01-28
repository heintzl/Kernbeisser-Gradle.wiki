# Aufgabenstellung
Es gibt so ein paar "Aufräumarbeiten" in den Stamm-Daten der Software (Artikel, Zuschlaggruppen, Preislisten, Benutzer etc.), die in der Software echt schwierig durchzuführen sind, weil dafür "Massenbearbeitungswerkzeuge" erforderlich sind. Diese Werkzeuge zu entwickeln, verursacht aber wiederum so viel Aufwand, dass man es dann auch gleich "von Hand" tun könnte.
Viele solche Massenbearbeitungen könnten schön in tabellarischer Form durchgeführt werden - LibreOffice lässt grüßen (wer unbedingt will, kann auch teure proprietäre XL-Software dafür nehmen...). Nur dafür müssen die Daten erst in die Tabelle hineinkommen und anschließend ins Programm zurückübernommen werden. Die Ausgabe in Tabellen klappt ganz gut mit SQL - s. Daten-Export. Ein (teilweise) geeignetes Format für die Zurückführung ist dsa CSV-Format (Es stellt sich etwas schwierig an, wenn es um Texte geht, denn diese können das CSV-Trennzeichen enthalten und die wegen des schei?-Encodings ungünstigen Umlaute und das bei Kernbeißer besonders heiß begehrte Esszett.)
Dennoch soll es für einen ersten Schritt reichen. Hier kommt die Anleitung zur ersten Version des ultimativen krassen generischen reflection-basierten Kernbeißer CSV-Imports!
# Was geht?
* Es können Datensätze von beliebigen in der Datenbank gespeicherten Objekten mit neuen Attributwerten aktualisiert werden
* Dabei können auch Referenzen auf andere Objekte gesetzt werden (z.B. der Lieferant beim Artikel), wenn ein eindeutiger Kennzeichner für dieses Objekt vorhanden ist (z.B. die id, der Name oder das Kürzel des Lieferanten)
* Die Definition, welche Daten wohin geschrieben werden sollen, wird in den ersten Zeilen der Importdatei gegeben
* Das Objekt, das geändert werden soll, kann ggf. über mehrere Attribute festgelegt werden (etwa Lieferant und Lieferantennummer beim Artikel)
* Import von CSV-Dateien im UTF-Format ohne BOM, sofern keine allzu krassen Texte drin enthalten sind
# Was geht nicht?
* Es können keine Datensätze hinzugefügt oder gelöscht werden
* Es können keine Objektreferenzen gesetzt werden, die zur Identifikation mehr als ein Attribut benötigen (um eine Rerenz auf einen Beutzer zu setzen, kann die id oder der Loginname genutzt werden, aber nicht Vor- und Nachname)
* Es können zur Zeit keine Enums gesetzt werden, etwa MWSt-Sätze oder Transaktionsarten - ähhhm Transaktionen können sowieso auf keinen Fall nie manipuliert werden!)
* Uneindeutige Datensätze aktualisieren. Wenn eine Zeile mehrere Objekte einer Klasse betreffen würde, gibt es eine Fehlermeldung
* Der Import von anderen Textformaten als *UTF-8 ohne BOM*
* vermutlich alles Mögliche, was zwar theoretisch gehen müsste, aber noch fehlerbehaftet ist
# Wie geht's?
## Datendefinition
In den ersten 4 zeilen wird der Schnittstelle erklärt, wie sie mit den Daten, die danach kommen, umgehen soll:

    #Separator:,
    [#String Delimiter:"]
    #Entity:User
    #Identity Columns:2
    #Data:firstname,surname,phoneNumber,email,userGroup.id
    Erika,Musterfrau,0123-456789,erika@musterfrau.world,7
    [...]

Jede Beschreibungszeile fängt mit einem # an, dann kommt die Bezeichnung dessen, was beschrieben werden soll, dann ein : und dann die eigentliche Beschreibung. Der `#Separator` ist das Trennzeichen zwischen den einzelnen Werten in der CSV, hier also Komma.  Der `#String Delimiter` gibt an, von welchem Zeichen Zeichenketten eingeschlossen sind - dadurch können z.B. auch Texte eingelesen werden, die selbst den `#Separator` enthalten. Diese Zeile ist optional, d.h. sie kann komplett enfallen. Wenn es einen `#String Delimiter` gibt, muss er aber genau in der zweiten Zeile stehen. Die `#Entity` ist der Name der Datenklasse, die eingelesen werden soll, hier also Benutzer. `#Identity Columns` besagt, mit wie vielen Spalten am Anfang jeder Zeile das zu ändernde Objekt identifiziert wird. In diesem Beispiel wird der Benutzer also durch 2 Attribute festgelegt. `#Data` schließlich beschreibt, welches Attribut in welcher Spalte steht, dabei werden die einzelnen Attribute durch den oben definierten `#Separator` getrennt. Sollen Verweise auf komplexe Datentypen gesetzt werden, wird der Name des Typs und nach einem Punkt ein Attribut mit einfachen Datentyp angegeben, an Hand dessen das entsprechende Objekt eindeutig identifizierbar sein muss. Im Beispiel werden also Vor- und Nachname verwendet um den Benutzer zu finden, zu dem Telefonnummer und Mailadresse sowie die Benutzergruppe (identifiziert über die id, weil es dafür kein anderes eindeutiges Kriterium gibt) eingelesen werden. Danach kommen alle Datenzeilen.
## Aufruf der Schnittstelle
Diese Schnittstelle berücksichtigt zur Zeit nicht die Zugriffs-Berechtigungen. Sie ist nur für absolute Experten gedacht, daher versteckt sie sich im Menü "Datenverbindung bearbeiten", das vielleicht nur Personen öffnen, die wissen was sie tun. Im mittleren Bereich gibt es eine Zeile, in der Links ein gelber Button zur Dateiauswahl steht, dann ein langes Textfeld für den ausgewählten Pfad- und Dateinamen (der hier auch reinkopiert werden darf), ganz rechts gibt es den Button "CSV-Datenimport", mit dem die vorher ausgewählte Datei eingelesen wird. Zunächst kommt eine lange Warnmeldung, die lieber noch mal das Selbstverständliche erklärt, nämlich, dass diese Schnittstelle alles kaputt machen kann, und was dagegen unternommen werden kann. Wer jetzt immer noch mit "Ja" antwortet, startet unwideruflich den Import. Zunächst wird geprüft, ob im Kopfbereich alles Ok ist. Falls nicht, wird eine Meldung ins Protokoll geschrieben, was ggf. nicht passt.

Anschließend werden die einzelnen Zeilen verarbeitet und zu jeder Zeile ein Ergebnis protokolliert. INFO oder TRACE heißt dabei, dass eine Zeile eingelesen wurde, WARN steht dafür, dass eine Zeile übersprungen wurde. ERROR sind Fehler, die zum Abbruch führen. Übrigens: Wenn in einer Zeile kein Wert für ein Attribut angegeben ist, wird auch dsa übernommen, d.h. vorhandene Datenbankeinträge werden ggf. gelöscht.

Leider werden zum gegenwärtigen Zeitpunkt vermutlich nicht alle Fehler abgefangen, was im Schlimmsten Fall zum Absturz des Programms führen kann. Eigentlich sollten die Daten aber erst in die Datenbank geschrieben werden, wenn der Import glatt durchlief. Aber sicherheitshalber habt ihr ja vorher eine Datensicherung durchgeführt (dafür reicht es bekanntlich, die Software komplett zu verlassen und wieder zu starten)...