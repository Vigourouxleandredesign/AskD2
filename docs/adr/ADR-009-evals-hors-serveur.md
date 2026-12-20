# ADR-009 — Évaluations hors du serveur

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Léandre plaçait les évaluations dans le serveur. Ce sont des tests de développement et de CI, pas du code qui sert les requêtes.

## Décision

Banc d'évaluation séparé : cas versionnés, fixtures de l'API Bungie pour rejouer sans réseau, notation par code et, si besoin, par un modèle juge. Il appelle le serveur comme le client. Une baisse de score bloque une PR qui modifie un prompt.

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

- 2026-12-08 : séparation proposée, à valider.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Sans objet. |
| KISS | Le code de production reste simple. |
| Surface d'attaque | Aucune route d'évaluation exposée en production. |
| Valeur orale | Prompts testés comme du code, module 2 du cours. |
| Anti-contournement | Le banc teste exactement ce que voit le client. |

## Conséquences

Juge 14B et référence Qwen3 coûtent du disque : à décider plus tard.
