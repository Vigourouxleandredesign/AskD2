# AGENTS.md — règles pour tout agent (humain ou LLM)

**Projet** : SafePlace, détection de caméras cachées depuis le réseau local.
**Phase courante** : **Phase 0, cadrage.** Documentation uniquement.

---

## Phase 0 — ce qui est autorisé / interdit

### Autorisé

- Fichiers Markdown : `docs/`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`.
- Configuration du dépôt : `.github/`, `.githooks/`, `.gitleaks.toml`, `.gitignore`, `.gitattributes`.
- Recherches sourcées dans `docs/recherche/`.

### Interdit jusqu'à la clôture de la Phase 0

- Tout code applicatif, prototype ou script de scan.
- Lancer un scan réseau « pour voir », y compris sur son propre réseau, au nom du projet.
- Committer un résultat de scan réel : adresse MAC, nom d'appareil, SSID, capture d'écran non anonymisée.
- Ajouter une dépendance ou un binaire (nmap, Npcap…) sans ADR accepté.

La Phase 0 se clôt sur une phrase explicite de Léandre : « Phase 0 close, Phase 1 ouverte ».

---

## Obligation « pourquoi » (non négociable)

Avant toute décision structurante (ADR) :

1. Formuler le **choix** en une phrase.
2. L'humain rédige ou valide explicitement : **pourquoi**, **avantage**, **inconvénient**, **alternative écartée**.
3. L'agent **challenge** : surface d'attaque, légalité, faux négatifs, KISS, anti-détournement.
4. Statut ADR → `accepted`, `rejected` ou `deferred` seulement après validation humaine. Avant : `proposed`.
5. Interdit : « on verra plus tard » pour contourner un ADR ouvert.

Si l'humain omet le pourquoi, l'avantage ou l'inconvénient, l'agent **refuse d'avancer** et redemande ces champs.

---

## Principes permanents

| Principe | Conséquence |
| --- | --- |
| Règle d'or | Jamais de verdict « vous êtes en sécurité ». La vérification lampe torche est toujours proposée |
| Observer, jamais entrer | Aucune connexion à un appareil, aucun flux ouvert, aucun mot de passe testé |
| Périmètre figé | Réseau local de la carte connectée seulement ; aucune cible saisie à la main |
| Local d'abord | Aucune donnée ne quitte l'ordinateur ; rien n'est conservé par défaut |
| KISS | Pas de complexité sans besoin démontré |
| Shift-left | Contrôles le plus tôt possible : design, puis dépôt, puis CI |
| Honnêteté | Chaque contrôle est marqué **implémenté**, **POC** ou **théorique** |
| Secrets et données réelles hors Git | Jamais de secret, de MAC réelle ou de SSID réel dans le dépôt |

---

## Règles Git

- GitHub flow : une branche courte par sujet, PR vers `main`, fusion en squash.
- Commits au format Conventional Commits, en français.
- **Aucune ligne `Co-Authored-By`** dans les commits ni les PR.
- Jamais de push direct sur `main`.
