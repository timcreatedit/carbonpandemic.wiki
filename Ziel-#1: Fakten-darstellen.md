** Beschreibung: **
* Zusammenhang des Corona Ausbruchs, der Fallzahlen und der Lockdown-Maßnahmen mit dem CO2-Ausstoss
* Gegenüberstellung des CO2-Ausstosses von 2020 und 2019

## Stand
> * Noch nicht gestartet [ ]
> * In progress [-]
> * Fertig [X]

> **Must Have Features**
> * [X] Line Chart: CO2-Emissionen 2019/2020
> * [X] Line Chart: COVID-19 Fälle
> * [X] Länderauswahl - Dropdown Menü
> * [X] Scrollbasierte Änderungen am CO2 Graphen
> * [X] Anzeige der Änderung zum Vorjahr
> * [X] Aufteilung in Sektoren
> * [X] Dynamische Informationen im Erklärungstext je nach Länderwahl
> * [X] Visualisierung der Lockdown Phasen

> **Nice to Have Features**
> * [X] Animierte Änderungen
> * [X] Detaillierte Informationen beim Hovern (Hover-Funktion)
> * [-] Aufsummierte COVID-Daten (WORLD, ROW, EU28)
> * Wechsel zwischen absoluten und relativen Daten
> * Vergleichsmodus von 2 Ländern
> * Wechsel in Covid Chart zwischen Faktoren (Neuinfektionen, Gesamt, R-Wert)


## Features:
### Grundlegende Architektur
* Einrichtung eines Data Services, der einfachen (nach Bedarf gefilterten) Zugriff auf die Datensätze bietet (**Tim Lehmann**)
* Projektarchitektur, die Reaktiviert aller Unterkomponenten ermöglicht, bspw. auf die Länderauswahl (**Tim Lehmann**)
* Einrichtung eines Scroll Services, der die scrollbasierte Veränderung der Komponenten ermöglicht (**Tim Lehmann**)

#### Auffälligkeiten
Dank der Features, die Angular standardmäßig mitbringt, war die Grundlegende Architektur relativ einfach aufzusetzen und es ist uns möglich, eine sehr robuste Projektstruktur zu haben, die allen später auftretenden Anforderungen und Erweiterungen ohne große Probleme standgehalten hat. Zwar traten einige kleinere Probleme beim Zusammenspiel von Angular und D3 auf, da beide Frameworks sehr unterschiedliche Konzepte mit sich bringen, allerdings konnten wir alle diese Probleme mit etwas Recherche lösen.

### Darstellung der Co2-Daten für 2019 und 2020 als Line Graph
* Dynamische Verarbeitung und Berechnung der relevanten Daten (**Tim Lehmann**)
* Erstellen des Co2 Graphen, Styling,(**Tim Lehmann**)
* Reaktivität und Animation bei Änderung des Landes (**Tim Lehmann**)
* Einarbeitung von dynamischen Fakten als Textbausteine in den Beschreibungstext (**Tim Lehmann**)

#### Auffälligkeiten
Da dies der erste große Kontaktpunkt mit D3 des Projekts war, war für dieses Feature sehr viel Internetrecherche notwendig. Die D3 API ist meiner Einschätzung nach nicht wirklich intuitiv, gerade das generieren von Funktionen (bspw. für die Achsenberechnung), die dann aber als variablen gespeichert werden wird oft nicht ausreichend erklärt und ich habe etwas gebraucht, bis ich die se Konzepte verstanden habe. Zudem kamen zu Beginn einige Probleme im Zusammenspiel mit Angular auf. Die Angular-eigene encapsulation, bei der CSS styling immer nur für die aktuelle Komponente gilt, funktioniert nicht mit den dynamisch generierten d3 SVGs. Daher müssen Angular-Komponenten, die D3 Graphen enthalten zu beginn richtig konfiguriert werden:

```typescript
@Component({
  ...
  // Needed so that d3 components get styled correctly
  encapsulation: ViewEncapsulation.None,
  ...
})
```

Zu Beginn nahmen wir an, dass wir die Animationen der Graphen ganz zum Schluss einbauen würden, allerdings war das Einbauen von Animationen zum Übergang zwischen verschiedenen Daten und Zuständen des Graphen dank D3 so trivial, dass dieses Feature schon von Anfang an verfügbar war. Dementsprechend haben wir unseren Plan angepasst.

### Difference-Chart zur Darstellung des Unterschiedes von 2019 zu 2020
* Darstellung der Daten als Difference-Chart (**Tim Lehmann**)
* Übergangsanimation beim Scrollen in den zweiten Abschnitt (**Tim Lehmann**)

### Hover-Interaktion mit dem Co2- und Corona-Graphen 
* genaueres Anzeigen von detaillierteren Informationen: gewähltes Datum, zugehörige Werte des Graphen und teils zugehörige Prozentanzeigen. - Detail on Demand (**Niklas Hirsch**)

#### Auffälligkeiten
Anfangs hatte ich Schwierigkeiten ein Tooltip zu erstellen das sich mit der Maus mit bewegt und bei dem dynamisch der Text verändert und an die Daten angepasst wir. Auch das Errechnen der zugehörigen Daten zur jeweiligen Mausposititon war nicht so einfach. Zudem stellte sich das Anordnen des Textes bei veränderter Zeilenanzahl, Größe, Länge des Textes als Herausforderung dar.

### Covid-Fallzahlen als Line-Graph
* Anzeige der täglichen Fallzahlen für die unterschiedlichen Länder. - Overview (**Louis Grüll**)

#### Auffälligkeiten
Die Visualisierung der Covid Daten fiel glücklicherweise durch das ähnliche Grundgerüst zum Co2-Graph verhältnismäßig einfach, durch die gute Strukturierung unseres Codes konnten hier viele Aspekte leicht übernommen/genutzt werden. Bei der Anzeige der Fallzahlen ist uns jedoch aufgefallen, dass bei vielen Ländern äußerst auffällige, gleichmäßige Schwankungen auftreten. So finden sich beispielsweise in Spanien selbst zu Höchstzeiten der Pandemie immer wieder Tage, an denen 0 neue Fälle gemeldet wurden. Wir konnten so nur aus unserer Visualisierung deuten, dass in manchen Ländern an den Wochenenden keine neuen Fälle gemeldet werden. Die Überlegung, die Anzeige der Daten anzupassen um diese Wellenbildung zu vermeiden (z.B. die Werte für eine Woche zusammenfassen/Mittelwert berechnen), wurde vorerst verworfen. So wird den Nutzern die Möglichkeit nicht verwehrt, die gleichen Funde wie wir zu machen. 

### Lockdown Phasen anzeigen
* Anzeige der Lockdown-Phasen als Bereiche im Covid-Graph. (**Louis Grüll**)

#### Auffälligkeiten
Sowohl die Suche nach einem passenden Datensatz als auch die schlussendliche Arbeit mit diesem haben sich im Laufe des Projekts als kompliziertere Aufgabe herausgestellt. So war es nötig einen Datensatz zu finden, der das Start- und End-Datum der Lockdowns beinhält und für alle Länder eine gleiche Beschreibung der Regulierungen hat. In vielen Datensätzen wurden die Maßnahmen sehr detailliert und unterschiedlich beschrieben und konnten so schlecht zusammengefasst werden. Außerdem ist die Definition, was genau einen Lockdown ausmacht, nicht komplett klar. Der Datensatz, der jetzt für das Projekt genutzt wird, bietet neben der Stay_at_home_requirements-Flag auch noch Daten für viele andere Regulierungen, mit der zusätzlichen Angabe, wie strikt diese eingeführt wurden. So ließe sich die Anzeige auch noch einfach weiter ausbauen, sollte man die Auswirkung von unterschiedlichen Maßnahmen auf die Co2-Emissionen betrachten wollen. 

***
## Geeignete Datensätze: 
* COVID-19 cases worldwide.json
* carbon-monitor-maingraphdatas.json
* ein Datensatz mit Lockdowns?
