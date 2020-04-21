# Time dependent operations in digital systems must be coordinated
## Schlagwörter
parallele Prozesse / Cloud Processing, verteilte Datenspeicher (Cloud Speicher), Teile und Herrsche
## Zusammenfassung
* Komponenten Digitaler Systeme: arbeiten mögichst unabhängig und paralell
* Beispiele: CPU mit mehr Kernen, Datenübertragung im Netzwerk, Großdatensysteme
* Ziele:  
  - Zerlegung in so viele unabhängige Teile wie möglich
  - Abhängigkeiten prüfen
## Details (ein paar besondere Schlagworte)
* Mehrprozessorsysteme entscheidend für Rechenleistung -> Cloud-Computing
* Synchronisation und Kommunikation von Prozessen und daraus resulierende Ziele / Herausforderungen
  - Zerlegung in möglichst unabhängige Teile
  - sorgfältige Koordination
  - Abhängigkeiten bei VErwendung von Zwischenergebnissen
  - Race Conditions, Deadlocks, Ressourcenverknappung (z.B. ein Denial-of-Service-Angriff) 
 - Zeitabhängige Operationen (z.B. bei globalen Variablen)
* "Time Slicing" als Prinzip um Paralellität vorzutäuschen
## Bezüge Lehrplan
INf 12 - Synchronisation und KOmmunikation von Prozessen ( ca. 10 Std, wenn man Netzwerke allgemein abzieht )
## Besonderes
klare Hinweise auf (aktuelle) Relevanz <br>
übergeordnete informatische Konzepte sind starkt reduziert <br>
Das "Teilen" ist immer wieder hervorgehoben. Welche Beispiele gäbe es für den Unterricht? 