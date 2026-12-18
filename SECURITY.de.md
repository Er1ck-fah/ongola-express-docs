# Sicherheitsrichtlinie

[English](SECURITY.md) · [Français](SECURITY.fr.md) · Deutsch

> [!NOTE]
> Übersetzung von [SECURITY.md](SECURITY.md). Bei Abweichungen gilt die englische Fassung.

Ongola Express speichert personenbezogene Daten (Nummern und Scans nationaler Personalausweise, Telefonnummern, Adressen, Live-Positionen der Kuriere) und wickelt Bargeld ab. Sicherheitsprobleme haben höchste Priorität.

## Unterstützte Versionen

| Version | Unterstützt |
|---|---|
| `main` und das neueste Release | Ja |
| Ältere Releases | Nein: auf das neueste Release aktualisieren |

## Eine Schwachstelle melden

**Für eine Schwachstelle weder ein Issue noch einen Pull Request öffnen** und sie nicht in einem gemeinsamen Kanal besprechen.

1. Öffnen Sie eine private Meldung: Reiter **Security** dieses Repositorys → **Report a vulnerability**.
2. Beschreiben Sie das Problem, die betroffene Komponente und Version oder den Commit, die Schritte zur Reproduktion und die erwartete Auswirkung.
3. Greifen Sie nicht auf fremde Daten zu, ändern oder behalten Sie sie nicht, und testen Sie nicht ohne schriftliche Erlaubnis gegen den Produktionsserver.

Sie erhalten innerhalb von **3 Werktagen** eine Eingangsbestätigung und innerhalb von **10 Werktagen** eine Bewertung. Die Behebung eines bestätigten Problems wird veröffentlicht, sobald sie bereit ist, und die meldende Person wird informiert, bevor Details weitergegeben werden.

## Sicherheitsdesign in Kürze

- **Passwörter:** argon2id, Vergleich in konstanter Zeit, Anmeldedrosselung pro Konto und pro Client-Adresse.
- **Sitzungen:** JWT-Access-Tokens mit 15 Minuten; einmal verwendbare, rotierende Refresh-Tokens, gehasht gespeichert; die Wiederverwendung eines alten widerruft alle Sitzungen des Benutzers. Refresh-Tokens des Dashboards liegen in einem `HttpOnly`-, `Secure`-, `SameSite=Strict`-Cookie; ein eigener Header blockiert Cross-Site-Anfragen.
- **Autorisierung:** eine Berechtigung pro Route, dazu Eigentumsprüfungen in den Services.
- **Personenbezogene Daten:** AES-256-GCM, an die Zeile gebunden; HMAC-SHA256-Blind-Indexes für Suchen; jeder Abruf eines Dokumentscans wird protokolliert.
- **Tracking-Links:** 256-Bit-Tokens, gehasht gespeichert, Ablauf 24 h nach Abschluss des Auftrags; no-store, no-referrer, no-index.
- **Browser:** strikte Content Security Policy ohne Inline-Code, `nosniff`, `Referrer-Policy`, `Permissions-Policy`; WebSocket-Origin geprüft.
- **Uploads:** Größenlimit, Inhaltstyp erkannt, vom Server erzeugte Schlüssel.
- **Nachvollziehbarkeit:** Audit-Log nur zum Anhängen, von einem Datenbank-Trigger erzwungen.
- **Container:** Distroless, ohne Root, ohne Shell.

Mehr dazu in der [Architektur](docs/architecture.de.md#5-sicherheitsarchitektur).
