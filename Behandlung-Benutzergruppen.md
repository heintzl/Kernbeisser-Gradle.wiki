# Status Quo in der "alten Software":
1. Bei einem Benutzerkonto in der Software sind eine oder zwei Personen eingetragen
2. Das Guthaben wird am Benutzerkonto verwaltet
3. Alle Transaktionen erfolgen gegen das Benutzerkonto
4. Wenn schon 2 Leute in einem Benutzerkonto stehen, kaufen weitere Personen in deren Namen ein
5. Wenn eine Person die Lebensabschnittspartnerschaft ändert, wird dies „irgendwie“ durch Änderungen an den Personeneintragungen im Benutzerkonto abgebildet
6. Bei der Rückvergütung berücksichtigt Sabine den Wechsel von Partnerschaften ggf. manuell 
# Entwicklungsstand zur Diskussion in v.0.99.6
1. Jede Person hat in der Software ein Benutzerkonto, dieses Benutzerkonto ist immer genau einer Benutzergruppe zugeordnet, dies gilt auch wenn der Benutzergruppe genau eine Person zugeordnet ist
2. Auch Kernbeißer hat ein Benutzerkonto „Konto Kernbeißer“ mit einer Benutzergruppe
3. Die Benutzergruppe ist Trägerin des Guthabens. Sie hat keine eigene Bezeichnung sondern wird einfach durch die zugeordneten Mitglieder identifiziert
4. Alle Transaktionen (Einzahlungen, Einkäufe, interne Überweisungen) werden zur Zeit von Person zu Person verbucht. Einkauf: von Person zu Konto Kernbeißer, Einzahlung auf das Guthaben: Konto Kernbeißer zu Person, interne Überweisung: Person zu Person. Der Transaktionsbetrag fließt dabei von Benutzergruppe zu Benutzergruppe. Das muss noch überarbeitet werden, s.u.
5. Wenn eine Person die Benutzergruppe wechselt: 
>   * Erfolgt das durch Änderung der der Person zugeordneten Benutzergruppe
>   * Beim Wechsel verbleibt das Guthaben bei der Benutzergruppe, es sei denn, die wechselnde Person war allein in ihrer Gruppe, dann wird das Guthaben auf die neue Gruppe übertragen. Soll der Guthabenstand beim Wechsel aufgeteilt werden, kann dies durch eine entsprechende Überweisung vor oder nach dem Wechsel geschehen
>   *  Niemand kann mit „Konto Kernbeißer“ in einer Benutzergruppe sein
### Daraus folgt:
* Der „Kontoauszug“ vom „Konto Kernbeißer“ entspricht den Einkäufen der Mitglieder abzüglich der im Programm verbuchten Guthabeneinzahlungen und ggf. Sonderzahlungen (z.B. durch Auszahlung von eingereichten Belegen auf das Guthaben oder Rückvergütungen)
* Der Kontoauszug einer Person ist zur Zeit nicht sinnvoll abbildbar, da die Transaktionen (also Buchungen) nur anhand der Person ausgewählt werden können, aber das Konto eigentlich von mehreren Personen verwendet wird. Der Kontostand laut Auszug entspricht daher nicht unbedingt dem im Programm angezeigten Guthaben, das aus der Benutzergruppe der Person ausgelesen wird, denn andere Gruppenmitglieder können ja auch Einzahlungen oder Einkäufe tätigen (TODO!)
* Die Rückvergütung könnte so abgebildet werden: Die Rückvergütung wird pro Person berechnet, indem alle Einkaufs-Transaktionen dieser Person im Geschäftsjahr berücksichtigt werden. Die Gutschrift landet dann auf dem Benutzerkonto, dem die Person zum Zeitpunkt der Gutschrift zugeordnet ist. 
> + Vorteil: Die Rückvergütung erfolgt personenscharf. 
> + Ambivalent: Wenn eine Person im Geschäftsjahr den ganzen Einkauf für die WG gemacht hat und sich zum Zeitpunkt der Rückvergütung in einer anderen Benutzergruppe befindet, profitiert sie allein vom Konsum ihrer WG-GenossInnen. Aber die hätten ja auch mal einkaufen gehen können, oder? Wenn die WG das doof findet, kann sie es persönlich mit der Person aushandeln. Auf jeden Fall muss sich Sabine darum nicht mehr kümmern. Es ist ja eigentlich auch wirklich nicht das Problem von Kernbeißer, wer sich mit wem in welcher WG gerade zofft!
# So ist es im Release jetzt umgesetzt
1.-3. Wie oben unter Derzeitiger Entwicklungsstand

4. Bei Transaktionen werden nicht nur Personen, sondern auch die Benutzergruppen an beiden Seiten der Transaktion gespeichert
5. Wie oben, allerdings wird die Übertragung des Guthabens einer Einzelperson auch als Transaktion mit gleicher Sender- und Empfängerperson, aber unterschiedlichen Benutzergruppen gespeichert. Außerdem kann optional ein letzter Kontoauszug der anschließend verwaisten Benutzergruppe erstellt werden (s.u.)
### Daraus folgt:
* Wenn eine Person „ihren“ Kontoauszug erstellt, bekommt sie den Kontoauszug ihrer aktuellen Benutzergruppe. Dadurch ist der Auszug synchron mit dem angezeigten Guthaben
* Die Rückvergütung kann genauso erfolgen wie oben beschrieben

# Weitere mögliche Anforderungen
6.	Es könnte zusätzlich ein Logeintrag mit Datum beim Wechsel einer Benutzergruppe erstellt werden
### Daraus folgt
* Bei der Rückvergütung könnten theoretisch die verschiedenen im Jahresverlauf sich ergebenen Konstellationen von Benutzergruppen berechnet und deren Rückvergütung auf die jeweiligen Personen aufgeteilt werden. Ob das gerechter ist? Ich würde mich ja ärgern, wenn ich für meine WG jahrelang den Einkauf erledige, dann rausgeschmissen werde, und die WG dann auch noch 40 Euro der Rückvergütung einsackt, obwohl die Deppen eh alle nur bei LIDL schoppen!
* Wenn das verlangt wird, müsste erst ein Entwicklungsteam dafür akquiriert werden… 😉
