** Beschreibung: **
* Auswirkungen des Lockdowns: wie lange müssten solche Einschränkungen andauern, um Klimaziele zu erreichen?
* Gegenüberstellung mit vergangenen Jahren
* Prognose/Blick in die Zukunft


## Stand
> * Noch nicht gestartet ()
> * In progress ()
> * Fertig (X)

## Features:

### Diagramm für den CO2-Ausstoss über viele Jahre hinweg 

#### Graph für den historischen CO2-Ausstoss
* Darstellen des durchschnittlichen CO2-Ausstosses pro Tag von 1750 bis 2020 auf der gesamten Welt (**Niklas Esch**)
* **Auffälligkeiten:** Dank des einheitlichen Aufbaus des Projekts konnten für dieses Diagramm viele Teile der anderen Diagramme wiederverwendet werden. Auch, dass das Parsen der Daten schon vorbereitet war, machte die Arbeit bei diesem Feature einfach und schnell. Ein Problem bei der korrekten Darstellung des Graphen gab es durch das Zusammenspiel von angular und d3js, das jedoch durch das Hintergrundwissen eines anderen Teammitglieds schnell gelöst werden konnte. 

#### Regler-Interaktion für das komplette Diagramm 
* Einstellen der auf der x-Achse angezeigten Jahre mithilfe eines Bereichsreglers (**Yara Fanger**)
* **Auffälligkeiten:** Eine Herausforderung war es Änderungen am Regler während der Laufzeit zu erkennen und als Antwort darauf eine Funktion zur Aktualisierung des Graphen aufzurufen. Auch die Umsetzung einer korrekten dynamischen Aktualisierung fiel mir anfangs nicht ganz leicht. Die meiste Zeit kostete es mich aber eine Lösung für die Beschränkung der Breite des Graphen auf die Breite der x-Achse zu finden, da dieser zunächst über die Achsen hinausging.



## Geeignete Datensätze: 
* historical_co2_data_whole_world.json
* 1960-2018_by_country.json
