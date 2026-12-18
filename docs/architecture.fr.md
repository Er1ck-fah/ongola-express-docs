# Architecture

[English](architecture.md) · Français · [Deutsch](architecture.de.md)

> [!NOTE]
> Traduction de [architecture.md](architecture.md). En cas de différence, la version anglaise fait foi.

Ce document explique comment Ongola Express est construit et pourquoi. C'est le point de départ avant de modifier quoi que ce soit qui traverse la frontière d'un composant. Les exigences viennent du [cahier des charges v1.4](specification-v1.4.md) ; les tables sont dans le [schéma de base de données](database.md) ; chaque décision importante a son [ADR](adr/README.md) (documents de référence en anglais).

## 1. Contexte

```mermaid
flowchart TB
    subgraph Base["Base (Mimboman)"]
        SK["Magasinier"]
        DI["Dispatcheur"]
        AD["Administrateur"]
    end
    CO["Livreur<br/>(téléphone Android, réseau instable)"]
    RE["Destinataire / expéditeur<br/>(tout téléphone)"]
    OE["Système Ongola Express"]
    SK -- "réception, étiquettes, ramassage, retours" --> OE
    DI -- "tournées, carte en direct, incidents" --> OE
    AD -- "argent, comptes, flotte, permissions" --> OE
    CO -- "offres, scans, étapes de livraison, espèces, GPS" --> OE
    OE -- "lien de suivi par SMS" --> RE
    RE -- "ouvre le lien, partage une position" --> OE
```

Les contraintes qui orientent chaque choix :

- **Petite flotte, un seul site.** 10 à 30 livreurs, une base, un VPS. L'exploitation compte plus que la montée en charge horizontale.
- **Réseau mobile peu fiable.** Les livreurs perdent la couverture en pleine livraison ; l'app doit continuer à fonctionner puis se rattraper.
- **Économie en espèces.** Aucun paiement électronique : frais et contre-remboursement sont encaissés en liquide et rapprochés à la base.
- **Données personnelles.** Des numéros et des scans de carte nationale d'identité (CNI) sont conservés ; ils doivent rester illisibles sans des clés gardées hors du serveur.
- **Aucun tiers.** Les positions des livreurs et les adresses des clients ne partent ni chez un fournisseur de cartes ni chez un outil d'analyse.

## 2. Conteneurs

```mermaid
flowchart LR
    W["Tableau de bord web<br/>SPA React"] --> N
    T["Page de suivi<br/>/t/{token}"] --> N
    N["nginx<br/>(image web)"] -- "/api/, /t/" --> A
    N -- "/tiles/" --> TS["TileServer GL"]
    M["App livreur<br/>Flutter + SQLite"] -- "HTTPS, WebSocket" --> A
    A["API — binaire Go<br/>REST · WebSocket · tâches de fond"] <--> D[("PostgreSQL 16 + PostGIS")]
    A --> FS[("Stockage de fichiers<br/>photos, scans chiffrés")]
    A -. "push" .-> FCM["Firebase Cloud Messaging"]
    A -. "SMS" .-> SMS["Fournisseur SMS (à choisir)"]
```

| Conteneur | Rôle | Remarques |
|---|---|---|
| **nginx** (`web/`) | Sert le tableau de bord, relaie `/api/`, `/t/` et `/tiles/` sur une seule origine, pose la CSP et les en-têtes de sécurité | Une seule origine : pas de CORS, et les cookies de session peuvent être `SameSite=Strict` |
| **API** (`backend/`) | API REST, flux WebSocket, tâches de fond (notifications, expiration des offres, partitions GPS), CLI (`migrate`, `admin create`) | Un seul binaire, image distroless sans root |
| **PostgreSQL + PostGIS** | Tout l'état : commandes, argent, positions en direct, journal d'audit, notifications de changement, journal de synchronisation | Zones et distances en géométrie PostGIS |
| **Stockage de fichiers** | Photos des colis, preuves de livraison, scans de documents chiffrés | Répertoire local derrière une interface (`internal/storage`) ; compatible S3 plus tard |
| **TileServer GL** (`maps/`) | Tuiles vectorielles et polices du Cameroun construites depuis OpenStreetMap | Facultatif : sans tuiles, la carte affiche un fond uni |
| **App livreur** (`mobile/`) | Client Android capable de travailler hors ligne | File d'envoi SQLite, cache de lecture et synchronisation par deltas |

## 3. Structure du backend

Le code Go sous `backend/internal/` est découpé par **domaine métier** — `order`, `sender`, `cash`, `payout`, `settlement`, `courier`, `motorbike`, `tracking`, `message`… — avec quelques paquets techniques partagés (`database`, `auth`, `pii`, `storage`, `apperr`, `audit`). `httpapi` est le seul paquet qui connaît HTTP : un fichier de handlers par domaine, chacun dépendant d'une petite interface du service qu'il appelle. Les handlers sont donc testés avec des doublures et les services sur une vraie base de données.

Conventions communes à tous les paquets :

- **Erreurs.** Elles ne franchissent la frontière HTTP que sous forme de valeurs `apperr` : une nature (traduite en code HTTP) et un code stable lisible par machine (`invalid_transition`, `courier_papers_expired`…). Tout le reste devient une erreur 500 générique.
- **Acteurs.** Chaque appel de service reçoit l'`actor` qui agit (un utilisateur avec son rôle, ou le système) ; il pilote les contrôles de permission et les entrées d'audit.
- **Permissions.** Les routes exigent une permission (`internal/perm`), pas un rôle ; quel rôle détient quelle permission est une donnée (`internal/access`), modifiable par l'administrateur.
- **Transactions.** Une opération métier et son entrée d'audit sont écrites dans la même transaction.

## 4. Flux principaux

### 4.1 Cycle de vie d'une commande

```mermaid
stateDiagram-v2
    [*] --> at_base
    at_base --> assigned
    assigned --> accepted
    assigned --> at_base: refus / délai dépassé
    accepted --> at_base: reprise
    accepted --> picked_up: scans + magasinier
    picked_up --> en_route
    picked_up --> returning_to_base
    en_route --> arrived
    arrived --> unloading
    unloading --> unloaded
    unloaded --> id_verified
    id_verified --> delivered
    en_route --> delivery_failed
    arrived --> delivery_failed
    unloading --> delivery_failed
    unloaded --> delivery_failed
    id_verified --> delivery_failed
    delivery_failed --> en_route: nouvelle tentative
    delivery_failed --> returning_to_base
    returning_to_base --> at_base
    at_base --> returned_to_sender
    at_base --> cancelled
    delivered --> [*]
    returned_to_sender --> [*]
    cancelled --> [*]
```

Les transitions autorisées sont dans la table `order_status_transitions`, et le trigger `orders_enforce_status` rejette tout autre changement de `orders.status`, quel que soit l'auteur de l'écriture. La couche service ajoute les règles qui demandent du contexte (quel rôle, quel livreur, quelles conditions : tous les colis scannés, photo de preuve, encaissement confirmé) et enregistre une ligne `order_events` pour chaque transition. Voir l'[ADR 0003](adr/0003-order-state-machine-in-the-database.md).

### 4.2 Mises à jour en temps réel

```mermaid
sequenceDiagram
    participant S as Tout auteur (API, tâche, CLI)
    participant DB as PostgreSQL
    participant B as Diffuseur (internal/changes)
    participant C as Tableau de bord / app livreur
    S->>DB: COMMIT (orders, couriers, cash…)
    DB-->>B: NOTIFY oe_changes 'orders'
    B-->>C: {"type":"changed","topics":["orders"]} via /api/v1/events/ws
    C->>DB: GET des ressources du sujet (via l'API, avec ses propres permissions)
```

Des triggers publient un **sujet**, jamais de données, sur le canal `oe_changes` quand une transaction est validée. Un seul écouteur par instance d'API redistribue les sujets aux clients WebSocket autorisés à les voir, en regroupant les rafales de moins de 150 ms. Les clients relisent ensuite par l'API normale : les permissions s'appliquent une seule fois, à un seul endroit. Le polling reste comme filet de sécurité, plus lent. Voir l'[ADR 0005](adr/0005-real-time-updates-through-postgresql-notify.md).

La **carte de dispatch en direct** utilise un flux séparé (`/api/v1/dispatch/ws`) qui pousse un instantané complet (livreurs, positions, alertes, commandes en attente) au plus une fois par seconde, calculé une seule fois pour toutes les cartes ouvertes, et pas du tout quand personne ne regarde.

### 4.3 App livreur hors ligne et synchronisation

```mermaid
sequenceDiagram
    participant U as Livreur
    participant App as App (SQLite)
    participant API as API
    U->>App: « Je suis arrivé » (sans réseau)
    App->>App: file d'envoi += étape, clé d'idempotence, heure de l'appareil
    App->>App: commande affichée « · à envoyer »
    Note over App,API: le réseau revient
    App->>API: POST transition (même clé, recorded_at)
    API-->>App: 200, ou 409 si la base a modifié la commande entre-temps
    App->>API: GET /me/sync?since=curseur
    API-->>App: ressources modifiées
    App->>API: GET de ces seules ressources, mise à jour du cache
```

- **Le serveur est la source de vérité.** Le téléphone garde la dernière copie de ce que le serveur a dit (`cache`) et met en file ce que le livreur a fait sous forme d'intentions (`outbox`), envoyées dans l'ordre avec leurs clés d'idempotence et l'heure de l'appareil.
- **Synchronisation par deltas.** Des triggers remplissent `sync_log` avec les ressources modifiées pour chaque livreur ; `GET /me/sync?since=<curseur>` les renvoie, et le WebSocket signale seulement qu'il y a du nouveau.
- **Conflits.** Aujourd'hui le serveur tranche : une étape qu'il refuse est abandonnée avec les étapes suivantes de la même commande, et le livreur est invité à appeler la base. La règle retenue pour une contradiction entre une étape de terrain et une action ultérieure de la base est que le fait de terrain l'emporte s'il s'est produit en premier ; sa mise en œuvre côté serveur est prévue. Voir l'[ADR 0006](adr/0006-offline-first-courier-app.md).

### 4.4 Suivi GPS

L'app lit la position toutes les 10 s en mouvement et toutes les 25 s à l'arrêt, et envoie des lots (un lot vide sert de signal de vie). Le serveur écarte les points invraisemblables (hors du Cameroun, précision pire que 100 m, plus de 180 km/h, trop anciens ou dans le futur), stocke les autres dans `gps_positions` (partitionnée par mois, rétention configurable) et ne fait avancer `courier_live_positions` que dans le temps de l'appareil : un lot hors ligne arrivé en retard ne fait jamais reculer un marqueur. Un livreur hors ligne qui ne transporte rien n'est pas suivi.

## 5. Architecture de sécurité

| Sujet | Mécanisme |
|---|---|
| Authentification du personnel | Mots de passe argon2id ; session du tableau de bord = jeton d'accès de 15 minutes en mémoire + cookie de rafraîchissement `HttpOnly` `SameSite=Strict` limité à `/api/v1/auth/web` ; en-tête anti-CSRF exigé sur ces routes |
| Authentification des livreurs | Jeton d'accès JWT + jeton de rafraîchissement à rotation, rangé dans l'Android Keystore ; réutiliser un ancien jeton révoque toutes les sessions |
| Autorisation | Une permission par route, contrôles métier dans les services (un livreur n'agit que sur ses propres commandes) |
| Données personnelles | AES-256-GCM lié à la ligne ; index aveugles HMAC-SHA256 pour les recherches ; clés hors du serveur ([ADR 0004](adr/0004-application-level-encryption-of-personal-data.md)) |
| Liens de suivi | Jeton de 256 bits dérivé par HMAC, seule son empreinte est stockée, expiration 24 h après la clôture de la commande |
| Navigateur | CSP stricte (aucun code en ligne), `nosniff`, `Referrer-Policy`, `Permissions-Policy` ; l'origine du WebSocket doit correspondre à l'hôte |
| Abus | Limitation des tentatives de connexion par compte et par adresse ; limites de taille des requêtes ; détection du type des fichiers envoyés |
| Traçabilité | `audit_log` en ajout seul (un trigger interdit modifications et suppressions) |

Détails et procédure de signalement : [SECURITY.fr.md](../SECURITY.fr.md).

## 6. Déploiement et exploitation

- **Topologie.** Un VPS sous Docker Compose : `db`, `api`, `web`, `tiles`. Un terminateur TLS (Caddy, Traefik…) se place devant et doit transmettre l'adresse du client.
- **Migrations.** Embarquées dans le binaire et appliquées au démarrage (`MIGRATE_ON_START`) ou à la main (`ongola migrate up`).
- **Santé.** `/healthz` (processus vivant) et `/readyz` (base joignable) ; le `HEALTHCHECK` de l'image appelle `ongola healthcheck`.
- **Journaux.** JSON structuré (`log/slog`) ; les jetons de suivi sont masqués dans les journaux de requêtes.
- **Sauvegardes.** La base, le répertoire de stockage des fichiers et — à part, hors du serveur — les deux clés PII.

## 7. Hypothèses de dimensionnement et leurs limites

| Hypothèse | Valable tant que | Ce qui change au-delà |
|---|---|---|
| Une seule instance d'API | La limitation des connexions et l'instantané de dispatch sont en mémoire | Déplacer la limitation dans PostgreSQL ou Redis ; le diffuseur de changements fonctionne déjà entre instances |
| PostgreSQL garde les positions en direct | Quelques dizaines de livreurs émettant toutes les 10 à 25 s | Redis pour la dernière position ([ADR 0002](adr/0002-postgresql-as-the-only-stateful-service.md)) |
| Stockage de fichiers local | Le disque du VPS suffit | Stockage compatible S3 derrière la même interface |
| Tuiles auto-hébergées du Cameroun seul | L'activité reste au Cameroun | Reconstruire les tuiles sur une zone plus large |

## 8. Registre des décisions

| ADR | Décision |
|---|---|
| [0001](adr/0001-record-architecture-decisions.md) | Consigner les décisions d'architecture |
| [0002](adr/0002-postgresql-as-the-only-stateful-service.md) | PostgreSQL comme seul service avec état (pas de Redis) |
| [0003](adr/0003-order-state-machine-in-the-database.md) | Imposer la machine à états des commandes dans la base |
| [0004](adr/0004-application-level-encryption-of-personal-data.md) | Chiffrement applicatif des données personnelles avec index aveugles |
| [0005](adr/0005-real-time-updates-through-postgresql-notify.md) | Temps réel via `NOTIFY` de PostgreSQL, sujets uniquement |
| [0006](adr/0006-offline-first-courier-app.md) | App livreur hors ligne d'abord, avec file d'envoi et synchronisation par deltas |
| [0007](adr/0007-self-hosted-map-tiles.md) | Tuiles cartographiques du Cameroun auto-hébergées |
