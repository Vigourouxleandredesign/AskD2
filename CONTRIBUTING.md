# Contribuer

## GitHub flow

1. Partir de `main` à jour.
2. Créer une branche courte, nommée par type : `docs/…`, `chore/…`, `ci/…`, puis `feat/…`, `fix/…` quand le code arrivera.
3. Committer par petites étapes.
4. Ouvrir une PR vers `main` en remplissant le modèle.
5. Attendre la CI verte, relire le diff, fusionner en **squash**.
6. Supprimer la branche.

`main` est protégée par un ruleset ([`.github/rulesets/main.json`](.github/rulesets/main.json)) : pas de push direct, pas de suppression, pas de réécriture, PR obligatoire avec les trois contrôles de la gate au vert, fusion en squash seulement.

## Format des commits

[Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/), en français, à l'infinitif :

```text
docs(adr): rédiger les champs de l'ADR-002
ci: ajouter l'audit zizmor des workflows
feat(mcp): exposer l'outil get_vault
```

Types utilisés : `docs`, `chore`, `ci`, puis `feat`, `fix`, `test`, `refactor` quand le code arrivera. Le titre de la PR suit le même format : c'est lui qui devient le commit après le squash.

Pas de ligne `Co-Authored-By`.

## Versions

Une étiquette [SemVer](https://semver.org/lang/fr/) à chaque jalon clos : `v0.1.0` au J1, `v0.2.0` au J2, etc.

## Crochet pre-commit

Le crochet `.githooks/pre-commit` lance gitleaks sur les fichiers indexés avant chaque commit. Pour l'activer une fois :

```sh
git config core.hooksPath .githooks
```

Il faut [gitleaks](https://github.com/gitleaks/gitleaks) installé sur le poste. `git commit --no-verify` saute le crochet ; la CI et le ruleset de `main` rattrapent alors l'oubli.

## Données de test

Jamais de donnée réelle de compte dans le dépôt. Les fixtures de l'API Bungie remplacent les identifiants de compte et de personnage par des valeurs inventées, et ne contiennent ni jeton ni clé.
