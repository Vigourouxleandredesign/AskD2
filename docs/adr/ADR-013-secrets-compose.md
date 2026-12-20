# ADR-013 — Secrets : secrets Compose par service

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Les secrets ne doivent jamais être commités, ni exposés pendant l'exécution. Un `.env` et un fichier de secret sont tous deux en clair sur le disque.

## Décision

Un fichier par secret dans `secrets/` (ignoré par git), déclaré par service et monté dans `/run/secrets/`. Le `.env` ne porte que la configuration non sensible. Rotation de la clé Bungie sans coupure (deux clés actives possibles).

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

- 2026-12-20 : validé après explication : ce qui change, c'est la portée et la visibilité à l'exécution, pas le chiffrement au repos.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Un service ne reçoit que ses secrets. |
| KISS | Mécanisme natif de Compose. |
| Surface d'attaque | Absents de `docker inspect`, de l'environnement des processus enfants et de `docker compose config`. |
| Valeur orale | Savoir dire ce que ça règle et ce que ça ne règle pas. |
| Anti-contournement | gitleaks en pre-commit et en CI. |

## Conséquences

Chiffrement au repos hors périmètre (M18) : SOPS ou Vault en évolution.
