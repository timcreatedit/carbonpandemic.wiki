** Beschreibung: **
* Auswirkungen des Lockdowns: wie lange müssten solche Einschränkungen andauern, um Klimaziele zu erreichen?
* Gegenüberstellung mit vergangenen Jahren
* Prognose/Blick in die Zukunft


## Stand
> * Noch nicht gestartet ()
> * In progress ()
> * Fertig (X)

## Features:

### Graph für den CO2-Ausstoss über viele Jahre hinweg 
* Einstellen der auf der y-Achse angezeigten Jahre mithilfe eines Bereichsreglers (**Yara Fanger**)
* **Auffälligkeiten:** Eine Herausforderung war es Änderungen am Regler während der Laufzeit zu erkennen und als Antwort darauf eine Funktion zur Aktualisierung des Graphen aufzurufen. Auch die Umsetzung einer korrekten dynamischen Aktualisierung fiel mir anfangs nicht ganz leicht. Die meiste Zeit kostete es mich aber eine Lösung für die Beschränkung der Breite des Graphen auf die Breite der y-Achse zu finden, da dieser zunächst über die Achsen hinausging.

#### Regler-Interaktion für den Prognosegraphen 
* Einstellen der auf der y-Achse angezeigten Jahre mithilfe eines Bereichsreglers (**Yara Fanger**)
* **Auffälligkeiten:** Eine Herausforderung war es Änderungen am Regler während der Laufzeit zu erkennen und als Antwort darauf eine Funktion zur Aktualisierung des Graphen aufzurufen. Auch die Umsetzung einer korrekten dynamischen Aktualisierung fiel mir anfangs nicht ganz leicht. Die meiste Zeit kostete es mich aber eine Lösung für die Beschränkung der Breite des Graphen auf die Breite der y-Achse zu finden, da dieser zunächst über die Achsen hinausging.



## Geeignete Datensätze: 
* historical_co2_data_whole_world.json
* 1960-2018_by_country.json
