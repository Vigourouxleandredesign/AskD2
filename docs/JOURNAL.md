# Journal des décisions

**Dernière mise à jour** : 2026-12-20  
**Phase** : J0, architecture. Aucun code.

---

## Intention figée

| Élément | Choix |
| --- | --- |
| Problématique | Assistant local qui répond juste sur des données réelles, sans exposer de secret ni laisser le modèle agir hors de ce qui est autorisé |
| Données | Destiny 2, API Bungie, lecture seule |
| Modèle | Ministral 3 8B via Ollama, dans Docker |
| Architecture | nginx, serveur pivot, Ollama, serveur MCP Bungie, Squid |
| Principes | KISS ; serveur = vérité ; moindre privilège et refus par défaut ; barrière capacitaire > texte ; le modèle rédige, le code calcule ; défense en profondeur |

---

## Index ADR

| ADR | Titre | Statut | Fichier |
| --- | --- | --- | --- |
| 001 | Jeu et source de données : Destiny 2 et l'API Bungie | `proposed` | [ADR-001](adr/ADR-001-jeu-api-bungie.md) |
| 002 | Runtime d'inférence : Ollama dans Docker | `proposed` | [ADR-002](adr/ADR-002-runtime-ollama-docker.md) |
| 003 | Modèle : Ministral 3 8B | `proposed` | [ADR-003](adr/ADR-003-modele-ministral.md) |
| 004 | Hébergement : Docker Compose sur Windows avec WSL2 | `proposed` | [ADR-004](adr/ADR-004-hebergement-docker-compose.md) |
| 005 | Architecture en services, serveur pivot | `proposed` | [ADR-005](adr/ADR-005-architecture-services.md) |
| 006 | Serveur MCP Bungie | `proposed` | [ADR-006](adr/ADR-006-serveur-mcp.md) |
| 007 | Connexion OAuth Bungie | `proposed` | [ADR-007](adr/ADR-007-oauth-bungie.md) |
| 008 | Isolation réseau et proxy de sortie | `proposed` | [ADR-008](adr/ADR-008-isolation-reseau.md) |
| 009 | Évaluations hors du serveur | `proposed` | [ADR-009](adr/ADR-009-evals-hors-serveur.md) |
| 010 | Orchestration : routage par l'appel avec outils | `proposed` | [ADR-010](adr/ADR-010-orchestration.md) |
| 011 | Langage et outillage | `proposed` | [ADR-011](adr/ADR-011-langage-outillage.md) |
| 012 | CI et chaîne d'approvisionnement | `proposed` | [ADR-012](adr/ADR-012-ci-chaine-approvisionnement.md) |
| 013 | Secrets : secrets Compose par service | `proposed` | [ADR-013](adr/ADR-013-secrets-compose.md) |
| 014 | Sessions en mémoire | `proposed` | [ADR-014](adr/ADR-014-sessions-en-memoire.md) |
| 015 | Configuration du modèle dans le serveur | `proposed` | [ADR-015](adr/ADR-015-configuration-modele.md) |
| 016 | Client statique servi par nginx | `proposed` | [ADR-016](adr/ADR-016-client-statique.md) |

Tous les ADR sont `proposed` : les champs pourquoi, avantage, inconvénient et alternative écartée restent à rédiger par Léandre.

---

## Chronologie

| Date | Événement |
| --- | --- |
| 2026-12-07 | Abandon de SafePlace ; cadrage du nouveau projet (chatbot local sur stats de jeu) |
| 2026-12-08 | Destiny 2, Ollama, Docker et Mistral validés ; architecture serveur pivot proposée par Léandre et ajustée (Ollama ne parle pas MCP) |
| 2026-12-08 | Règle : architecture propre avant tout code ; installation, paramétrage et sécurité en priorité |
| 2026-12-08 | Projet déplacé sur un autre PC (place disque) ; NVIDIA 8 Go |
| 2026-12-08 | Client validé : interface seule, même origine, SSE ; OAuth côté serveur |
| 2026-12-09 | Routage par l'appel avec outils ; filtre et sécurité en moindre privilège |
| 2026-12-09 | Contexte compacté, deux appels au modèle par question ; sessions en mémoire avec révocation |
| 2026-12-20 | MCP : isolement réseau + jeton interne ; outils V1 |
| 2026-12-20 | Ollama dans Docker ; paramètres en YAML ; absence d'authentification Ollama acceptée |
| 2026-12-20 | Réseaux, Squid, secrets Compose ; sortie nginx tolérée jusqu'au J1 |
| 2026-12-20 | Dépôt AskD2 créé ; PR du livrable J0 |

---

## Points ouverts

- [ ] ADR-003 : Qwen3 8B comme référence dans le banc d'évaluation, oui ou non
- [ ] ADR-007 : confirmer l'option A (jeton géré par le serveur)
- [ ] ADR-007 : vérifier si Bungie exige une URL de retour en HTTPS
- [ ] ADR-008 : méthode de fermeture de la sortie de nginx sous Docker Desktop (J1)
- [ ] Rédiger les quatre champs de chaque ADR
