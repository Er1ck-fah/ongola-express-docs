# Changelog

All notable changes to Ongola Express are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/). English only: this is a reference document.

Until 1.0.0, the API and the database schema may change between minor versions; migrations always upgrade an existing database.

## Unreleased

### Added

- Screenshots of the web dashboard in the READMEs (English, French, German), taken on a demo database with made-up data.

## 0.1.0 - 2026-12-17

First version of the system for phase 1 (MVP), covering intake at the base through delivery and cash reconciliation. Schema version: migration 22.

### Added

- **Database:** PostgreSQL 16 + PostGIS schema with the order state machine enforced by triggers, monthly-partitioned GPS history and an append-only audit log.
- **Backend:** Go API in a single binary with migrations, admin CLI, health checks and structured logs; senders with encrypted CNI numbers; parcel intake with photos and zone pricing; rounds offered to couriers with acceptance timeout; two-party pickup at the base; delivery steps, failure reasons and proof of delivery; cash handover; sender payouts; courier pay rules and settlements; GPS tracking; expiring tracking links and the public tracking page.
- **Web dashboard:** secure web sessions; overview; live dispatch map on self-hosted tiles; configurable role permissions; intake form and labels; assignment screen; pickup screen; motorbike fleet; courier documents with encrypted scans, blocking couriers with expired papers; notification bell; staff account management; light and dark themes.
- **Notifications:** worker sending FCM push and SMS, staff inbox.
- **Courier app (Flutter):** rounds, pickup scans, delivery steps, cash and earnings; in-app notifications and history; background tracking with the screen off and offline delivery steps; courier ↔ base messaging, one conversation per order; settings read from `mobile/.env`; SQLite storage readable and writable offline; delta sync with `GET /me/sync`.
- **Real time:** every dashboard and app screen follows database changes over WebSocket.
- **Documentation:** architecture overview and decision records; entry documents in English, French and German; API reference split out of the backend README; contributing guide, security policy, changelog, license, issue and pull request templates.

### Changed

- Repository content translated to English (code, docs, commits); the user interface stays in French.
- Dashboard navigation reworked: user menu in the top bar, collapsible menu, duplicate elements removed.
