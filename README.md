![CI/CD](https://github.com/Khadc/devops-projet/actions/workflows/ci-cd.yml/badge.svg?branch=main)

# devops-projet

## Membres du projet

- Houngbo Khad Charbel
- Ducamp Maxime
- Vigneswaran Anushan

## Présentation

Ce projet consiste à mettre en place un pipeline CI/CD pour une API de gestion de tâches développée en Node.js avec Express.

L'objectif est d'automatiser les tests, les déploiements, la gestion des versions et la maintenance de l'application en utilisant GitHub.

## Technologies utilisées

- Node.js 22 et 24
- Express
- ESLint
- Git et GitHub
- GitHub Actions
- GitHub Codespaces
- Self-hosted Runner
- Dependabot

## Démarrer l'application

Prérequis : Node.js 22 ou supérieur.

```bash
npm ci
npm run lint
npm test
npm run test:coverage
npm start
```

L'application est accessible sur http://localhost:3000.

## Routes de l'API

| Route | Rôle | Réponses |
| --- | --- | --- |
| `GET /` | Message et version déployée | 200 |
| `GET /health` | État de l'application | 200 |
| `GET /tasks` | Liste des tâches | 200 |
| `POST /tasks` | Création d'une tâche | 201, 400 |
| `GET /tasks/:id` | Consultation d'une tâche | 200, 404 |
| `PATCH /tasks/:id` | Modification d'une tâche | 200, 400, 404 |
| `DELETE /tasks/:id` | Suppression d'une tâche | 204, 404 |

Les tâches sont stockées en mémoire et sont réinitialisées à chaque redémarrage de l'application.

La version affichée par `GET /` correspond à la variable d'environnement `APP_VERSION`.

## Pipeline CI/CD

Le pipeline est défini dans le fichier `.github/workflows/ci-cd.yml`.

Il se déclenche lors des Pull Requests vers `main` et des mises à jour de la branche `main`. Les déploiements sont effectués sur `main`, après la réussite de la CI, et non lors des Pull Requests.

### Jobs du pipeline

| Job | Rôle |
| --- | --- |
| `ci (22)` | Analyse du code et tests sur Node.js 22, avec contrôle de la couverture. |
| `ci (24)` | Analyse du code et tests sur Node.js 24, avec contrôle de la couverture, construction et publication de l'artefact. |
| `deploy-staging` | Déploiement automatique en staging et tests de fumée, dont un test fonctionnel. |
| `deploy-production` | Déploiement en production après approbation et tests de fumée en lecture seule. |
| `release` | Création automatique d'une release après un déploiement réussi en production. |

### Intégration continue (CI)

La CI s'exécute sur des runners GitHub `ubuntu-latest`.

- Installation des dépendances avec `npm ci`.
- Analyse du code avec ESLint.
- Matrice de versions Node.js 22 et 24, avec exécution en parallèle.
- Exécution des tests automatisés.
- Seuil de couverture des lignes de 80 % minimum.
- Construction et publication de l'artefact `app.zip` uniquement avec Node.js 24.
- Conservation de l'artefact pendant 7 jours.

Les deux jobs CI doivent réussir avant le déploiement.

### Déploiement continu (CD)

Le déploiement est réalisé sur un runner auto-hébergé dans GitHub Codespaces.

| Environnement | Port | Déploiement |
| --- | --- | --- |
| Staging | 3001 | Automatique après réussite de la CI |
| Production | 3002 | Après réussite du staging et approbation d'un autre membre |

L'artefact construit pendant la CI est utilisé pour les déploiements en staging et en production.

### Tests de fumée

En staging :

- Vérification de la route `/health`.
- Vérification du commit déployé.
- Création d'une tâche avec `POST /tasks`.
- Vérification du code HTTP 201.
- Consultation de la tâche avec `GET /tasks/1`.

En production :

- Vérification de la route `/health`.
- Vérification du commit déployé.
- Tests uniquement en lecture seule, sans création de données de test.

Si un test échoue en staging, le déploiement en production est bloqué.

### Releases automatiques

Après chaque déploiement réussi en production, une release GitHub est automatiquement créée.

Les releases permettent d'identifier et de conserver les références des versions mises en production.

## Protection de la branche main

Une Ruleset protège la branche principale.

- Push direct sur `main` interdit.
- Pull Request obligatoire.
- Une approbation minimum par un autre membre.
- Réussite obligatoire des contrôles `ci (22)` et `ci (24)`.
- Force push interdit.

La production nécessite une approbation par un autre membre de l'équipe avant chaque déploiement. L'auto-approbation est interdite.

## Organisation du travail

Chaque mission et chaque livraison suivent les étapes suivantes :

1. Création et attribution d'une Issue.
2. Création d'une branche à partir de `main` à jour.
3. Modification, commit et push sur la branche de travail.
4. Création d'une Pull Request associée à l'Issue (`Closes #numero`).
5. Exécution de la CI.
6. Relecture et approbation par un autre membre.
7. Fusion dans `main` après validation des contrôles.
8. Déploiement automatique en staging après réussite de la CI sur `main`.
9. Approbation du déploiement en production par un autre membre.
10. Déploiement en production et création de la release après validation.

## Maintenance des dépendances

Dependabot est configuré dans le fichier `.github/dependabot.yml`.

Il vérifie chaque semaine les mises à jour :

- Des dépendances npm.
- Des GitHub Actions.

Les Pull Requests générées par Dependabot doivent également respecter les contrôles de la CI et les règles de protection.

## Vérification des déploiements

Depuis le Codespace hébergeant le runner :

### Staging

```bash
curl -s localhost:3001/
curl -s localhost:3001/health
curl -s localhost:3001/tasks
```

### Production

```bash
curl -s localhost:3002/
curl -s localhost:3002/health
curl -s localhost:3002/tasks
```
