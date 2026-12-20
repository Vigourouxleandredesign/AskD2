# ADR-010 — Orchestration : routage par l'appel avec outils

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Le modèle est petit et lent. Une étape de routage séparée doublerait le temps de réponse.

## Décision

Boucle écrite à la main, sans framework. L'appel avec outils sert de routeur (outil, réponse ou refus), précédé d'un filtre structurel (taille, format, débit). Deux appels pour une question libre : sélection puis rédaction. Zéro appel pour l'interface. Le code calcule, le modèle rédige. 3 tours d'outils au maximum. Contexte compacté : résultats d'outils retirés des anciens tours, budget d'environ 6K tokens.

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

- 2026-12-09 : validé : « c'est la base du fonctionnement avec et sans le modèle » ; la vérité reste celle du serveur.
- 2026-12-08 : principe de Léandre : ne passer par le modèle que pour générer du texte, pas pour du calcul ni de la donnée pure.
- 2026-12-09 : filtre et sécurité en moindre privilège, comme pour la soutenance.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Un filtre de mots est une barrière de texte : il ne fait que des contrôles structurels. |
| KISS | Pas de LangChain : chaque étape est lisible. |
| Surface d'attaque | Arguments revalidés contre le schéma avant tout appel. |
| Valeur orale | Modules 4 et 9 du cours, expliqués étape par étape. |
| Anti-contournement | Le modèle ne peut rien déclencher qui ne soit déclaré. |

## Conséquences

Le banc d'évaluation dira si le modèle choisit assez bien ses outils.
