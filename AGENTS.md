# AGENTS.md — règles pour tout agent (humain ou LLM)

**Projet** : AskD2, assistant local sur les données Destiny 2.
**Phase courante** : **J0, architecture**. Aucun code tant que l'architecture et les ADR ne sont pas validés par Léandre.

---

## J0 — ce qui est autorisé / interdit

### Autorisé maintenant

- Fichiers Markdown dans `docs/`, `README.md`, `AGENTS.md`
- Outillage du dépôt sans code métier : `.gitignore`, gitleaks, pre-commit, gate CI, rulesets

### Interdit jusqu'à la clôture du J0 dans `docs/JOURNAL.md`

- `compose.yaml`, Dockerfile, code Python, Modelfile
- Création de l'application sur le portail Bungie, téléchargement de modèle
- Tout secret dans Git, même factice s'il ressemble à un vrai

---

## Obligation « pourquoi » (non négociable)

Avant toute décision structurante (ADR) ou changement d'architecture :

1. Formuler le **choix** en une phrase.
2. L'humain rédige (ou valide explicitement) : **pourquoi**, **avantage**, **inconvénient**, **alternative écartée**.
3. L'agent **challenge** : barrière capacitaire vs texte, KISS, surface d'attaque, valeur pour l'oral, anti-contournement.
4. Statut ADR → `accepted` | `rejected` | `deferred` seulement après validation humaine.
5. Interdit : coder, configurer, ou « on verra plus tard » pour contourner un ADR ouvert.

Si l'humain omet le pourquoi / avantage / inconvénient, l'agent **refuse d'avancer** et redemande ces champs.

---

## Principes permanents

| Principe | Conséquence |
| --- | --- |
| KISS | Pas de complexité sans besoin démontré ; « mettre en place une première fois, pas faire parfait » |
| Serveur = source de vérité | Le modèle ne déclenche que ce que le serveur a déclaré ; le serveur exécute |
| Moindre privilège, refus par défaut | Chaque service ne joint, ne détient et ne peut que le strict nécessaire |
| Barrière capacitaire > barrière de texte | Un prompt ou un filtre de mots se contourne ; un réseau sans route ou un scope OAuth absent, non |
| Le modèle rédige, le code calcule | Données pures, calculs et affichages ne passent pas par le modèle |
| Défense en profondeur | Deux barrières indépendantes valent mieux qu'une |
| Shift-left | Contrôles le plus tôt possible : pre-commit, CI |
| Honnêteté orale | **implémenté / POC / théorique** |
| Secrets hors Git | Jamais de clé, secret ou jeton dans le dépôt |

---

## Git

- GitHub flow : branche courte, PR, squash dans `main`.
- Commits au format Conventional Commits (`docs:`, `feat:`, `chore:`, `fix:`).
- Aucune ligne `Co-Authored-By`.
- Une étiquette SemVer à chaque jalon clos (`v0.1.0` au J1).

---

## Index livrables

| Fichier | Rôle |
| --- | --- |
| [`docs/JOURNAL.md`](docs/JOURNAL.md) | Décisions datées, index des ADR |
| [`docs/00-PROBLEMATIQUE.md`](docs/00-PROBLEMATIQUE.md) | Problème, périmètre, hors périmètre |
| [`docs/01-ARCHITECTURE-CIBLE.md`](docs/01-ARCHITECTURE-CIBLE.md) | Services, réseaux, flux |
| [`docs/02-MODELE-DE-MENACES.md`](docs/02-MODELE-DE-MENACES.md) | STRIDE, parades, risques acceptés |
| [`docs/adr/`](docs/adr/) | ADR-001… |
| [`docs/fiches/`](docs/fiches/) | Fiches de montée en compétence |
| [`docs/recherche/`](docs/recherche/) | Sources lues avant de décider |
