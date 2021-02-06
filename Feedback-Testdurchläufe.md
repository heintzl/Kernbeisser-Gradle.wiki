## D.Z. (2.2.2021)

_Bereits erledigte Punkte sind ab angegebenem Datum kursiv gesetzt (In aktuellen Versionen gibt es eine Info, wann die Version erstellt wurde)_

### Ladendienst
- _"Einkauf beginnen" Feld in der Startansicht des Ladendienstes sehr klein unten in der Leiste (=> nach oben geholt, Button vergrößert, 06.02.)_
- Einkauf von Backwaren: Eintippen einer Backwarenposition und dann einer weiteren führt in einem sich öffnenden Fenster zur Anzeige des Betrags in Cent anstatt in Euro, was irritiert
- Storno von Obst und Gemüse / Backwaren / Produkten führt zu einem Fehler, wenn schon eine Position im Einkaufwagen ist:
  - Position Obst und Gemüse mit Summe X
  - Storno (negativen Preis eingeben) eines Betrags B < x führt zu Anzeige = x – b (korrekt)
  - Storno eines Betrags B > x -> nichts passiert, aber weitere Eingaben werden auch nicht mit den Angezeigten Wert verrechnet, als würde die Position als gelöscht gelten.
  - Gilt auch für Produkte. Gleich oder mehr 
- _Die Funktionsknöpfe "+", "-" und "Müll" hinter Produkten im Warenkorb funktionieren, der Warenkorb aktualisiert sich jedoch nicht, sodass die Änderungen nicht sichtbar sind (Fehler ist behoben 06.02.)_
- Nach Abbrechen oder Beenden (kassieren) eines Einkaufs lande ich im "Menü", nicht im "Ladendienst-Menü"
- Beim Eingeben eines Kornkraft-Gebindes mit loser Ware wird nicht ein Gebinde abgerechnet, sondern die Menge in g abgefragt. Wenn ich einen Sack 5 kg Haferflocken kaufe, sollte dieser automatisch ohne weitere Gewichtseingabe abgerechnet werden
- Die "Preis"-Spalte müsste etwas standardmäßig größer gezogen werden, der Produktname dafür etwas kleiner
- Die Felder auf dem Abrechnungsbildschirm sind zu klein. Bon drucken, Abbrechen und Bezahlen sind die zentralen Funktionen dieses Bildschirms, während die Anzeige der Produktliste eher unwichtig ist (hat man ja schon vorher eingegeben). Es ist zwar konsistent gedacht, alle Buttons in derselben Größe an derselben Stelle anzuordnen, es wirkt hier aber unnötig fummelig. Lieber 3 große, gut sichtbare Funktionsknöpfe mitten auf dem Bildschirm, am besten sogar farblich abgehoben.
- _Bei "bon ausdrucken" ist gerade standardmäßig ein Haken gesetzt. Da sollte standardmäßig kein Haken gesetzt sein (kann auch an der gemerkten Präferenz von Frau Luxemburg liegen) (=> Standarfwert auf "nicht Durcken" gesetzt - ich hoffe, dass das gesetzeskonform ist Bonpflicht?? 06.02.)_
- _Es gibt aktuell 2 Bon-Formate (Andy und Standard), deren Unterschied ich nicht kenne. Werden beide Bedürfnisse durch die neue Software abgedeckt? (=>Bisher nicht, der Andy-Bon wurde als nicht notwendig eingestuft. In späteren Versionen werden evtl. weitere Bonformate eingerichtet)_
- Ich kann mehrere "Ladendienst-Menü"-Instanzen gleichzeitig aufhaben, den LD also mehrfach beginnen. Darf nur einer sein.
- Die Felder "Einkauf abbrechen" und "alle Artikel löschen" sollten ein Warnfenster mit "Willste das wirklich?" auslösen, bevor es passiert
- _Im Kassenbon wird Pfand mit Mehrwertsteuer von 19 % ausgewiesen. Ist auf Pfand wirklich Mehrwertsteuer? (-> Pfand hat MWSt. Der feste MWSt-Satz von 19% ist mit Vorstand und Buchhaltung abgestimmt)_

### Benutzerverwaltung
- Diverse Felder sind, vermutlich wegen fehlender Berechtigung, nicht benutzbar, aber auch nicht ausgegraut