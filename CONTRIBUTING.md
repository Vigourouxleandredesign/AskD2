# Contribuer

## GitHub flow

1. Partir de `main` à jour.
2. Créer une branche courte, nommée par type : `docs/…`, `chore/…`, `ci/…` (plus tard `feat/…`, `fix/…`).
3. Committer par petites étapes.
4. Ouvrir une PR vers `main` en remplissant le modèle.
5. Attendre la CI verte, relire le diff, fusionner en **squash**.
6. Supprimer la branche.

## Format des commits

[Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/), en français, à l'infinitif :

```text
docs(adr): proposer ADR-003 moteur de détection
chore: ajouter la règle gitleaks des adresses MAC
ci: épingler gitleaks par empreinte
```

Types utilisés : `docs`, `chore`, `ci`, puis `feat`, `fix`, `test`, `refactor` quand le code arrivera.

Pas de ligne `Co-Authored-By`.

## Crochet pre-commit

Le crochet `.githooks/pre-commit` lance gitleaks sur les fichiers indexés avant chaque commit. Pour l'activer une fois :

```sh
git config core.hooksPath .githooks
```

Il faut [gitleaks](https://github.com/gitleaks/gitleaks) installé sur le poste. `git commit --no-verify` saute le crochet ; la CI et la règle de `main` rattrapent alors l'oubli.

## Données de test

Jamais de donnée réelle issue d'un scan. Les exemples utilisent :

- des adresses IP de documentation (RFC 5737) : `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` ;
- des adresses MAC de documentation (RFC 7042) : `00:00:5E:EF:10:00` à `00:00:5E:EF:10:FF` ;
- des SSID inventés et explicites, par exemple `Exemple-Cam-01`.
