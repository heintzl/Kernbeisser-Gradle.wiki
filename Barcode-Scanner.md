Um einen Barcode Scanner mit der Software verwenden zu können, ist es erforderlich, dass dieser vor und nach dem eigentlichen Barcode einen speziellen ASCII-Code sendet, an dem die Software die Scanner-Eingabe erkennt. Dieser ASCII-Code kann in den Programm-Einstellungen SCANNER_PREFIX_KEY und SCANNER_SUFFIX_KEY festgelegt werden 
Wie solche Prefix- und Suffix-Codes im Scanner programmiert werden, muss in der Scanner-Anleitung ergründet werden. Für den derzeit im Laden eingesetzten Scanner "manhattan 460866" wird für den Prefix die sog. Barcode-ID "missbraucht", die eigentlich dazu dient, den Typ des Barcodes zu identifizieren. Das Prefix muss für alle auf den Produkten möglichen Barcode-Typen eingerichtet werden! Das Suffix lässt sich dagegen einheitlich für alle Typen definieren.
Eine Kurz-Anleitung für die Programmierung des manhattan-Scanners für die Software findet sich im Anhang.   

***
[ManhattanScannerAnleitungKurz.pdf](https://github.com/heintzl/Kernbeisser-Gradle/files/12033067/ManhattanScannerAnleitungKurz.pdf), 
[ManhattanScannerAnleitungKurz.odp](https://github.com/heintzl/Kernbeisser-Gradle/files/12033068/ManhattanScannerAnleitungKurz.odp)
