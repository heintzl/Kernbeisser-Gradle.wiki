# Einleitung

Um das Hinzufügen neuer Features und das Bugfixing einer bereits ausgerollten Software-Version sauber parallel ablaufen lassen zu können, erfordert den Einsatz von Tags, Branches und ein wenig Disziplin.

## Begriffe

**(Regulärer) Release**: Eine Software-Version, die auf dem Produktivsystem eingespielt wird. Sie enthält erweiterte/verbesserte Features und enthält alle bis zu dem Zeitpunkt verfügbaren Bugfixes.

**Bugfix**: Die Korrektur eines Fehlers, welche nicht bis zum nächsten regulären Release warten kann.

**Bugfix-Release**: Eine Software-Version, welche ausschließlich Fehlerkorrekturen für im aktuellen Release gefundene Fehler enthält.

# Releases 

Releases erfolgen _immer_ auf Basis des aktuellen Haupt-Branches.

Vor einem regulären Release werden alle für den Release ausgewählten Features und alle erstellten Bugfixes in den Haupt-Branch gemerged.
Es ist empfehlenswert vor Erstellen eines neuen Releases einen Vergleich mit dem aktuellen Bugfixing-Branch durchzuführen um sicherzustellen, dass kein (weiterhin anwendbarer) Bugfix vergessen wurde. (<- Disziplin!)

Releases _müssen immer_ mit einem annotated Tag versehen sein.
Ein solches wird entweder `git tag -a <Versionsnummer> -m "Kommentar zum Release"` auf der Kommandozeile oder über das GitHub UI erstellt.

Direkt nach dem Taggen eines Releases muss ein Bugfix-Branch erstellt werden, der von der veröffentlichten Versionsnummer, also dem Release-Tag abzweigt: `git branch <Bugfixing-Branch-Name für Release> <Versionsnummer (aus Tag-Kommando)>`

Auch Bugfix-Releases müssen getaggt werden (s.o.), allerdings braucht kein eigener Branch erstellt werden.


# Bugfixes

Bugfixes für einen Release werden auf Basis des Bugfixing-Branches dieses Releases erstellt.
Von diesem ausgehend wird ein neuer Branch erstellt, auf dem die Änderungen für den Fix vorgenommen werden.

Sind die Änderungen durchgeführt, wird der Branch dieser Änderungen wieder in den Bugfixing-Branch des Releases gemerged.
Falls fachlich zutreffend kann der Fix auch in den Haupt-Branch gemerged werden.
Hier ist aufgrund der potenziell stark unterschiedlichen Source-Code-Versionen Vorsicht geboten, da ein Fix möglicherweise mittlerweile nicht mehr zutreffend ist. (<- Disziplin!)