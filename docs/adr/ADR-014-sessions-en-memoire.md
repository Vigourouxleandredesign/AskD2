# ADR-014 — Sessions en mémoire

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Un seul utilisateur, en local. Options : SQLite persistant ou mémoire du processus serveur.

## Décision

Sessions en mémoire, derrière un port `StockageSessions`. Expiration après 30 min d'inactivité, 8 h au maximum. Révocation à la déconnexion ; un redémarrage du serveur révoque tout.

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

- 2026-12-09 : validé : suffisant ici ; moins proche d'un cas entreprise, compromis à documenter.
- 2026-12-09 : Léandre propose la révocation pour réduire l'impact, et cite le TOTP comme piste d'évolution (MFA portée par le fournisseur d'identité).

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Aucun jeton de 90 jours écrit sur disque. |
| KISS | Un dictionnaire, pas de schéma. |
| Surface d'attaque | Rien à voler sur le disque. |
| Valeur orale | Le port montre pourquoi on découpe : passer à SQLite ne touche qu'un adaptateur. |
| Anti-contournement | Sans objet. |

## Conséquences

Reconnexion après chaque redémarrage du serveur.
