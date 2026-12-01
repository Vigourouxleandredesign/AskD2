# SafePlace

Détecter depuis le Wi-Fi les caméras cachées d'un logement (Airbnb, hôtel), pour des personnes sans connaissances techniques : se connecter au Wi-Fi, lancer l'application, lire le résultat.

> **Statut : Phase 0, cadrage.** Ce dépôt ne contient aucun code. Les décisions structurantes sont écrites en ADR avant toute ligne de code.

## Pourquoi

Une caméra cachée dans une chambre ou une salle de bain est une atteinte grave à la vie privée. Un technicien sait la chercher depuis le réseau : lister les appareils, repérer les fabricants et les ports des caméras, regarder les Wi-Fi alentour, puis vérifier physiquement. SafePlace veut rendre ce parcours accessible à tout le monde.

## Ce que SafePlace ne promet pas

SafePlace ne pourra jamais **prouver** qu'il n'y a pas de caméra. Une caméra en 4G, sur carte SD ou sur un autre réseau reste invisible depuis le Wi-Fi. L'application n'affichera donc jamais « vous êtes en sécurité », et elle propose toujours une vérification physique à la lampe torche.

## Ce que SafePlace refuse de faire

- Scanner autre chose que le réseau local auquel l'appareil est connecté.
- Se connecter à une caméra, ouvrir un flux vidéo ou tester un mot de passe.
- Envoyer quoi que ce soit hors de l'ordinateur de l'utilisateur.

## Organisation du dépôt

| Chemin | Contenu |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Règles pour toute personne ou tout agent LLM qui travaille sur le dépôt |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | GitHub flow, format des commits, crochet `pre-commit` |
| [`SECURITY.md`](SECURITY.md) | Signaler une faille |
| [`docs/JOURNAL.md`](docs/JOURNAL.md) | Journal des décisions et index des ADR |
| [`docs/adr/`](docs/adr/) | Décisions d'architecture (ADR) |
| [`docs/recherche/`](docs/recherche/) | Notes de recherche sourcées |
| [`docs/fiches/`](docs/fiches/) | Fiches pédagogiques (réseau, sécurité, méthode) |

## Licence

Pas encore choisie : elle dépend de l'outil de détection retenu (ADR à venir). En attendant, tous droits réservés.
