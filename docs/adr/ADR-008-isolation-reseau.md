# ADR-008 — Isolation réseau et proxy de sortie

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Un modèle local peut, via ses outils, tenter de joindre l'extérieur. La parade doit être capacitaire, pas déclarative.

## Décision

Cinq réseaux Docker (`front`, `llm`, `outils`, `sortie` internes ; `internet` pour le proxy seul). Squid comme seule sortie, liste blanche `www.bungie.net`, journal de chaque requête, sans déchiffrement HTTPS. Téléchargement du modèle par un profil ponctuel. Sortie de nginx tolérée jusqu'à sa fermeture au J1, en refus par défaut. Test automatique qui prouve les blocages.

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

- 2026-12-20 : Squid choisi, Léandre veut se former dessus.
- 2026-12-20 : sortie de nginx « uniquement jusqu'à ce qu'on la paramètre, puis dès que possible on ferme tout (deny by default) ».

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Pas de route = pas de sortie, même si le code ignore le proxy. |
| KISS | Un seul domaine autorisé. |
| Surface d'attaque | Ollama et le MCP ne se voient pas. |
| Valeur orale | Défense en profondeur démontrable par un test. |
| Anti-contournement | Le proxy est la seule porte, et elle est journalisée. |

## Conséquences

Méthode de fermeture de la sortie de nginx sous Docker Desktop à établir au J1. Granularité par domaine seulement (M19).
