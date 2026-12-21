<img src="https://www.munichways.de/wp-content/uploads/2020/11/MunichWays_Logo_Web_72dpi.png" height="120">

# MunichWays: So einfach wie Radfahren

MunichWays ist eine ehrenamtliche Bürgerinitiative und Mobilitätsgruppe bei
[Green City e. V.](https://www.greencity.de). Wir dokumentieren seit 2017 das
Radwegenetz in und um München, machen das **RadlVorrang-Netz** sichtbar und
setzen uns dafür ein, dass diese Routen beim Ausbau der Radinfrastruktur
Vorrang bekommen. Alle unsere Lösungen sind kostenlos und Open Source.

*English: MunichWays is a volunteer initiative in Munich. We map the quality of
cycling routes, publish them as open data, and offer a free app and a bike
route planner (RadlNavi). Contributions are welcome, see "Mitmachen" below.*

## Was wir anbieten

| Lösung | Was sie für Radfahrende tut | Wo |
|---|---|---|
| **MunichWays App** (Android, iOS) | Karte mit dem bewerteten Radwegenetz, Routenplanung mit RadlNavi, Sprachnavigation, Trinkwasser, Toiletten, Reparaturstationen | [munichways.de/app](https://www.munichways.de/app/) |
| **RadlNavi** (Web) | Routenplaner im Browser, der gut bewertete Radwege bevorzugt (Varianten Standard, Direkt, Entdecken) | [radlnavi.munichways.de](https://radlnavi.munichways.de) |
| **Karten und Daten** | RadlVorrang-Netz und Bewertung jedes Wegs (Ampelfarben), als Karten auf der Website und als offene GeoJSON-Dateien | [munichways.de/unsere-karten](https://www.munichways.de/unsere-karten/) |

Die Grundlage ist die **Masterliste**: eine Tabelle, in der wir Strecken
bewerten (Farbe, Ausbaustatus, RadlVorrang-Route). Sie wird mit
[OpenStreetMap](https://www.munichways.de/osm/) verknüpft, wo Ehrenamtliche
zusätzlich das Tag `class:bicycle` pflegen.

## Wie die Teile zusammenhängen

```mermaid
flowchart LR
  ML["Masterliste<br/>(Google Sheet)"] --> MLA
  OSM["OpenStreetMap<br/>(class:bicycle)"] --> MLA
  MLA["masterliste<br/>GitHub Actions, So."] -->|V20 + happy_bike_level| WS
  WS["Webspace munichways.de/App<br/>(Host Europe)"] --> EXP
  EXP["radlvorrangnetz-export<br/>GitHub Actions"] -->|Karten-Dateien, POIs| WS
  OSM --> RN
  WS -->|V20 Geheimtipps| RN
  RN["RadlNavi<br/>Google Cloud Run"] --> WEB["radlnavi.munichways.de"]
  WS --> APP["MunichWays App<br/>Android / iOS"]
  RN -->|Routing-API| APP
```

## Wo läuft was

| Komponente | Repository | Technik | Läuft auf |
|---|---|---|---|
| Masterliste (Bewertung) | – | Google Sheet | Google Drive von MunichWays |
| Masterliste-Werkzeug und GeoJSON-Export | [masterliste](https://github.com/MunichWays/masterliste) | Node.js, OpenLayers | lokal im Browser; Export jeden Sonntag per GitHub Actions nach Webspace und Google Drive |
| Karten-Dateien und POIs | [radlvorrangnetz-export](https://github.com/MunichWays/radlvorrangnetz-export) | Python, GeoPandas | GitHub Actions (sonntags Karten, montags POIs) nach Webspace `App/` |
| Webspace und Website | – | WordPress, Dateiablage `munichways.de/App/` | Host Europe Webhosting |
| RadlNavi Web, API und Routing | [munichways-radlnavi](https://github.com/MunichWays/munichways-radlnavi) | React, Python (FastAPI), OSRM | Google Cloud Run (`europe-west3`), Kartenbau wöchentlich per Cloud Build |
| MunichWays App | [munich-ways-app](https://github.com/MunichWays/munich-ways-app) | Flutter (Dart) | Google Play, App Store; Release per GitHub Actions |

Externe Dienste der App: Kartenkacheln von OpenFreeMap, Adresssuche über
Geoapify und Nominatim, BRouter als Ausweich-Routing, Fotos über Mapillary.

## Mitmachen

Wir sind ein kleines Team von Ehrenamtlichen und freuen uns über Unterstützung,
auch für ein paar Wochen oder Monate:

- **Entwicklung** (Flutter, React, Python, OSRM): Einstieg über die README des
  jeweiligen Repositorys, Abschnitt *Lokal starten*.
- **OSM-Mapping**: [Anleitung im Wiki](https://github.com/MunichWays/OSM/wiki/How-To-OSM-Erg%C3%A4nzen)
- **Offene Aufgaben**: [Scrumboard](https://github.com/orgs/MunichWays/projects/1)
- **Kontakt und Treffen**, zum Beispiel beim Radlhack: [munichways.de](https://www.munichways.de)

## Weitere Repositorys

| Repository | Status |
|---|---|
| [OSM](https://github.com/MunichWays/OSM) | Wiki und Skripte zum OSM-Mapping |
| [bike-infrastructure](https://github.com/MunichWays/bike-infrastructure) | Gute Beispiele für Radinfrastruktur ([Website](https://www.munichways.de/infrastruktur-elemente/)) |
| [tempo-30-potenzialanalyse](https://github.com/MunichWays/tempo-30-potenzialanalyse) | Analyse |
| [Carto](https://github.com/MunichWays/Carto), [daten](https://github.com/MunichWays/daten), [QGIS](https://github.com/MunichWays/QGIS), [radlnavi](https://github.com/MunichWays/radlnavi) | Historisch: Carto ist seit 2026 durch masterliste und radlvorrangnetz-export ersetzt, `radlnavi` durch `munichways-radlnavi` |

GeoJSON-Downloads: [Google Drive, RadlVorrang-Netz/Download](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing)

---

[www.munichways.de](https://www.munichways.de), in Kooperation mit [Green City e. V.](https://www.greencity.de)
