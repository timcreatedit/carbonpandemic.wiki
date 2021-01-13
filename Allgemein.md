InfoVis-Gruppe-13

## Unsere Forschungsfragen**
1. Was ist der Zusammenhang des Corona Ausbruchs, der Fallzahlen und der Lockdown-Maßnahmen mit dem CO2-Ausstoss?
2. Wie groß ist der Einfluss der Corona-Maßnahmen in den einzelnen Sektoren im Vergleich zum letzten Jahr?
3. Wie lange müssten solche Einschränkungen andauern, um Klimaziele zu erreichen?


 
## Nützliche Tutorials:
* GitHub Issues: https://www.youtube.com/watch?v=TKJ4RdhyB5Y
* Tooltips: https://www.d3-graph-gallery.com/graph/interactivity_tooltip.html#template , https://www.d3-graph-gallery.com/graph/scatter_tooltip.html


## Features:
### Grundlegende Architektur
* Einrichtung eines Data Services, der einfachen (nach Bedarf gefilterten) Zugriff auf die Datensätze bietet (**Tim Lehmann**)
* Projektarchitektur, die Reaktiviert aller Unterkomponenten ermöglicht, bspw. auf die Länderauswahl (**Tim Lehmann**)
* Einrichtung eines Scroll Services, der die scrollbasierte Veränderung der Komponenten ermöglicht (**Tim Lehmann**)

#### Auffälligkeiten
Dank der Features, die Angular standardmäßig mitbringt, war die Grundlegende Architektur relativ einfach aufzusetzen und es ist uns möglich, eine sehr robuste Projektstruktur zu haben, die allen später auftretenden Anforderungen und Erweiterungen ohne große Probleme standgehalten hat. Zwar traten einige kleinere Probleme beim Zusammenspiel von Angular und D3 auf, da beide Frameworks sehr unterschiedliche Konzepte mit sich bringen, allerdings konnten wir alle diese Probleme mit etwas Recherche lösen.
