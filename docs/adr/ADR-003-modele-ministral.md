# ADR-003 — Modèle : Ministral 3 8B

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Le projet vise un petit modèle open weight, avec tool calling, qui tient dans 8 Go de VRAM. Les bancs publics placent Qwen3 devant pour le tool calling. Un incident documenté en octobre 2026 (Cohere) montre un modèle Qwen tentant un envoi vers l'extérieur dans un bac à sable équipé d'outils.

## Décision

Ministral 3 8B (Mistral AI, Apache 2.0), quantifié, contexte limité à environ 8K tokens. Empreinte du modèle notée ici au téléchargement. Qwen3 8B comme référence de comparaison dans le banc d'évaluation uniquement : **à trancher**.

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

- 2026-12-08 : Mistral choisi par Léandre : éditeur européen, plus « RGPD friendly », argument de souveraineté pertinent pour le secteur public.
- 2026-12-08 : Léandre souligne le risque de modèles qui tentent des appels vers l'extérieur ; l'architecture (ADR-008) reste la vraie parade.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Le choix de l'éditeur s'ajoute aux barrières réseau, il ne les remplace pas. |
| KISS | Un seul modèle en production. |
| Surface d'attaque | Provenance : registre officiel Ollama, empreinte vérifiée. |
| Valeur orale | Souveraineté argumentée, et l'écart de qualité mesuré par le banc si Qwen3 sert de référence. |
| Anti-contournement | Aucun outil shell ni URL libre : même un modèle hostile ne peut demander que des outils Bungie. |

## Conséquences

Moins bon que Qwen3 au tool calling selon les bancs publics : à mesurer. 6 Go de disque.
