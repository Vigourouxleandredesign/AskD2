# Politique de sécurité

## Signaler une faille

Merci de ne pas ouvrir d'issue publique. Utilise le signalement privé de GitHub : onglet **Security**, puis **Report a vulnerability**.

Indique ce que tu as observé, comment le reproduire et l'impact possible. Réponse visée sous 7 jours.

## Périmètre

- Un secret, un jeton ou une donnée réelle de compte présent dans le dépôt ou son historique
- Une faiblesse de la CI ou de la configuration du dépôt
- Une fois le code en place : un contournement de l'isolation réseau, des scopes OAuth ou des limites d'outils décrites dans le [modèle de menaces](docs/02-MODELE-DE-MENACES.md)

## Hors périmètre

Le projet tourne sur un seul poste et n'est pas exposé sur Internet. Les failles de l'API Bungie elle-même relèvent de Bungie.
