# Problématique et périmètre

**Statut** : brouillon J0 (2026-12-20), à valider par Léandre.

---

## Problématique

> Comment mettre en place, de bout en bout et sur une seule machine, un assistant conversationnel fondé sur un petit modèle local, capable de répondre juste à partir de données réelles, sans exposer de secret ni laisser le modèle agir hors de ce que le système autorise ?

---

## Contexte

| Élément | Détail |
| --- | --- |
| Origine | Formation Anthropic Academy, cours *Building with the API* |
| Écart volontaire | Modèle open weight local (Ministral 3 via Ollama) au lieu d'une API distante |
| Données | Compte Destiny 2 de Léandre, via l'API officielle Bungie |
| Machine | PC Windows avec Docker Desktop et WSL2, i7, 16 Go de RAM, NVIDIA 8 Go de VRAM, 50 Go libres |
| Objectif | Montée en compétence en architecture et DevOps, chaque choix documenté et justifié |

---

## Ce que le projet est

- Un **chat** qui répond aux questions sur les personnages, l'équipement, le coffre et les activités du compte.
- Une **vue coffre et personnages** qui affiche les objets avec leurs icônes, sans passer par le modèle.
- Une **architecture en services** séparés par une frontière de confiance, avec segmentation réseau et moindre privilège.
- Un **banc d'évaluation** qui mesure chaque changement de prompt, de modèle ou de paramètre.

## Ce que le projet n'est pas

- Pas d'écriture sur le compte Bungie : lecture seule, jusque dans les scopes OAuth.
- Pas de multi-utilisateur, pas d'exposition sur Internet, pas de déploiement cloud.
- Pas de fine-tuning du modèle.
- Pas de recherche d'interface : l'UX est un bonus, la propreté suffit.

---

## Contraintes

| Contrainte | Conséquence |
| --- | --- |
| Modèle petit et lent | Le moins d'appels possible ; le code calcule, le modèle rédige |
| 8 Go de VRAM | Ministral 3 8B quantifié, contexte limité à environ 8K tokens |
| 50 Go de disque | Pas de second modèle de référence ni de juge 14B au départ |
| Quotas Bungie | Cache des réponses, gestion des limitations renvoyées par l'API |
