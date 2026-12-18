<div align="center">

<img src="docs/assets/logo.svg" alt="Logo Ongola Express" width="72" height="72">

# Ongola Express

**Gestion de livraisons de colis à moto — Yaoundé, Cameroun**

[English](README.md) · Français · [Deutsch](README.de.md)

![Go 1.27](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Flutter 3.44](https://img.shields.io/badge/Flutter-3.44-02569B?logo=flutter&logoColor=white)
![PostgreSQL 16 + PostGIS](https://img.shields.io/badge/PostgreSQL-16%20%2B%20PostGIS%203.4-4169E1?logo=postgresql&logoColor=white)
![Licence : propriétaire](https://img.shields.io/badge/licence-propri%C3%A9taire-lightgrey)

</div>

> [!NOTE]
> Dépôt public de documentation. Le code source d'Ongola Express est privé.
>
> Traduction de [README.md](README.md). En cas de différence, la version anglaise fait foi.

Ongola Express exploite un service de livraison de colis depuis sa base de Mimboman, à Yaoundé. Le système comprend l'API, le tableau de bord utilisé à la base, l'application Android des livreurs, la page de suivi publique et une carte du Cameroun auto-hébergée.

- **À la base**, les magasiniers enregistrent les expéditeurs et les colis, impriment les étiquettes et remettent les colis ; les dispatcheurs proposent des tournées aux livreurs et les suivent en direct sur une carte ; l'administrateur gère l'argent, les comptes, la flotte et les permissions.
- **Sur la route**, les livreurs acceptent les tournées, scannent les colis au ramassage, enregistrent chaque étape de livraison avec une photo de preuve et l'argent encaissé — même sans réseau.
- **Destinataires et expéditeurs** suivent leur colis grâce à un lien à durée limitée envoyé par SMS.

## Captures d'écran

Le tableau de bord web, capturé sur une base de démonstration remplie d'expéditeurs, de destinataires et de livreurs inventés.

![Vue générale](docs/screenshots/overview.png)

![Dispatch en direct sur la carte auto-hébergée de Yaoundé](docs/screenshots/dispatch.png)

| | |
|---|---|
| ![Réception des colis](docs/screenshots/intake.png)<br>**Réception des colis** | ![Affectation des tournées](docs/screenshots/assignment.png)<br>**Affectation des tournées** |
| ![Ramassage à la base](docs/screenshots/pickup.png)<br>**Ramassage à la base** | ![Livreurs](docs/screenshots/couriers.png)<br>**Livreurs** |
| ![Flotte de motos](docs/screenshots/motorbikes.png)<br>**Flotte de motos** | ![Messages livreur ↔ base](docs/screenshots/messages.png)<br>**Messages livreur ↔ base** |
| ![Permissions par rôle](docs/screenshots/roles.png)<br>**Permissions par rôle** | ![Thème sombre](docs/screenshots/overview-dark.png)<br>**Thème sombre** |

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        W["Tableau de bord web<br/>React · TypeScript"]
        M["App livreur<br/>Flutter · SQLite hors ligne"]
        T["Page de suivi<br/>lien public"]
    end
    subgraph Server["VPS (Docker Compose)"]
        N["nginx<br/>fichiers statiques · reverse proxy · CSP"]
        A["API<br/>Go · REST · WebSocket"]
        D[("PostgreSQL 16<br/>PostGIS")]
        TS["TileServer GL<br/>tuiles du Cameroun"]
    end
    W --> N
    T --> N
    N -- "/api, /t" --> A
    N -- "/tiles" --> TS
    M -- "HTTPS + WebSocket" --> A
    A <-- "SQL · LISTEN/NOTIFY" --> D
    A -. "push" .-> F["FCM"]
    A -. "SMS" .-> S["Fournisseur SMS"]
```

Un seul binaire Go sert l'API REST et les flux WebSocket. PostgreSQL est le seul composant avec état : il impose la machine à états des commandes, conserve les positions en direct des livreurs et diffuse les changements à tous les écrans via `LISTEN/NOTIFY`. La conception vise 10 à 30 livreurs sur un seul VPS et garde toutes les cartes et toutes les données personnelles sur ce serveur.

La vue complète, avec les flux principaux et leurs justifications, est dans [**docs/architecture.fr.md**](docs/architecture.fr.md) ; chaque décision est consignée dans un [ADR](docs/adr/README.md) (en anglais).

## Composants

| Composant | Technologie | État |
|---|---|---|
| Backend (API REST + WebSocket) | Go, chi, pgx, PostgreSQL 16 + PostGIS 3.4 | En service |
| Tableau de bord web (admin, dispatcheur, magasinier) | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query, MapLibre GL JS | En service |
| App livreur | Flutter (Android d'abord), SQLite | En service, pré-version |
| Page de suivi (destinataires, expéditeurs) | Servie par le backend | En service, sans carte pour l'instant |
| Carte | OpenStreetMap → Planetiler → TileServer GL, Cameroun uniquement | En service |
| Notifications | Push FCM, SMS (fournisseur à choisir), boîte de réception du tableau de bord | Push et boîte en service ; SMS écrits dans le journal tant qu'aucun fournisseur n'est choisi |
| Calcul d'itinéraires | OSRM, auto-hébergé | Pas commencé |

## Documentation

Les documents d'entrée existent en anglais, en français et en allemand. L'anglais est la source : en cas de différence, la version anglaise fait foi. Les documents de référence sont en anglais uniquement.

| Document | English | Français | Deutsch |
|---|---|---|---|
| Présentation (ce fichier) | [README](README.md) | [README.fr](README.fr.md) | [README.de](README.de.md) |
| Architecture | [architecture](docs/architecture.md) | [architecture.fr](docs/architecture.fr.md) | [architecture.de](docs/architecture.de.md) |
| Politique de sécurité | [SECURITY](SECURITY.md) | [SECURITY.fr](SECURITY.fr.md) | [SECURITY.de](SECURITY.de.md) |

Référence (en anglais uniquement) :

- [Cahier des charges v1.4](docs/specification-v1.4.md) — exigences (édition publique, sans les coûts, les estimations de durée ni les questions ouvertes)
- [Schéma de base de données](docs/database.md) — PostgreSQL + PostGIS : tables, contraintes et choix de conception
- [Décisions d'architecture (ADR)](docs/adr/README.md) — pourquoi le système est construit ainsi
- [Journal des modifications](CHANGELOG.md)

La référence API et les guides de développement restent dans le dépôt privé.

## Pratiques d'ingénierie

- **Paquets organisés par métier.** Le backend est découpé par domaine (`order`, `cash`, `courier`…), pas par couche technique ; les handlers dépendent de petites interfaces et sont testés avec des doublures.
- **La base de données garantit les invariants.** Transitions de commande, montants, numéros de téléphone et unicité sont vérifiés par des contraintes et des triggers PostgreSQL, pas seulement par le code. Les migrations sont numérotées, embarquées dans le binaire et jamais modifiées une fois fusionnées.
- **Écritures idempotentes.** Toute écriture qu'un client peut rejouer (réception, transitions, messages, étapes hors ligne) porte une clé d'idempotence.
- **Sécurité par défaut.** Mots de passe argon2id, jetons de rafraîchissement à rotation avec détection de réutilisation, cookies de session `HttpOnly`, CSP stricte, chiffrement AES-256-GCM des données personnelles avec index aveugles, journal d'audit en ajout seul. Détails : [SECURITY.fr.md](SECURITY.fr.md).
- **App livreur pensée hors ligne.** Le serveur reste la source de vérité ; le téléphone garde un cache de lecture et une file d'envoi ordonnée, et se resynchronise par un flux de deltas.
- **Des tests à chaque couche.** Tests unitaires et d'intégration Go sur un vrai PostGIS, Vitest + Testing Library pour le tableau de bord, tests de widgets Flutter sur une fausse API.
- **Auto-hébergé, sans tiers.** Ni Google Maps, ni Mapbox, ni outil d'analyse : les positions des livreurs et les données des clients restent sur le serveur.

## État et feuille de route

La phase 1 (MVP) est en cours. Déjà en place :

- **Comptes et accès :** sessions web et jetons mobiles, comptes du personnel, réinitialisation de mot de passe, désactivation, permissions par rôle configurables par l'administrateur.
- **Expéditeurs et commandes :** enregistrement avec numéro de CNI chiffré, réception avec photos des colis, frais par zone, étiquettes imprimables, machine à états imposée par la base.
- **Dispatch :** tournées de 20 commandes au plus, délai d'acceptation, reprise motivée ; ramassage à la base en deux temps (scan du livreur + confirmation du magasinier).
- **Livraison :** chaque étape, motifs d'échec, photo de preuve, argent encaissé à la porte.
- **Argent :** versements d'espèces à la base, reversements aux expéditeurs, règles de rémunération et décomptes des livreurs.
- **Opérations en direct :** carte des livreurs en temps réel, trajets, alertes de perte de signal et d'immobilité ; chaque écran se met à jour quand les données changent.
- **Flotte et papiers :** motos, documents des livreurs avec scans chiffrés ; un papier expiré bloque les nouvelles commandes.
- **Communication :** notifications push, boîte de réception du tableau de bord, une conversation livreur ↔ base par commande, liens de suivi pour destinataires et expéditeurs.
- **App livreur :** tournées, scans, étapes de livraison, argent, gains, historique, GPS en arrière-plan, étapes hors ligne et synchronisation par deltas.

Ensuite : conflits de version sur le tableau de bord, édition des zones et des tarifs, rapports et exports, recalage sur route et alertes de déviation (OSRM), contrôle de CNI par OCR (phase 3).

## Sécurité

Signaler une vulnérabilité, et la sécurité en bref : [SECURITY.fr.md](SECURITY.fr.md).

## Licence

Propriétaire. Copyright © 2026 Ongola Express. Tous droits réservés. Voir [LICENSE](LICENSE).

Données cartographiques © contributeurs OpenStreetMap, sous licence [ODbL](https://opendatacommons.org/licenses/odbl/).
