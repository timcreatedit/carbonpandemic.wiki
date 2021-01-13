** Beschreibung: **
* Zusammenhang des Corona Ausbruchs, der Fallzahlen und der Lockdown-Maßnahmen mit dem CO2-Ausstoss
* Gegenüberstellung des CO2-Ausstosses von 2020 und 2019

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
* **Auffälligkeiten:** Die Visualisierung der Covid Daten fiel glücklicherweise durch das ähnliche Grundgerüst zum Co2-Graph verhältnismäßig einfach, durch die gute Strukturierung unseres Codes konnten hier viele Aspekte leicht übernommen/genutzt werden. Bei der Anzeige der Fallzahlen ist uns jedoch aufgefallen, dass bei vielen Ländern äußerst auffällige, gleichmäßige Schwankungen auftreten. So finden sich beispielsweise in Spanien selbst zu Höchstzeiten der Pandemie immer wieder Tage, an denen 0 neue Fälle gemeldet wurden. Wir konnten so nur aus unserer Visualisierung deuten, dass in manchen Ländern an den Wochenenden keine neuen Fälle gemeldet werden. Die Überlegung, die Anzeige der Daten anzupassen um diese Wellenbildung zu vermeiden (z.B. die Werte für eine Woche zusammenfassen/Mittelwert berechnen), wurde vorerst verworfen. So wird den Nutzern die Möglichkeit nicht verwehrt, die gleichen Funde wie wir zu machen. 

#### Lockdown Phasen anzeigen
* Anzeige der Lockdown-Phasen als Bereiche im Covid-Graph. (**Louis Grüll**)
* **Auffälligkeiten:** Sowohl die Suche nach einem passenden Datensatz als auch die schlussendliche Arbeit mit diesem haben sich im Laufe des Projekts als kompliziertere Aufgabe herausgestellt. So war es nötig einen Datensatz zu finden, der das Start- und End-Datum der Lockdowns beinhält und für alle Länder eine gleiche Beschreibung der Regulierungen hat. In vielen Datensätzen wurden die Maßnahmen sehr detailliert und unterschiedlich beschrieben und konnten so schlecht zusammengefasst werden. Außerdem ist die Definition, was genau einen Lockdown ausmacht, nicht komplett klar. Der Datensatz, der jetzt für das Projekt genutzt wird, bietet neben der Stay_at_home_requirements-Flag auch noch Daten für viele andere Regulierungen, mit der zusätzlichen Angabe, wie strikt diese eingeführt wurden. So ließe sich die Anzeige auch noch einfach weiter ausbauen, sollte man die Auswirkung von unterschiedlichen Maßnahmen auf die Co2-Emissionen betrachten wollen. 

***
## Geeignete Datensätze: 
* COVID-19 cases worldwide.json
* carbon-monitor-maingraphdatas.json
* ein Datensatz mit Lockdowns?
