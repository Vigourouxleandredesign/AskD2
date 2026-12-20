# ADR-011 — Langage et outillage

**Statut** : `proposed`  
**Date** : 2026-12-20  
**Décideur** : Léandre  
**Marquage** : théorique

---

## Contexte

Il faut un langage cohérent avec le cours et l'écosystème MCP.

## Décision

Python, uv pour l'environnement et le verrouillage des dépendances, FastAPI pour le serveur, SDK MCP officiel, Pydantic pour la validation.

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

- Par défaut, non contesté à ce jour.

## Challenge agent

| Lentille | Lecture |
| --- | --- |
| Barrière capacitaire | Sans objet. |
| KISS | Un seul langage côté serveur et MCP. |
| Surface d'attaque | Dépendances verrouillées et surveillées (ADR-012). |
| Valeur orale | Outillage moderne et standard. |
| Anti-contournement | Sans objet. |

## Conséquences

Client en HTML, CSS et JavaScript sans framework (ADR-016).
