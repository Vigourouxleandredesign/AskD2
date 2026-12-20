# ADR-012 — CI et chaîne d'approvisionnement

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Ce qui tourne doit être ce qu'on croit. La soutenance a posé un gate CI épinglé.

## Décision

GitHub flow, `main` protégée (PR, squash, contrôles requis). Gate CI : gitleaks sur tout l'historique, lint Markdown, puis lint Python, tests et scan d'images au fil des jalons. Actions épinglées par empreinte, jeton en lecture seule. Images épinglées par digest. Dependabot pour les actions, images et dépendances.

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

- Repris de la soutenance (ADR-009 de la soutenance).

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Un jeton CI en lecture seule ne peut rien pousser. |
| KISS | Paliers ajoutés au fil des jalons. |
| Surface d'attaque | Épinglage contre les étiquettes déplacées. |
| Valeur orale | Sécurité de la chaîne d'approvisionnement. |
| Anti-contournement | Contrôles requis avant fusion. |

## Conséquences

Les rulesets ne s'appliquent qu'une fois le dépôt public (offre gratuite).
