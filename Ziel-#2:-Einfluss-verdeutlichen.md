** Beschreibung: **
* Größe der Auswirkung des Herunterfahrens des Lebens
* Kann man sich darauf ausruhen?
* Veränderungen in welchen Sektoren in welchem Maße?
* Würde es reichen in einzelnen Sektoren Einschränkungen vorzunehmen?


## Stand
> **Must Have Features**
> * [X] Sektoren visualisier als Stacked-area Chart
> * [X] Detaillierte Informationen beim Hover - genauere Zahlenansicht, Prozentanzeige (Hover-Funktion)
> * [X] Länderauswähl - Dropdown Menü
> * [X] Beschreibende und erklärende Texte

> **Nice to Have Features**
> * [X] Animationen
> * [X] Sektorauswahl per Dropdown -> Graph 2019/2020 innerhalb des gewählten Sektors (Anzeige der anteiligen Änderungen je Sektor) (Tim)
> * [X] Weiße Line bei Sektoren-Ansicht ausblenden (Tim)
> * [ ] Website auf Farbenblindheit überprüfen/ändern (Sim Daltonism) (Niklas H., Yara)

## Features:

### Darstellung der Co2-Daten für 2019 und 2020 als Line Graph
* Verarbeitung der Carbon-Monitor Daten, sodass sie Stacks repräsentieren (**Tim Lehmann**)
* Generieren eines Stacked-Area Charts aus den Daten (**Tim Lehmann**)
* Animierter Übergang beim Länderwechsel (**Tim Lehmann**)
* Animierter Wechsel des Modus' beim Wechsel des Scrollbereichs (**Tim Lehmann**)

#### Auffälligkeiten
Die Verarbeitung der Daten in das von D3 erwartete Format erwies sich als kompliziertester Teil dieser Aufgabe. Die Carbon Monitor Daten sind nach Tagen strukturiert, und es gibt einen Datenpunkt pro Tag, pro Land, pro Sektor. Um ein Stacked Area Chart zu generieren, erwartet D3 allerdings alle Werte des Stacks in einem Datenpunkt. Daher musste der ursprüngliche Datensatz nach Tagen gefiltert werden und gleiche Tage mit gleichem Land mussten mit den Sektoren zusammengeführt werden. Dank einiger praktischer Typescript Features war dieses Problem leichter zu lösen als vielleicht in anderen Sprachen, trotzdem ist der Code nicht besonders sauber geworden:
```typescript
public getSectorsPerDay(country: Countries): {[id: string]: number | Date}[] {
    const d = this.getCo2Data({countryFilter: [country], yearFilter: [2020]});
    const dates = Array.from(new Set<number>(d.map(dp => dp.date.getTime())));
    const days = dates.map(date => d.filter(dp => dp.date.getTime() === date));
    const sectorsPerDay = days.map(day => day.map(dp => dp.sector));
    console.assert(days.length === sectorsPerDay.length);
    const buffer: {[id: string]: number | Date}[] = [];
    for (let i = 0; i < dates.length; i++) {
      const val = { ['date']: dates[i]};
      for (const sector of sectorsPerDay[i]) {
        val[sector.valueOf()] = days[i].filter(dp => dp.sector === sector)[0].mtCo2;
      }
      buffer.push(val);
    }
    return buffer;
  }
```

### Hover-Interaktion mit dem Co2- und Corona-Graphen 
* genaueres Anzeigen von detaillierteren Informationen: gewähltes Datum zur Mausposition, zugehörige Werte des Graphen und teils zugehörige berechnete Prozentanzeigen. - Detail on Demand (**Niklas Hirsch**)

#### Auffälligkeiten
Zu Beginn dachte ich, dass die Umsetzung einer Hoverfunktionalität nicht allzu schwierig fallen sollte, doch durch die recht unintuitive zu implementierende D3 Struktur stellte sich dies als eine komplizierte Aufgabe heraus. Anfangs musste ich durch viel Internetrecherche die Grundidee und den Aufbau/das Arbeiten mit D3 verstehen. Ein wichtiger Punkt dabei ist das Anbinden der richtigen Daten an das jeweilige svg-element, um den Text im angezeigten Tooltip dynamisch durch das Anpassen der Daten ändern zu können. Hierbei musste eine gut gewählte Struktur der angehängten svg-element gewählt werden. Außerdem musste das Tooltip mit der Maus mit bewegt werden und dabei die zugehörigen Daten erfasst und upgedatet werden. Das Errechnen dieser zugehörigen Daten zur jeweiligen Mausposititon war nicht trivial. Zudem stellte sich das Anordnen des Textes bei veränderter Zeilenanzahl, Größe, Länge des Textes angepasst an die Veränderung des Graphen als Herausforderung dar die mit der Entwickelten Erfahrung gegen ende immer besser gemeistert werden konnte.

## Geeignete Datensätze: 
* carbon-monitor-maingraphdatas.json
* (PublicData_Countries_v6).json
