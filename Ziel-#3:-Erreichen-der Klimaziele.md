** Beschreibung: **
* Auswirkungen des Lockdowns: wie lange müssten solche Einschränkungen andauern, um Klimaziele zu erreichen?
* Gegenüberstellung mit vergangenen Jahren
* Prognose/Blick in die Zukunft


## Stand
> **Must Have Features**
> * [X] Line Chart: Überblick über den CO2 Ausstoßes seit 1750
> * [X] Regler für die angezeigten Jahre
> * [X] Prognoselinien
> * [X] Beschreibende und erklärende Texte mit dynamischen Informationen

> **Nice to Have Features**
> * [X] Animationen
> * [X] Anzeigen des voraussichtlichen Doomsday
> * [X] Countdown bis zum Ablauf des CO2 Budgets in beiden Szenarien
> * [X] Hover Interaktion
> * [X] Aufsummieren der Co2 Werte als Graph
> * [X] Line Chart: Aufsummierte Co2 Werte – vorhandenes Budget, erreichen der Klimaziele (2°-, 1.5°-Ziel)


## Features:

### Diagramm für den CO2-Ausstoss über viele Jahre hinweg 

#### Graph für den historischen CO2-Ausstoss
* Darstellen des durchschnittlichen CO2-Ausstosses pro Tag von 1750 bis 2020 auf der gesamten Welt (**Niklas Esch**)
* **Auffälligkeiten:** Dank des einheitlichen Aufbaus des Projekts konnten für dieses Diagramm viele Teile der anderen Diagramme wiederverwendet werden. Auch, dass das Parsen der Daten schon vorbereitet war, machte die Arbeit bei diesem Feature einfach und schnell. Ein Problem bei der korrekten Darstellung des Graphen gab es durch das Zusammenspiel von angular und d3js, das jedoch durch das Hintergrundwissen eines anderen Teammitglieds schnell gelöst werden konnte. 

#### Prognosegraphen
* 2 Graphen, die den zukünftigen CO2-Ausstoss prognostizieren: Der erste auf Basis einer Quelle von 2019, der zweite berechnet aus den Werten der Quelle abzüglich des Prozentwertes der CO2-Ersparnisse von 2020 gegenüber 2019 (**Niklas Esch**)
* **Auffälligkeiten:** Um für die Prognosegraphen die gleiche Implementierung wie für den Graphen der historischen Daten nutzen zu können, war es notwendig die Prognosedaten in den Datensatz der hist. Daten mit aufzunehmen und diesen zu erweitern. Das kostete zwar Zeit und Nerven, hatte aber den Vorteil, im Code sehr strukturiert und aufgeräumt vorgehen zu können. 

#### CO2-Budget Linien
* 2 Linien, die für beide Prognosen anzeigen, wann sich in der Atmosphäre so viel CO2 befindet, dass die Erdtemperatur 2°C mehr beträgt, als vor Beginn der Industrialisierung (**Niklas Esch**)
* **Auffälligkeiten:** Die Implementieren der Berechnung der Jahre, wann das CO2-Budget aufgebraucht sein wird, war relativ kompliziert, weil anfangs noch die Voraussetzung bestand, sowohl zwischen den Ländern als auch dem 2°C-Ziel und dem 1,5°C-Ziel wechseln zu können. Daher musste die Berechnung dynamisch erfolgen. Allerdings folgte der Anstrengung ein umso größerer Erfolg, als die Berechnung korrekt funktionierte.

#### Regler-Interaktion für das komplette Diagramm 
* Einstellen der auf der x-Achse angezeigten Jahre mithilfe eines Bereichsreglers (**Yara Fanger**)
* **Auffälligkeiten:** Eine Herausforderung war es Änderungen am Regler während der Laufzeit zu erkennen und als Antwort darauf eine Funktion zur Aktualisierung des Graphen aufzurufen. Auch die Umsetzung einer korrekten dynamischen Aktualisierung fiel mir anfangs nicht ganz leicht. Die meiste Zeit kostete es mich aber eine Lösung für die Beschränkung der Breite des Graphen auf die Breite der x-Achse zu finden, da dieser zunächst über die Achsen hinausging.



## Geeignete Datensätze: 
* historical_co2_data_whole_world.json
* 1960-2018_by_country.json
