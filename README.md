![CI/CD](https://github.com/Weys230/DevSecOps-Project/actions/workflows/ci-cd.yml/badge.svg)

# API de tâches livrée en continu – Projet DevOps

Projet réalisé dans le cadre du cours DevSecOps

**Réalisé par :** Yanis Weys Parbotteea

## Le projet

Le but du projet était de mettre en place un pipeline CI/CD pour une API de tâches (Node.js / Express) qui nous était fournie puis de l'utiliser pour livrer plusieurs versions en production et gérer un incident avec un rollback

L'API a 7 routes : `GET /` `GET /health` `GET /tasks` `POST /tasks` `GET /tasks/:id` `PATCH /tasks/:id` `DELETE /tasks/:id` Après les livraisons on a aussi le filtre `GET /tasks?done=truefalse` la route `GET /stats` et un champ `priority` sur les tâches

Les tâches sont stockées en mémoire donc la liste est vide après chaque déploiement

## Lancer le projet en local

```bash
npm ci
npm run lint
npm test
npm run test:coverage
npm start
```

## Le pipeline (`github/workflows/ci-cd.yml`)


| Job | Rôle |
| --- | --- |
| `ci (22)` et `ci (24)` | Lint + tests avec un seuil de couverture de 80 %, sur Node.js 22 et 24. L'artefact `app.zip` est construit une seule fois (Node 24). |
| `deploy-staging` | Déploiement automatique sur le port 3001, avec un test de fumée et un test fonctionnel (création puis lecture d'une tâche). |
| `deploy-production` | Déploiement sur le port 3002, seulement après approbation. Test de fumée en lecture seule. |
| `release` | Création d'une release `v1.0.<numéro du run>` après chaque mise en production. |

Les déploiements tournent sur un runner auto-hébergé installé dans mon Codespace Ils ne se lancent que sur un push sur `main` (pas sur les pull requests)

Pour vérifier la version en production : `curl -s localhost:3002/` affiche le commit déployé

## Environnements

- **staging** : port 3001 déploiement automatique
- **production** : port 3002 approbation obligatoire (Review deployments)

## Règles du dépôt

- Ruleset sur `main` : pas de push direct pull request obligatoire checks `ci (22)` et `ci (24)` obligatoires
- Une issue et une PR pour chaque mission et chaque livraison
- Les branches sont gardés pour vérification
- **Dependabot** vérifie chaque semaine les dépendances npm et les actions GitHub

## Rollback

En cas de problème on peut remettre une ancienne version en production avec le workflow `rollback.yml` :

1 Onglet **Actions** → **Rollback production** → **Run workflow**
2 Mettre le numéro de la release voulue (par exemple `v1029`)
3 Approuver le déploiement dans l'environnement production

Le workflow reconstruit le code de la release et le redéploie sur le port 3002

## Livraisons et incident

| Étape | Résultat |
| --- | --- |
| L1 – Filtre des tâches | PR #23 |
| L2 – Statistiques | PR #26 |
| L3 – Priorité des tâches | PR #28 (CI rouge puis verte après mise à jour des tests) |
| R1 – Workflow de rollback | PR #30 |
| L4 – Cache des statistiques | PR #32, contenait un bug (statistiques figées) |
| R2 / R3 – Incident et rollback | Issue #33, retour à la version v1.0.29 en 2 min 6 s |
| R4 – Revert de L4 | PR #34 |
| L5 – Test de non-régression | PR #36 |
| R5 – Post-mortem | Dans l'issue #33 |

## Travail en solo

Le projet était prévu en binôme mais je l'ai fait seul J'ai donc adapté certaines règles :

- 0 approbation requise sur les PR (GitHub ne permet pas d'approuver sa propre PR) mais je laisse un commentaire de relecture sur chaque PR
- **Prevent self-review** est décoché sur l'environnement production sinon personne ne peut approuver Chaque mise en production reste approuvée à la main

## Difficultés rencontrées

- Des erreurs d'indentation dans le YAML au début
- Après la matrice (M3) les PR restaient bloquées car le check `ci` n'existait plus : il a fallu mettre à jour le ruleset avec `ci (22)` et `ci (24)`
- Le Codespace ne pouvait pas lancer le workflow de rollback (erreur 403) je l'ai lancé depuis l'onglet Actions
