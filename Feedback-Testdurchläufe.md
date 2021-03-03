## D.Z. (2.2.2021)

_Bereits erledigte Punkte sind ab angegebenem Datum kursiv gesetzt (In aktuellen Versionen gibt es eine Info, wann die Version erstellt wurde)_

### Ladendienst
- _"Einkauf beginnen" Feld in der Startansicht des Ladendienstes sehr klein unten in der Leiste (=> nach oben geholt, Button vergrößert, 06.02.)_
- Einkauf von Backwaren: Eintippen einer Backwarenposition und dann einer weiteren führt in einem sich öffnenden Fenster zur Anzeige des Betrags in Cent anstatt in Euro, was irritiert
- _Storno von Obst und Gemüse / Backwaren / Produkten führt zu einem Fehler, wenn schon eine Position im Einkaufwagen ist:_
  - _Position Obst und Gemüse mit Summe X_
  - _Storno (negativen Preis eingeben) eines Betrags B < x führt zu Anzeige = x – b (korrekt)_
  - _Storno eines Betrags B > x -> nichts passiert, aber weitere Eingaben werden auch nicht mit den Angezeigten Wert verrechnet, als würde die Position als gelöscht gelten._
  - _Gilt auch für Produkte. Gleich oder mehr_
  _(=> behoben, 03.03.)_
- _Die Funktionsknöpfe "+", "-" und "Müll" hinter Produkten im Warenkorb funktionieren, der Warenkorb aktualisiert sich jedoch nicht, sodass die Änderungen nicht sichtbar sind (Fehler ist behoben 06.02.)_
- _Nach Abbrechen oder Beenden (kassieren) eines Einkaufs lande ich im "Menü", nicht im "Ladendienst-Menü" (Behoben 18.02.)_
- _Beim Eingeben eines Kornkraft-Gebindes mit loser Ware wird nicht ein Gebinde abgerechnet, sondern die Menge in g abgefragt. Wenn ich einen Sack 5 kg Haferflocken kaufe, sollte dieser automatisch ohne weitere Gewichtseingabe abgerechnet werden (=> Gebindeeingabe überarbeitet und gefixt, 03.03.)_
- _Die "Preis"-Spalte müsste etwas standardmäßig größer gezogen werden, der Produktname dafür etwas kleiner (=> Einkaufskorb wird nun kleiner skaliert dargestellt, 03.03.)_
- Die Felder auf dem Abrechnungsbildschirm sind zu klein. Bon drucken, Abbrechen und Bezahlen sind die zentralen Funktionen dieses Bildschirms, während die Anzeige der Produktliste eher unwichtig ist (hat man ja schon vorher eingegeben). Es ist zwar konsistent gedacht, alle Buttons in derselben Größe an derselben Stelle anzuordnen, es wirkt hier aber unnötig fummelig. Lieber 3 große, gut sichtbare Funktionsknöpfe mitten auf dem Bildschirm, am besten sogar farblich abgehoben.
- _Bei "bon ausdrucken" ist gerade standardmäßig ein Haken gesetzt. Da sollte standardmäßig kein Haken gesetzt sein (kann auch an der gemerkten Präferenz von Frau Luxemburg liegen) (=> Standardwert auf "nicht Durcken" gesetzt - ich hoffe, dass das gesetzeskonform ist Bonpflicht?? 06.02.)_
- _Es gibt aktuell 2 Bon-Formate (Andy und Standard), deren Unterschied ich nicht kenne. Werden beide Bedürfnisse durch die neue Software abgedeckt? (=>Bisher nicht, der Andy-Bon wurde als nicht notwendig eingestuft. In späteren Versionen werden evtl. weitere Bonformate eingerichtet)_
- _Ich kann mehrere "Ladendienst-Menü"-Instanzen gleichzeitig aufhaben, den LD also mehrfach beginnen. Darf nur einer sein. (Behoben 18.02.)_
- _Die Felder "Einkauf abbrechen" und "alle Artikel löschen" sollten ein Warnfenster mit "Willste das wirklich?" auslösen, bevor es passiert (=> Warnung ergänzt, wenn Waren im Korb sind, 03.03.)_
- _Im Kassenbon wird Pfand mit Mehrwertsteuer von 19 % ausgewiesen. Ist auf Pfand wirklich Mehrwertsteuer? (-> Pfand hat MWSt. Der feste MWSt-Satz von 19% ist mit Vorstand und Buchhaltung abgestimmt)_

### Benutzerverwaltung
- _Diverse Felder sind, vermutlich wegen fehlender Berechtigung, nicht benutzbar, aber auch nicht ausgegraut (Menüpunkte werden über Rollen aktiviert, 18.02.)_



# L.R. (Vorstand, 14.02.21)

_### Pfand ausleihen:_
- _Bei zweifacher Eingabe kommt der Text wie auch bei den anderen Produkten - bei der ausgabe auf welchen Preis er gesetzt wird, fehlt aber das Komma (statt 60,00€ steht dort 6000)_
- _Pfand kann als Position nicht gelöscht werden _ 
_(=> behoben, 03.03.)_

_### Pfand zurück_
- _Hier fehlt die Logik der zweifachen Eingabe. Das Verhalten bei mehrfacher eingabe ist m.M.n. komplett unklar, ab und zu wird es überschrieben, ab und zu nicht._
- _Position kann nicht gelöscht werden (s.o.)_
_ (=> behoben, 03.03.)_

### Guthaben:
- Guthaben überweisen wirkt sich nicht auf das eigene Guthaben aus - ich habe nicht geprüft oder das Guthaben des anderen Accounts erhöht wurde. Der Punkt ist aber m.M.n. kritisch. (das scheint in Refresh Problem zu sein. Die Guthaben Änderungen müssten in der Datenbank eigentlich gespeichert sein und spätestens beim nächsten Programm-Neustart sichtbar sein.)

### Thema Sichtbarkeit:
- in der Benutzerverwaltung: Zwar kann ich als normaler Nutzer nichts ändern, ich sehe aber alle user und alle Guthaben (v.a. letzteres sehe ich kritisch)
- Bei Nutzergruppe wechseln sehe ich auch als normaler User alle anderen und ihre jeweiligen Soli-Zuschläge (v.a. letzteres sehe ich kritisch)
  - Der Wechsel der Nutzergruppen ist gut gelöst!

### Sonstiges:
- Der eigene Solidaritätszuschlag sollte in der Menü-Ansicht & auf der Einkaufen-Seite visualisiert sein
- In der Menü-Ansicht sehe ich alle meine Daten wie telefon & Anschrift, hier sollten die eigenen Daten daher auch editiert werden können. (oder es sollte zumindest eine verknüpfung geben)
- Das Konzept die Berechtigungen im Json abzuspeichern finde ich sehr gut! Hier müssen wir die Default-Einstellung aber sehr sicher abspeichern da man m.M.n. automatisch irgendwohin klickt und damit direkt etwas ändert