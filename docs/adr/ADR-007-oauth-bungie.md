# ADR-007 — Connexion OAuth Bungie

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Le coffre et l'inventaire complets exigent OAuth. Les jetons doivent rester hors du navigateur. Deux options pour le jeton : géré par le serveur (A) ou par le MCP (B).

## Décision

Flux « code d'autorisation », client confidentiel, mené par le serveur (option A) : `state` anti-CSRF, échange du code avec le secret client, jetons gardés en mémoire côté serveur, rafraîchissement automatique. Scopes en lecture seule. URL de retour en HTTPS si Bungie l'exige (certificat local).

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

- 2026-12-08 : Léandre : « c'est au serveur de choisir ce qui sort et qui rentre de l'API Bungie, les clés, les secrets ».
- 2026-12-08 : flux et rôle du `state` expliqués et validés.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Scope lecture seule : un jeton volé ne permet pas d'écrire. |
| KISS | Toute la sécurité au même endroit (option A). |
| Surface d'attaque | Le mot de passe Bungie n'est jamais vu par l'application. |
| Valeur orale | Flux OAuth standard, CSRF de connexion expliqué. |
| Anti-contournement | Aucun jeton côté client. |

## Conséquences

L'option A est à confirmer explicitement. Révocation possible depuis le compte bungie.net.
