# Politique de sécurité

[English](SECURITY.md) · Français · [Deutsch](SECURITY.de.md)

> [!NOTE]
> Traduction de [SECURITY.md](SECURITY.md). En cas de différence, la version anglaise fait foi.

Ongola Express détient des données personnelles (numéros et scans de carte nationale d'identité, numéros de téléphone, adresses, positions en direct des livreurs) et manipule de l'argent liquide. Les problèmes de sécurité sont traités en priorité absolue.

## Versions prises en charge

| Version | Prise en charge |
|---|---|
| `main` et la dernière version publiée | Oui |
| Versions plus anciennes | Non : passez à la dernière version |

## Signaler une vulnérabilité

**N'ouvrez ni issue ni pull request pour une vulnérabilité**, et n'en parlez pas dans un canal partagé.

1. Ouvrez un signalement privé : onglet **Security** de ce dépôt → **Report a vulnerability**.
2. Décrivez le problème, le composant et la version ou le commit concernés, les étapes pour le reproduire et l'impact attendu.
3. N'accédez pas à des données qui ne sont pas les vôtres, ne les modifiez pas et ne les conservez pas ; ne testez pas sur le serveur de production sans autorisation écrite.

Vous recevrez un accusé de réception sous **3 jours ouvrés** et une évaluation sous **10 jours ouvrés**. Le correctif d'un problème confirmé est publié dès qu'il est prêt, et la personne qui l'a signalé est prévenue avant que les détails soient diffusés.

## La sécurité en bref

- **Mots de passe :** argon2id, comparaison à temps constant, limitation des connexions par compte et par adresse cliente.
- **Sessions :** jetons d'accès JWT de 15 minutes ; jetons de rafraîchissement à usage unique et à rotation, stockés hachés ; réutiliser un ancien jeton révoque toutes les sessions de l'utilisateur. Les jetons de rafraîchissement du tableau de bord sont dans un cookie `HttpOnly`, `Secure`, `SameSite=Strict` ; un en-tête dédié bloque les requêtes intersites.
- **Autorisation :** une permission par route, plus des contrôles d'appartenance dans les services.
- **Données personnelles :** AES-256-GCM lié à la ligne ; index aveugles HMAC-SHA256 pour les recherches ; chaque consultation d'un scan est auditée.
- **Liens de suivi :** jetons de 256 bits, stockés hachés, expirant 24 h après la clôture de la commande ; no-store, no-referrer, no-index.
- **Navigateur :** Content Security Policy stricte sans code en ligne, `nosniff`, `Referrer-Policy`, `Permissions-Policy` ; origine des WebSocket vérifiée.
- **Envois de fichiers :** taille limitée, type détecté d'après le contenu, clés générées par le serveur.
- **Traçabilité :** journal d'audit en ajout seul, imposé par un trigger de la base.
- **Conteneurs :** distroless, sans root, sans shell.

Plus de contexte dans l'[architecture](docs/architecture.fr.md#5-architecture-de-sécurité).
