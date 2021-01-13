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
> * [ ] Anzeige der anteiligen Änderungen je Sektor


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


## Geeignete Datensätze: 
* carbon-monitor-maingraphdatas.json
* (PublicData_Countries_v6).json
