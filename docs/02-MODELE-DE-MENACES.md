# Modèle de menaces

**Statut** : brouillon J0 (2026-12-20), à valider par Léandre. Méthode : STRIDE par élément, complété par les risques propres aux LLM (OWASP Top 10 pour les applications LLM).

Principe : on ne peut pas empêcher toute attaque, on la rend coûteuse et peu rentable. Chaque menace a soit une parade, soit une acceptation écrite.

---

## Biens à protéger

| Bien | Pourquoi il compte |
| --- | --- |
| Jetons OAuth Bungie | Donnent accès aux données du compte (lecture seule) |
| Secret client OAuth, clé API Bungie | Permettent d'agir au nom de l'application |
| Données du compte | Personnelles, même si peu sensibles |
| Machine hôte | Un conteneur compromis ne doit pas devenir un accès à Windows |
| Intégrité du modèle | Un modèle altéré peut produire des demandes d'outils hostiles |

## Frontières de confiance

1. **Navigateur → nginx** : tout ce qui arrive du navigateur est non fiable.
2. **Serveur → modèle** : la sortie du modèle est non fiable (demandes d'outils, texte).
3. **MCP → API Bungie** : les données renvoyées sont non fiables (texte libre possible : noms de joueurs, de clans).
4. **Squid → Internet** : seule porte de sortie.

---

## Menaces et parades

| ID | STRIDE | Menace | Parade | Statut |
| --- | --- | --- | --- | --- |
| M01 | Usurpation | Un site tiers fait envoyer une requête avec le cookie de session (CSRF) | Cookie `SameSite=Strict` ; même origine via nginx ; pas de CORS | Parade prévue |
| M02 | Usurpation | Un attaquant lie la session à son propre compte Bungie (CSRF de connexion) | Paramètre `state` aléatoire vérifié au retour | Parade prévue |
| M03 | Divulgation | Vol du jeton ou du cookie par du JavaScript injecté | Cookie `HttpOnly` ; aucun jeton côté navigateur ; CSP stricte sans script inline | Parade prévue |
| M04 | Divulgation | Fuite de secrets par Git | `.gitignore`, gitleaks en pre-commit et en CI sur tout l'historique | Parade prévue |
| M05 | Divulgation | Fuite de secrets par `docker inspect`, journaux, processus enfants | Secrets Compose par service, pas de variables d'environnement ; journaux sans secret | Parade prévue |
| M06 | Divulgation | Le modèle ou un outil envoie des données vers l'extérieur | Ollama sans route Internet ; serveur et MCP sans route directe ; Squid en liste blanche `www.bungie.net` ; aucun outil shell ni URL libre | Parade prévue |
| M07 | Élévation | Injection de prompt directe : l'utilisateur pousse le modèle à sortir de son rôle | Le modèle ne peut demander que des outils déclarés, en lecture ; arguments revalidés par le serveur ; le prompt n'est pas une barrière | Parade prévue |
| M08 | Élévation | Injection de prompt indirecte : du texte hostile dans une donnée Bungie (nom de clan) | Résultats d'outils balisés comme données ; mêmes limites capacitaires que M07 | Parade prévue |
| M09 | Élévation | Agentivité excessive : le modèle enchaîne des appels sans fin | 3 tours d'outils au maximum, délai par appel | Parade prévue |
| M10 | Élévation | Écriture sur le compte (déplacer, équiper des objets) | Scopes OAuth en lecture seule ; aucun outil d'écriture | Parade prévue |
| M11 | Altération | Modèle ou image Docker altéré dans la chaîne d'approvisionnement | Images épinglées par digest ; empreinte du modèle notée dans l'ADR ; scan d'images en CI ; éditeur européen et registre officiel | Parade prévue |
| M12 | Altération | Une action GitHub altérée lit le dépôt ou les secrets CI | Actions épinglées par empreinte de commit ; jeton CI en lecture seule | Parade prévue |
| M13 | Déni de service | Requêtes en rafale qui saturent le GPU | Limite de débit dans nginx et par session ; une requête à la fois dans Ollama | Parade prévue |
| M14 | Déni de service | Bungie limite ou bannit la clé API | Cache avec durée de vie ; respect de `ThrottleSeconds` ; nouvelle tentative avec délai croissant | Parade prévue |
| M15 | Élévation | Évasion d'un conteneur vers l'hôte | Utilisateur non root, `cap_drop: ALL`, `no-new-privileges`, système de fichiers en lecture seule si possible | Parade prévue |
| M16 | Usurpation | Un service interne appelle Ollama sans autorisation | Réseau `llm` partagé avec le seul serveur, aucun port publié | **Risque accepté** : Ollama n'a pas d'authentification ; il faut déjà avoir compromis le serveur, et le gain se limite à du temps de calcul ([ADR-002](adr/ADR-002-runtime-ollama-docker.md)) |
| M17 | Divulgation | nginx sort sur Internet (limite Docker sur les ports publiés) | nginx n'exécute aucun code applicatif | **Toléré jusqu'au J1**, puis fermé en refus par défaut ([ADR-008](adr/ADR-008-isolation-reseau.md)) |
| M18 | Divulgation | Lecture des fichiers de secrets sur le disque hôte | Accès à la session Windows requis | **Risque accepté** : chiffrement au repos (SOPS, Vault) hors périmètre, cité comme évolution |
| M19 | Divulgation | Le proxy ne distingue pas l'échange de jetons et l'API (même domaine, HTTPS non déchiffré) | Liste blanche par domaine seulement | **Risque accepté** : granularité suffisante pour un seul domaine de confiance |
| M20 | Information fausse | Le modèle invente une statistique | Le code calcule ; consigne « dire que l'info manque » ; banc d'évaluation sur l'exactitude | Parade prévue, mesurée au J5 |

---

## Évolutions entreprise citées, hors périmètre

| Sujet | Ici | En entreprise |
| --- | --- | --- |
| Sessions | En mémoire | Base de sessions, révocation centralisée |
| MFA | Portée par Bungie, fournisseur d'identité | Portée par le SSO (Entra ID, Keycloak) |
| Secrets | Fichiers en clair hors Git | SOPS, Vault, coffre de clés cloud |
| Ollama | Sans authentification, isolé par le réseau | Relais authentifié ou passerelle LLM |
| Sortie réseau | Squid par domaine | Proxy avec inspection et politique centralisée |
