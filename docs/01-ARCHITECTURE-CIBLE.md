# Architecture cible

**Statut** : brouillon J0 (2026-12-20), issu de la revue de stack avec Léandre du 2026-12-07 au 2026-12-20. Tout est **théorique** à ce stade.

---

## Vue d'ensemble

Cinq services dans Docker Compose. Le **serveur** est le seul point de passage entre le client, le modèle et les outils. Le modèle ne fait que produire du texte et des demandes d'outils ; c'est le serveur qui décide et exécute.

```mermaid
flowchart LR
    nav["Navigateur<br/>(non fiable)"]
    subgraph compose["Docker Compose"]
        nginx["nginx<br/>client statique + relais"]
        srv["Serveur<br/>orchestrateur FastAPI"]
        oll["Ollama<br/>Ministral 3 8B"]
        mcp["Serveur MCP Bungie<br/>outils, ressources, prompts"]
        squid["Squid<br/>proxy de sortie"]
    end
    bungie["API Bungie<br/>www.bungie.net"]

    nav -- "HTTPS 127.0.0.1:8443" --> nginx
    nginx -- "/api, /auth" --> srv
    srv -- "chat + tool calling" --> oll
    srv -- "MCP HTTP + jeton interne" --> mcp
    srv -- "échange de jetons OAuth" --> squid
    mcp -- "requêtes API" --> squid
    squid -- "liste blanche" --> bungie
    nav -. "connexion OAuth uniquement" .-> bungie
```

Le banc d'évaluation n'est pas un service : c'est un script lancé à la demande et en CI, qui appelle le serveur exactement comme le client ([ADR-009](adr/ADR-009-evals-hors-serveur.md)).

---

## Rôle de chaque service

| Service | Responsabilités | Ce qu'il ne fait pas | ADR |
| --- | --- | --- | --- |
| nginx | Sert les fichiers du client ; relaie `/api/` et `/auth/` vers le serveur ; seul port publié ; en-têtes de sécurité (CSP, `frame-ancestors`, `nosniff`, `Referrer-Policy`) ; limites de taille, de délai et de débit ; HTTPS local | Ne connaît ni l'identité, ni les règles métier | [016](adr/ADR-016-client-statique.md) |
| Client | HTML, CSS, JavaScript statiques ; chat en streaming SSE ; vue coffre et personnages | Aucun secret, aucun jeton, ne parle qu'au serveur | [016](adr/ADR-016-client-statique.md) |
| Serveur | Sessions, sécurité, orchestration, connexion OAuth Bungie, client MCP, journaux | Ne parle jamais directement à l'API Bungie, sauf pour échanger les jetons | [005](adr/ADR-005-architecture-services.md), [010](adr/ADR-010-orchestration.md) |
| Ollama | Inférence de Ministral 3 avec tool calling | Aucun accès Internet, aucun secret | [002](adr/ADR-002-runtime-ollama-docker.md), [003](adr/ADR-003-modele-ministral.md) |
| Serveur MCP | Outils en lecture seule, ressources (Manifest, icônes), prompts ; cache ; appels à l'API Bungie | Ne parle jamais au modèle, n'écrit jamais sur le compte | [006](adr/ADR-006-serveur-mcp.md) |
| Squid | Seule sortie vers Internet ; liste blanche `www.bungie.net` ; journal de chaque requête | Ne déchiffre pas le HTTPS | [008](adr/ADR-008-isolation-reseau.md) |

---

## Serveur : couches (ports et adaptateurs)

La logique centrale ne connaît ni FastAPI, ni Ollama, ni MCP : elle passe par des interfaces. Chaque adaptateur se remplace sans toucher au reste.

| Couche | Contenu |
| --- | --- |
| Entrée HTTP | `/auth/login`, `/auth/callback`, `/auth/logout`, `/api/chat` (SSE), `/api/personnages`, `/api/coffre`, `/api/icones/{id}`, `/health` ; validation Pydantic de chaque requête |
| Sécurité | Session obligatoire sur `/api/`, limite de débit par session, filtre structurel (taille, format), journaux sans secret |
| Sessions | En mémoire, derrière un port `StockageSessions` ; expiration après 30 min d'inactivité et 8 h au maximum ; révocation à la déconnexion ([ADR-014](adr/ADR-014-sessions-en-memoire.md)) |
| Orchestration | Construction du contexte, appel de sélection, exécution des outils, appel de rédaction ; 3 tours d'outils au maximum |
| Adaptateur modèle | `generer(messages, outils, options)`, implémentation Ollama ; paramètres lus dans la configuration YAML ([ADR-015](adr/ADR-015-configuration-modele.md)) |
| Adaptateur MCP | Client MCP HTTP ; liste des outils lue au démarrage ; jeton Bungie et jeton interne transmis à chaque appel |

---

## Flux d'une question dans le chat

Deux appels au modèle : un appel de **sélection** (sortie très courte) et un appel de **rédaction**. Le code calcule, le modèle reformule.

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant X as nginx
    participant S as Serveur
    participant O as Ollama
    participant M as MCP Bungie
    participant B as API Bungie
    N->>X: POST /api/chat (cookie de session)
    X->>S: relais
    S->>S: session valide, filtre structurel, contexte compacté
    S->>O: appel 1 : question + liste des outils
    O-->>S: demande d'outil get_vault(filtres)
    S->>S: arguments revalidés contre le schéma
    S->>M: get_vault + jeton Bungie + jeton interne
    M->>B: requête via Squid (si absent du cache)
    B-->>M: données brutes
    M-->>S: JSON compact, noms résolus, calculs faits
    S->>O: appel 2 : résultat de l'outil
    O-->>S: réponse rédigée (streaming)
    S-->>N: SSE, au fil de l'eau
```

La **vue coffre** suit le même chemin sans les deux appels au modèle : le serveur appelle directement l'outil MCP.

### Gestion du contexte (8K tokens)

- Le prompt système et la liste des outils ne changent jamais : Ollama garde leur calcul en mémoire entre deux appels (cache de préfixe, `keep_alive` de 30 min).
- Dans les anciens tours, on garde la question et la réponse finale, et on retire les résultats bruts des outils.
- Au-delà d'environ 6K tokens, les tours les plus anciens sont retirés, pour laisser la place à la réponse.
- Température entre 0 et 0,2, graine fixe pendant les évaluations.

---

## Flux de connexion Bungie (OAuth 2.0, code d'autorisation)

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant S as Serveur (via nginx)
    participant B as bungie.net
    N->>S: GET /auth/login
    S->>S: génère state aléatoire, rangé dans la session
    S-->>N: redirection vers la page d'autorisation Bungie (client_id, state)
    N->>B: connexion chez Bungie (mot de passe et 2FA chez Bungie)
    B-->>N: redirection vers /auth/callback?code&state
    N->>S: GET /auth/callback
    S->>S: vérifie state (anti-CSRF)
    S->>B: échange code contre jetons (secret client, via Squid)
    B-->>S: jeton d'accès 1 h, jeton de rafraîchissement 90 jours
    S->>S: jetons gardés en mémoire, côté serveur
    S-->>N: cookie de session HttpOnly, Secure, SameSite=Strict
```

L'application Bungie ne demande **que des scopes de lecture** (coffre, inventaire). Le droit de déplacer ou d'équiper des objets n'est pas demandé ([ADR-007](adr/ADR-007-oauth-bungie.md)).

---

## Réseaux

| Réseau | Membres | Sortie Internet |
| --- | --- | --- |
| `front` | nginx, serveur | Techniquement oui (limite Docker, voir ci-dessous) |
| `llm` | serveur, Ollama | Non (`internal: true`) |
| `outils` | serveur, MCP | Non |
| `sortie` | serveur, MCP, Squid | Non |
| `internet` | Squid | Oui |

Ollama et le MCP ne se voient pas. Le serveur et le MCP n'ont aucune route directe vers Internet : même un code qui ignorerait `HTTPS_PROXY` ne pourrait pas sortir.

**Limite connue** : un port publié ne fonctionne pas sur un réseau `internal`, donc nginx garde une sortie possible. Tolérée jusqu'à sa fermeture au J1, en refus par défaut ([ADR-008](adr/ADR-008-isolation-reseau.md)).

Le téléchargement du modèle passe par une étape ponctuelle (profil Compose dédié). Ollama tourne ensuite sans sortie.

---

## Moindre privilège par élément

| Élément | Peut joindre | Détient | Ne peut pas |
| --- | --- | --- | --- |
| Navigateur | nginx ; bungie.net pour la connexion | Cookie de session `HttpOnly` | Lire un jeton ou une clé |
| nginx | Serveur | Certificat local | Joindre MCP, Ollama |
| Serveur | Ollama, MCP, Squid | Secret client OAuth, clé de signature des cookies, jetons en mémoire, jeton interne MCP | Joindre Internet sans Squid |
| Modèle | Rien | Ses poids | Voir un jeton, choisir une URL, lancer une commande |
| Ollama | Rien | Le modèle | Sortir sur Internet |
| Serveur MCP | Squid | Clé API Bungie, jeton interne, cache | Écrire sur le compte, stocker le jeton Bungie |
| Squid | `www.bungie.net` | Sa liste blanche | Joindre un autre domaine |
| Conteneurs | Selon ci-dessus | Le minimum | Tourner en root, gagner des droits (`cap_drop: ALL`, `no-new-privileges`) |

---

## Secrets

| Secret | Détenu par |
| --- | --- |
| Clé API Bungie | MCP |
| Secret client OAuth | Serveur |
| Clé de signature du cookie de session | Serveur |
| Jeton interne MCP | Serveur, MCP |
| Certificat local et clé privée | nginx |

Secrets Compose : un fichier par secret dans `secrets/` (ignoré par git), monté dans `/run/secrets/` du seul service concerné. Le `.env` ne porte que de la configuration non sensible ([ADR-013](adr/ADR-013-secrets-compose.md)).

---

## Correspondance avec le cours *Building with the API*

| Module | Où dans le projet |
| --- | --- |
| 1. Accès à l'API | Adaptateur modèle, streaming SSE, paramètres |
| 2. Évaluation de prompts | Banc d'évaluation séparé |
| 3. Prompt engineering | Prompts système versionnés, gabarits MCP |
| 4. Tool use | Boucle du serveur, outils MCP |
| 5. RAG | Index du Manifest (après J5) |
| 6. Fonctionnalités | Cache de préfixe d'Ollama |
| 7. MCP | Serveur MCP avec outils, ressources, prompts |
| 9. Workflows | Routage par l'appel avec outils |
