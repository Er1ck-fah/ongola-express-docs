<div align="center">

<img src="docs/assets/logo.svg" alt="Ongola-Express-Logo" width="72" height="72">

# Ongola Express

**Verwaltung von Motorrad-Paketzustellungen — Yaoundé, Kamerun**

[English](README.md) · [Français](README.fr.md) · Deutsch

![Go 1.27](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Flutter 3.44](https://img.shields.io/badge/Flutter-3.44-02569B?logo=flutter&logoColor=white)
![PostgreSQL 16 + PostGIS](https://img.shields.io/badge/PostgreSQL-16%20%2B%20PostGIS%203.4-4169E1?logo=postgresql&logoColor=white)
![Lizenz: proprietär](https://img.shields.io/badge/Lizenz-propriet%C3%A4r-lightgrey)

</div>

> [!NOTE]
> Öffentliches Dokumentations-Repository. Der Quellcode von Ongola Express ist privat.
>
> Übersetzung von [README.md](README.md). Bei Abweichungen gilt die englische Fassung.

Ongola Express betreibt einen Paketzustelldienst von seiner Basis in Mimboman, Yaoundé, aus. Das System besteht aus der API, dem Dashboard für die Basis, der Android-App der Kuriere, der öffentlichen Sendungsverfolgung und einer selbst gehosteten Karte von Kamerun.

- **An der Basis** erfassen Lageristen Absender und Pakete, drucken Etiketten und übergeben Pakete; Disponenten bieten Kurieren Touren an und verfolgen sie live auf einer Karte; der Administrator verwaltet Geld, Konten, Fuhrpark und Berechtigungen.
- **Unterwegs** nehmen Kuriere Touren an, scannen Pakete bei der Abholung und erfassen jeden Zustellschritt mit Beweisfoto und kassiertem Bargeld — auch ohne Netz.
- **Empfänger und Absender** verfolgen ihr Paket über einen befristeten Link, der per SMS verschickt wird.

## Screenshots

Das Web-Dashboard, aufgenommen mit einer Demo-Datenbank voller erfundener Absender, Empfänger und Kuriere. Die Oberfläche ist auf Französisch, der Sprache ihrer Nutzer.

![Übersicht](docs/screenshots/overview.png)

![Live-Disposition auf der selbst gehosteten Karte von Yaoundé](docs/screenshots/dispatch.png)

| | |
|---|---|
| ![Paketannahme](docs/screenshots/intake.png)<br>**Paketannahme** | ![Zuweisung von Touren](docs/screenshots/assignment.png)<br>**Zuweisung von Touren** |
| ![Abholung an der Basis](docs/screenshots/pickup.png)<br>**Abholung an der Basis** | ![Kuriere](docs/screenshots/couriers.png)<br>**Kuriere** |
| ![Motorrad-Fuhrpark](docs/screenshots/motorbikes.png)<br>**Motorrad-Fuhrpark** | ![Nachrichten Kurier ↔ Basis](docs/screenshots/messages.png)<br>**Nachrichten Kurier ↔ Basis** |
| ![Rollenberechtigungen](docs/screenshots/roles.png)<br>**Rollenberechtigungen** | ![Dunkles Theme](docs/screenshots/overview-dark.png)<br>**Dunkles Theme** |

## Architektur

```mermaid
flowchart LR
    subgraph Clients
        W["Web-Dashboard<br/>React · TypeScript"]
        M["Kurier-App<br/>Flutter · SQLite offline"]
        T["Tracking-Seite<br/>öffentlicher Link"]
    end
    subgraph Server["VPS (Docker Compose)"]
        N["nginx<br/>statische Dateien · Reverse Proxy · CSP"]
        A["API<br/>Go · REST · WebSocket"]
        D[("PostgreSQL 16<br/>PostGIS")]
        TS["TileServer GL<br/>Kacheln Kamerun"]
    end
    W --> N
    T --> N
    N -- "/api, /t" --> A
    N -- "/tiles" --> TS
    M -- "HTTPS + WebSocket" --> A
    A <-- "SQL · LISTEN/NOTIFY" --> D
    A -. "Push" .-> F["FCM"]
    A -. "SMS" .-> S["SMS-Anbieter"]
```

Ein einziges Go-Binary bedient die REST-API und die WebSocket-Feeds. PostgreSQL ist die einzige zustandsbehaftete Komponente: Es erzwingt den Zustandsautomaten der Aufträge, hält die Live-Positionen der Kuriere und verteilt Änderungen per `LISTEN/NOTIFY` an alle Bildschirme. Ausgelegt ist das System auf 10 bis 30 Kuriere auf einem einzigen VPS; alle Karten und alle personenbezogenen Daten bleiben auf diesem Server.

Das Gesamtbild mit den wichtigsten Abläufen und ihren Begründungen steht in [**docs/architecture.de.md**](docs/architecture.de.md); einzelne Entscheidungen sind als [ADRs](docs/adr/README.md) (auf Englisch) festgehalten.

## Komponenten

| Komponente | Technologie | Stand |
|---|---|---|
| Backend (REST-API + WebSocket) | Go, chi, pgx, PostgreSQL 16 + PostGIS 3.4 | Im Einsatz |
| Web-Dashboard (Admin, Disponent, Lagerist) | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query, MapLibre GL JS | Im Einsatz |
| Kurier-App | Flutter (zuerst Android), SQLite | Im Einsatz, Vorabversion |
| Tracking-Seite (Empfänger, Absender) | Vom Backend ausgeliefert | Im Einsatz, noch ohne Karte |
| Karte | OpenStreetMap → Planetiler → TileServer GL, nur Kamerun | Im Einsatz |
| Benachrichtigungen | FCM-Push, SMS (Anbieter noch offen), Posteingang im Dashboard | Push und Posteingang im Einsatz; SMS werden protokolliert, bis ein Anbieter gewählt ist |
| Routenberechnung | OSRM, selbst gehostet | Nicht begonnen |

## Dokumentation

Die Einstiegsdokumente gibt es auf Englisch, Französisch und Deutsch. Englisch ist die Quelle: Bei Abweichungen gilt die englische Fassung. Referenzdokumente gibt es nur auf Englisch.

| Dokument | English | Français | Deutsch |
|---|---|---|---|
| Überblick (diese Datei) | [README](README.md) | [README.fr](README.fr.md) | [README.de](README.de.md) |
| Architektur | [architecture](docs/architecture.md) | [architecture.fr](docs/architecture.fr.md) | [architecture.de](docs/architecture.de.md) |
| Sicherheitsrichtlinie | [SECURITY](SECURITY.md) | [SECURITY.fr](SECURITY.fr.md) | [SECURITY.de](SECURITY.de.md) |

Referenz (nur Englisch):

- [Lastenheft v1.4](docs/specification-v1.4.md) — Anforderungen (öffentliche Ausgabe, ohne Kosten, Zeitschätzungen und offene Fragen)
- [Datenbankschema](docs/database.md) — PostgreSQL + PostGIS: Tabellen, Constraints und Entwurfsentscheidungen
- [Architekturentscheidungen (ADRs)](docs/adr/README.md) — warum das System so gebaut ist
- [Änderungsprotokoll](CHANGELOG.md)

Die API-Referenz und die Entwicklerdokumentation bleiben im privaten Repository.

## Technische Grundsätze

- **Pakete nach Fachlichkeit.** Das Backend ist nach Fachdomänen geschnitten (`order`, `cash`, `courier`…), nicht nach technischen Schichten; Handler hängen von kleinen Interfaces ab und werden mit Fakes getestet.
- **Die Datenbank sichert die Invarianten.** Auftragsübergänge, Beträge, Telefonnummern und Eindeutigkeit prüfen PostgreSQL-Constraints und -Trigger, nicht nur der Code. Migrationen sind nummeriert, ins Binary eingebettet und werden nach dem Merge nie mehr geändert.
- **Idempotente Schreibvorgänge.** Jeder Schreibvorgang, den ein Client wiederholen kann (Annahme, Übergänge, Nachrichten, Offline-Schritte), trägt einen Idempotenzschlüssel.
- **Sicher als Standard.** argon2id-Passwörter, rotierende Refresh-Tokens mit Wiederverwendungserkennung, `HttpOnly`-Session-Cookies, strikte CSP, AES-256-GCM-Verschlüsselung personenbezogener Daten mit Blind Indexes, ein Audit-Log, das nur angehängt wird. Details: [SECURITY.de.md](SECURITY.de.md).
- **Offline-first-Kurier-App.** Der Server bleibt die Quelle der Wahrheit; das Telefon hält einen Lese-Cache und einen geordneten Postausgang und synchronisiert sich über einen Delta-Feed neu.
- **Tests auf jeder Ebene.** Go-Unit- und -Integrationstests gegen ein echtes PostGIS, Vitest + Testing Library für das Dashboard, Flutter-Widget-Tests gegen eine Fake-API.
- **Selbst gehostet, ohne Dritte.** Kein Google Maps, kein Mapbox, keine Analysetools: Positionen der Kuriere und Kundendaten bleiben auf dem Server.

## Stand und Roadmap

Phase 1 (MVP) läuft. Bereits vorhanden:

- **Konten und Zugriff:** Web-Sitzungen und mobile Tokens, Personalkonten, Passwort-Reset, Deaktivierung, vom Administrator konfigurierbare Rollenberechtigungen.
- **Absender und Aufträge:** Registrierung mit verschlüsselter CNI-Nummer, Annahme mit Paketfotos, zonenbasierte Gebühren, druckbare Etiketten, ein von der Datenbank erzwungener Zustandsautomat.
- **Disposition:** Touren mit bis zu 20 Aufträgen, Annahmefrist, Rücknahme mit Begründung; zweistufige Abholung an der Basis (Scan des Kuriers + Bestätigung des Lageristen).
- **Zustellung:** jeder Schritt, Fehlschlaggründe, Beweisfoto, an der Tür kassiertes Bargeld.
- **Geld:** Bargeldabgabe an der Basis, Auszahlungen an Absender, Vergütungsregeln und Abrechnungen der Kuriere.
- **Live-Betrieb:** Echtzeitkarte der Kuriere, Wege, Alarme bei Signalverlust und Stillstand; jeder Bildschirm aktualisiert sich, sobald sich Daten ändern.
- **Fuhrpark und Papiere:** Motorräder, Kurierdokumente mit verschlüsselten Scans; ein abgelaufenes Dokument sperrt neue Aufträge.
- **Kommunikation:** Push-Benachrichtigungen, Posteingang im Dashboard, eine Unterhaltung Kurier ↔ Basis pro Auftrag, Tracking-Links für Empfänger und Absender.
- **Kurier-App:** Touren, Scans, Zustellschritte, Bargeld, Verdienst, Verlauf, GPS im Hintergrund, Offline-Schritte und Delta-Synchronisation.

Als Nächstes: Versionskonflikte im Dashboard, Bearbeitung von Zonen und Tarifen, Berichte und Exporte, Map-Matching und Abweichungsalarme (OSRM), CNI-Prüfung per OCR (Phase 3).

## Sicherheit

Eine Schwachstelle melden, und das Sicherheitsdesign in Kürze: [SECURITY.de.md](SECURITY.de.md).

## Lizenz

Proprietär. Copyright © 2026 Ongola Express. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).

Kartendaten © OpenStreetMap-Mitwirkende, unter der [ODbL](https://opendatacommons.org/licenses/odbl/).
