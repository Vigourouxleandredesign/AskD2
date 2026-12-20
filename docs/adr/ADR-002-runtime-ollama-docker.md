# ADR-002 — Runtime d'inférence : Ollama dans Docker

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Il faut servir un petit modèle localement, avec tool calling, de façon reproductible. Candidats : Ollama (image officielle, API compatible OpenAI) et LM Studio (application de bureau). Ollama peut aussi être installé directement sous Windows.

## Décision

Ollama dans un conteneur Docker, sur le réseau `llm` partagé avec le seul serveur, sans port publié ni sortie Internet. Un seul modèle chargé, une requête à la fois, `keep_alive` de 30 min. L'absence d'authentification d'Ollama est un risque accepté et documenté.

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

- 2026-12-08 : Ollama validé.
- 2026-12-20 : Docker plutôt que natif, pour « travailler avec du Linux » et « encore plus compartimenter et gérer ce qui entre et sort ».
- 2026-12-20 : absence d'authentification acceptée : « un serveur compromis est une défaite » ; l'objectif est de mettre en place une première fois, pas de faire parfait.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Sans route vers Internet, Ollama ne peut rien envoyer dehors, quel que soit le comportement du modèle. |
| KISS | Une image officielle, pas de relais d'authentification en plus. |
| Surface d'attaque | Installé sous Windows, Ollama écouterait sur un port de l'hôte avec tout l'accès réseau de la machine. |
| Valeur orale | « J'isole et je vérifie » plutôt que « je fais confiance à l'éditeur ». |
| Anti-contournement | Pas de port publié : aucun autre programme de l'hôte ne peut l'appeler. |

## Conséquences

Image de 6 à 8 Go une fois décompressée. GPU NVIDIA par WSL2, pilote Windows à jour requis. Téléchargement du modèle dans une étape séparée.
