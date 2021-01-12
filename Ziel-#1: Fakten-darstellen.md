** Beschreibung: **
* Zusammenhang des Corona Ausbruchs, der Fallzahlen und der Lockdown-Maßnahmen mit dem CO2-Ausstoss
* Veränderungen in welchen Sektoren in welchem Maße?

## Stand
> * Noch nicht gestartet (X)
> * In progress ()
> * Fertig ()

## Features:
#### Hover-Interaktion mit dem Co2- und Corona-Graphen 
* genaueres Anzeigen von detaillierteren Informationen: gewähltes Datum, zugehörige Werte des Graphen und teils zugehörige Prozentanzeigen. - Detail on Demand (**Niklas Hirsch**)
* **Auffälligkeiten:** Anfangs hatte ich Schwierigkeiten ein Tooltip zu erstellen das sich mit der Maus mit bewegt und bei dem dynamisch der Text verändert und an die Daten angepasst wir. Auch das Errechnen der zugehörigen Daten zur jeweiligen Mausposititon war nicht so einfach. Zudem stellte sich das Anordnen des Textes bei veränderter Zeilenanzahl, Größe, Länge des Textes als Herausforderung dar.

#### Covid-Fallzahlen als Line-Graph
* Anzeige der täglichen Fallzahlen für die unterschiedlichen Länder. - Overview (**Louis Grüll**)
* **Auffälligkeiten:** Die Visualisierung der Covid Daten fiel glücklicherweise durch das ähnliche Grundgerüst zum Co2-Graph verhältnismäßig einfach, durch die gute Strukturierung unseres Codes konnten hier viele Aspekte leicht übernommen/genutzt werden. Bei der Anzeige der Fallzahlen ist uns jedoch aufgefallen, dass bei vielen Ländern äußerst auffällige, gleichmäßige Schwankungen auftreten. So finden sich beispielsweise in Spanien selbst zu Höchstzeiten der Pandemie immer wieder Tage, an denen 0 neue Fälle gemeldet wurden. Wir konnten so nur aus unserer Visualisierung deuten, dass in manchen Ländern an den Wochenenden keine neuen Fälle gemeldet werden. Die Überlegung, die Anzeige der Daten anzupassen um diese Wellenbildung zu vermeiden (z.B. die Werte für eine Woche zusammenfassen/Mittelwert berechnen), wurde vorerst verworfen. So wird den Nutzern die Möglichkeit nicht verwehrt, die gleichen Funde wie wir machen. 

***
## Geeignete Datensätze: 
* COVID-19 cases worldwide.json
* carbon-monitor-maingraphdatas.json
* ein Datensatz mit Lockdowns?
