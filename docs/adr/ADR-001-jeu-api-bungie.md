# ADR-001 — Jeu et source de données : Destiny 2 et l'API Bungie

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Il faut une application de stats de jeu réelle, que Léandre connaît assez pour repérer d'un coup d'œil les erreurs du chatbot. Deux candidats : Destiny 2 (API Bungie) et League of Legends (API Riot). La clé de développement Riot expire toutes les 24 h ; la clé Bungie n'expire pas et le Manifest fournit les définitions de tous les objets.

## Décision

Destiny 2, via l'API officielle Bungie. Données publiques avec la clé API, coffre et inventaire complets avec OAuth en lecture seule.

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

- 2026-12-08 : validé par Léandre (« pour l'API Bungie on valide »).

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Les scopes OAuth en lecture seule bornent ce que l'application peut faire, quoi qu'il arrive en amont. |
| KISS | Une seule API, une clé stable : pas de renouvellement quotidien comme chez Riot. |
| Surface d'attaque | Un seul domaine externe, `www.bungie.net`, ce qui rend la liste blanche du proxy triviale. |
| Valeur orale | Données réelles et vérifiables : chaque erreur du modèle se voit. |
| Anti-contournement | Aucun scraping ni API non officielle. |

## Conséquences

Quota Bungie non publié : cache obligatoire (ADR-006). Le Manifest occupe un volume.
