# AskD2

Assistant conversationnel local qui répond aux questions sur un compte Destiny 2, en interrogeant l'API Bungie via un serveur MCP, avec un petit modèle open weight (Ministral 3) servi par Ollama. Tout tourne sur une seule machine, dans Docker.

**Statut** : J0, architecture. Ce dépôt ne contient encore aucun code : chaque choix est d'abord écrit et justifié dans un ADR.

## Pourquoi ce projet

Projet de montée en compétence en architecture et en DevOps, adossé au cours *Building with the API* de l'Anthropic Academy, mais appliqué à un modèle local plutôt qu'à une API distante. Il couvre le tool use, MCP, la gestion du contexte, le paramétrage du modèle, l'évaluation des prompts, la segmentation réseau et la gestion des secrets.

## Lire le projet en 5 minutes

| Document | Contenu |
| --- | --- |
| [Problématique](docs/00-PROBLEMATIQUE.md) | Ce que le projet résout, ce qu'il ne fait pas |
| [Architecture cible](docs/01-ARCHITECTURE-CIBLE.md) | Services, réseaux, flux, schémas |
| [Modèle de menaces](docs/02-MODELE-DE-MENACES.md) | Risques identifiés, parades, risques acceptés |
| [Journal](docs/JOURNAL.md) | Décisions datées et index des ADR |
| [ADR](docs/adr/) | Une décision par fichier : pourquoi, avantage, inconvénient, alternative écartée |
| [AGENTS.md](AGENTS.md) | Règles de travail pour tout contributeur, humain ou LLM |

## Jalons

| Jalon | Contenu | Critère de sortie |
| --- | --- | --- |
| J0 | Architecture, menaces, ADR, aucun code | Architecture validée, ADR acceptés |
| J1 | Installation et sécurité | La stack démarre et passe la checklist réseau |
| J2 | Paramétrage du modèle | Réglages de base justifiés |
| J3 | Serveur MCP Bungie | Le coffre complet est lu par un outil |
| J4 | Serveur et tool use | Une question simple renvoie la bonne statistique |
| J5 | Évaluations et client web | Score de référence et démo de bout en bout |

Chaque élément est marqué **implémenté**, **POC** ou **théorique**.

## Mentions

Destiny 2 et les contenus servis par l'API Bungie (icônes, définitions) appartiennent à Bungie. Aucun de ces contenus n'est stocké dans ce dépôt : ils sont récupérés à l'exécution.
