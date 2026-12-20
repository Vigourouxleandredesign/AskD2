# ADR-015 — Configuration du modèle dans le serveur

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Température, graine, taille de contexte et prompts doivent varier pour les évaluations sans reconstruire le modèle.

## Décision

Un fichier YAML versionné dans le serveur porte température (0 à 0,2), graine, `top_p` et la version du prompt système. Le serveur les envoie à chaque appel. Le Modelfile ne fixe que le modèle de base et la taille de contexte. Les prompts sont des fichiers versionnés, modifiés par PR.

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

- 2026-12-20 : validé : « flexible et permet de faire des tests pour améliorer le rendu ».

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Sans objet. |
| KISS | Une seule source de vérité. |
| Surface d'attaque | Sans objet. |
| Valeur orale | Prompts et paramètres traités comme du code. |
| Anti-contournement | Sans objet. |

## Conséquences

Chaque changement de configuration passe par le banc d'évaluation.
