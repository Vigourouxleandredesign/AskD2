# ADR-016 — Client statique servi par nginx

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Le client ne sert que d'interface : chat et affichage du coffre. Options : client statique, Streamlit, framework JavaScript.

## Décision

HTML, CSS et JavaScript statiques, servis par nginx, qui relaie `/api/` et `/auth/` vers le serveur (même origine, pas de CORS). Chat en streaming SSE. Icônes servies par le serveur via le MCP (CSP `img-src 'self'`). Vue coffre sans appel au modèle. Aucun contenu Bungie dans le dépôt.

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

- 2026-12-08 : validé : « le client n'échange qu'avec le serveur », SSE vu en formation, application propre plutôt que soignée.
- 2026-12-08 : doute levé sur « statique » : le code est statique, les données sont dynamiques.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Le navigateur n'a aucune route vers Bungie hors connexion. |
| KISS | Pas de Node.js ni de framework. |
| Surface d'attaque | CSP stricte, cookie `HttpOnly`. |
| Valeur orale | Séparation front et back classique. |
| Anti-contournement | nginx ne relaie que deux préfixes. |

## Conséquences

nginx rétrécit la porte, le serveur décide : nginx n'est pas la frontière de confiance.
