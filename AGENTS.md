<!-- bmad:context -->
<!-- Vérifié le 2026-12-17 sur le commit 070389f. Géré par bmad-project-context ; les modifications à l'intérieur de ce bloc sont remplacées lors du rafraîchissement. Conservez ce que vous souhaitez en dehors des marqueurs. -->

## DevFeed

Plateforme de veille technologique avec recommandations personnalisées. Backend Spring Boot 4.1.1 / Java 21, frontend Angular 21 / TypeScript, base de données PostgreSQL 17 + Redis 7. `backend/`, `frontend/`, `docker/` à la racine ; user stories et critères d'acceptation dans `docs/expression-du-besoin.md`. Planning dans `_bmad-output/`.

## Politique

- Ne jamais pousser directement sur `main` ; passer par des Pull Requests.
- Conventional Commits : `feat|fix|docs|refactor|test|chore|ci(<scope>): <desc>` ; fermer les issues avec `Closes #XX`.
- Ne jamais committer `.env` — copier `.env.example` en `.env`.

## Où les choses se trouvent

- Point d'entrée backend : `backend/src/main/java/fr/devfeed/backend/`
- Point d'entrée frontend : `frontend/src/app/`
- Migrations base de données : `backend/src/main/resources/db/migration/` (Flyway)
- User stories : `docs/expression-du-besoin.md`

## Lancer et vérifier

- Prérequis : Java 21, Node.js 22, Maven 3.9+, Docker Compose v2.
- Stack de développement : `docker compose up` depuis la racine (charge automatiquement `docker-compose.override.yml`).
- Tests unitaires backend : `cd backend && ./mvnw test`
- Tests d'intégration backend : `cd backend && ./mvnw verify` — Docker doit être démarré (Testcontainers).
- Tests frontend : `cd frontend && npm test`
- SonarQube sous Linux : exécuter `sudo sysctl -w vm.max_map_count=262144` avant `docker compose up`.

## Conventions différant des valeurs par défaut

- Le schéma de base de données est géré uniquement par Flyway ; ne jamais modifier `spring.jpa.hibernate.ddl-auto` (doit rester `validate`).
- Noms des entités, des attributs et commentaires de code en français ; noms des méthodes en anglais.
- Le runner de tests frontend est vitest ; ne pas utiliser les matchers ou imports de jest.

<!-- /bmad:context -->
