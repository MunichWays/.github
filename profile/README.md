<img src="https://www.munichways.de/wp-content/uploads/2020/11/MunichWays_Logo_Web_72dpi.png" height="120">

# MunichWays: So einfach wie Radfahren

MunichWays ist eine ehrenamtliche Bürgerinitiative und Mobilitätsgruppe bei
[Green City e. V.](https://www.greencity.de). Wir zeigen, wie angenehm oder
stressig sich Wege mit dem Rad fahren lassen, planen Radrouten danach und
setzen uns für das **RadlVorrang-Netz** in München ein. Alle Lösungen sind
kostenlos, Open Source und beruhen auf
[OpenStreetMap](https://www.munichways.de/osm/).

*English: MunichWays is a volunteer initiative in Munich. Based on OpenStreetMap,
we rate how comfortable streets are for cycling, show this on a map and plan bike
routes with it: worldwide in basic form, in Bavaria with our own criteria, in
Munich with extra details. Free app and web route planner (RadlNavi).
Contributions are welcome, see "Mitmachen" below.*

## Was wir anbieten

| Lösung | Was sie für Radfahrende tut | Wo |
|---|---|---|
| **RadlNavi** (Web) | Radkarte in Ampelfarben und Routenplaner, der angenehme Wege bevorzugt (Standard, Direkt, Entdecken) | [radlnavi.munichways.de](https://radlnavi.munichways.de) |
| **MunichWays App** (Android, iOS) | Dieselbe Karte und Routen mit Sprachnavigation, dazu Trinkwasser, Toiletten, Reparaturstationen | [munichways.de/app](https://www.munichways.de/app/) |
| **Karten und offene Daten** | Karten auf der Website, GeoJSON-Dateien zum Weiterverwenden | [munichways.de/unsere-karten](https://www.munichways.de/unsere-karten/) |

## Drei Ebenen: weltweit, Bayern, München

| Gebiet | Radkarte | Routing | Datenbasis |
|---|---|---|---|
| **Weltweit** | Basis-Färbung nach Art und Oberfläche des Wegs | [BRouter](https://brouter.de/brouter/) | OpenStreetMap |
| **Bayern** | Bewertung nach den MunichWays-Kriterien: zuerst das OSM-Tag `class:bicycle`, sonst die [MunichWays Formel](https://radlnavi.munichways.de/formel/) | eigenes Routing mit OSRM | OpenStreetMap inkl. `class:bicycle` |
| **München** | zusätzliche Details: RadlVorrang-Routen, Fotos, Forderungen, Planungsstand, Geheimtipps | wie Bayern, Geheimtipps fließen ins Entdecken-Routing ein | zusätzlich die **Masterliste** (optional) |

Grundlage ist überall OpenStreetMap. Die Bewertung pflegen Ehrenamtliche
direkt dort über `class:bicycle`
([Anleitung](https://github.com/MunichWays/OSM/wiki/How-To-OSM-Erg%C3%A4nzen)).
Die Masterliste, eine Tabelle von MunichWays, ergänzt nur noch für München
Details, Forderungen und Plandaten.

## Wie die Teile zusammenhängen

```mermaid
flowchart LR
  OSM["OpenStreetMap<br/>inkl. class:bicycle"] --> RN
  RN["RadlNavi<br/>Google Cloud Run<br/>Bewertungskarte + OSRM (Bayern)"] --> WEB["radlnavi.munichways.de"]
  RN -->|Routen, Radkarte| APP["MunichWays App<br/>Android / iOS"]
  BR["BRouter<br/>(außerhalb Bayerns)"] --> WEB
  BR --> APP
  ML["Masterliste<br/>(nur München, optional)"] --> MLA["masterliste<br/>GitHub Actions"]
  OSM --> MLA
  MLA -->|V20 Details| WS["Webspace munichways.de/App<br/>(Host Europe)"]
  WS --> RN
  WS --> APP
  WS --> EXP["radlvorrangnetz-export<br/>Karten, POIs"]
  OSM -->|POIs| EXP
  EXP --> WS
```

## Wo läuft was

| Komponente | Repository | Technik | Läuft auf |
|---|---|---|---|
| RadlNavi Web, API, Routing und Bewertungskarte | [munichways-radlnavi](https://github.com/MunichWays/munichways-radlnavi) | React, Python (FastAPI), OSRM | Google Cloud Run (`europe-west3`), Karte und Routing-Graph für Bayern wöchentlich neu per Cloud Build |
| MunichWays App | [munich-ways-app](https://github.com/MunichWays/munich-ways-app) | Flutter (Dart) | Google Play, App Store; Release per GitHub Actions |
| Masterliste München (optional): Mapping-Werkzeug und GeoJSON-Export | [masterliste](https://github.com/MunichWays/masterliste) | Node.js, OpenLayers; Tabelle in Google Sheets | lokal im Browser; Export jeden Sonntag per GitHub Actions nach Webspace und Google Drive |
| Karten-Dateien und POIs | [radlvorrangnetz-export](https://github.com/MunichWays/radlvorrangnetz-export) | Python, GeoPandas | GitHub Actions (sonntags Karten, montags POIs) nach Webspace `App/` |
| Webspace und Website | – | WordPress, Dateiablage `munichways.de/App/` | Host Europe Webhosting |

Externe Dienste: Hintergrundkarte von OpenFreeMap, Routing außerhalb Bayerns
über BRouter, Adresssuche über Geoapify und Nominatim, Fotos über Mapillary.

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
| [Carto](https://github.com/MunichWays/Carto), [daten](https://github.com/MunichWays/daten), [QGIS](https://github.com/MunichWays/QGIS), [radlnavi](https://github.com/MunichWays/radlnavi) | **Archiviert** (nur noch lesbar, seit Dezember 2026): Carto ist durch masterliste und radlvorrangnetz-export ersetzt, `radlnavi` durch `munichways-radlnavi`, daten und QGIS sind alte Test- und How-To-Sammlungen |

GeoJSON-Downloads: [Google Drive, RadlVorrang-Netz/Download](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing)

---

[www.munichways.de](https://www.munichways.de), in Kooperation mit [Green City e. V.](https://www.greencity.de)
