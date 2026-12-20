# ADR-005 — Architecture en services, serveur pivot

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Léandre a proposé : client → serveur → serveur MCP → Ollama, et serveur → API Bungie. Ollama ne parle pas MCP : le serveur MCP ne peut pas se placer entre le serveur et le modèle.

## Décision

Cinq services : nginx (client statique et relais), serveur (orchestrateur), Ollama, serveur MCP Bungie, Squid. Le serveur est le seul point de passage. Organisation interne du serveur en ports et adaptateurs.

## Pourquoi

_À rédiger par Léandre._

## Avantage

_À rédiger par Léandre._

## Inconvénient

_À rédiger par Léandre._

## Alternative écartée

_À rédiger par Léandre._

## Notes de discussion

Matière brute pour les quatre champs ci-dessus, à reformuler.

- 2026-12-08 : proposition initiale de Léandre, ajustée sur la place du MCP.
- 2026-12-08 : « une séparation avec une frontière de confiance entre le front et le back est le minimum pour un projet niveau pro ».

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Le modèle ne joint rien : tout appel d'outil est exécuté par le serveur. |
| KISS | Cache et Manifest sont des fichiers dans le MCP, pas des services. |
| Surface d'attaque | Un seul port publié (nginx). |
| Valeur orale | Le MCP pourrait servir un autre client (Claude Desktop, un IDE) sans changement. |
| Anti-contournement | Aucun chemin du navigateur vers Ollama ou le MCP. |

## Conséquences

Cinq conteneurs à maintenir. Le serveur concentre le risque : c'est lui qu'on protège d'abord.
