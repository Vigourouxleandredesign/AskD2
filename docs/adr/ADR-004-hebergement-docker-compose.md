# ADR-004 — Hébergement : Docker Compose sur Windows avec WSL2

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

La stack doit se relancer à l'identique, sur une machine Windows. Options : Windows natif, machine virtuelle, Docker Compose. Le PC principal manque de place : le projet tourne sur un autre PC (Docker Desktop et WSL2 installés, i7, 16 Go de RAM, NVIDIA 8 Go, 50 Go libres). Un SSD externe a été écarté.

## Décision

Docker Compose sur l'autre PC, backend WSL2. Un service par conteneur, réseaux séparés (ADR-008). Version compacte visée : environ 15 à 18 Go.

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

- 2026-12-08 : Docker validé.
- 2026-12-08 : SSD externe écarté par Léandre, jugé risqué pour le disque virtuel de Docker.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Les réseaux Docker internes rendent la segmentation réelle, pas seulement déclarée. |
| KISS | Un fichier décrit toute la stack. |
| Surface d'attaque | Une VM compliquerait l'accès au GPU sans gain de sécurité pour un seul poste. |
| Valeur orale | Format reconnu en entreprise. |
| Anti-contournement | Aucune dépendance installée directement sur l'hôte en dehors de Docker. |

## Conséquences

Le disque virtuel de WSL2 grossit sans se réduire seul : purge régulière. Limites RAM et CPU via `.wslconfig`.
