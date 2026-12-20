# ADR-006 — Serveur MCP Bungie

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Les données Bungie doivent être servies au modèle et à l'interface par une seule porte, en lecture seule. Le cours couvre les trois primitives MCP.

## Décision

Serveur MCP en Python (SDK officiel), transport HTTP sur le réseau `outils`. Outils V1 : `get_characters`, `get_equipped_loadout`, `get_vault`, `get_item_details`, `get_activity_stats`, `compare_weapons`, `search_definitions`, chacun renvoyant un JSON compact avec noms résolus et calculs faits. Ressources : définitions du Manifest et icônes. Prompts : gabarits proposés par le client. Appels acceptés seulement depuis le réseau `outils` **et** avec le jeton interne. Détient la seule clé API ; reçoit le jeton Bungie à chaque appel sans le stocker. Manifest en français dans un volume ; cache des réponses en mémoire avec durée de vie.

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

- 2026-12-20 : isolement réseau + jeton interne validé : « deux barrières valent mieux qu'une ».
- 2026-12-20 : liste d'outils V1 validée, modifiable si besoin réel.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Aucun outil d'écriture n'existe ; les scopes OAuth n'en permettraient pas. |
| KISS | Le cache est un dictionnaire en mémoire ; seul le Manifest touche le disque. |
| Surface d'attaque | Secrets répartis : compromettre le MCP ne donne pas le secret OAuth. |
| Valeur orale | Les trois primitives du module 7, utilisées pour de vrai. |
| Anti-contournement | Le jeton interne bloque un appel depuis un autre conteneur mal placé sur le réseau. |

## Conséquences

Gestion des erreurs Bungie (maintenance, limitation) dans le MCP. Mise à jour du Manifest à chaque nouvelle version.
