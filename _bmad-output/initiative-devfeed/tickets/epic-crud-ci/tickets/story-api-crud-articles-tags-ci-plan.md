---
title: 'API CRUD articles + tags + CI'
type: feature
ticket: '1'
created: '2026-12-28'
status: ready-for-dev
baseline_revision: ''
route: full
route_source: auto
risk: medium
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context:
  - _bmad-output/architecture-devfeed.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Traces:** E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-04, E01-REQ-05, E01-REQ-06, E01-REQ-07, E01-REQ-08, E01-REQ-09, E01-REQ-10, E01-REQ-11, E01-REQ-12, E01-REQ-13, E01-REQ-14, E01-REQ-16 · INV-1, INV-3, INV-4, INV-5 · OKR-1, OKR-2, OKR-4

**Problem:** Le backend est un squelette sans schéma, API ni CI ; aucun article ni tag ne peut être géré.

**Approach:** Migration Flyway V1, modules `articles`, `tags` et `common`, `openapi.yaml` écrit à la racine, tests unitaires et d'intégration, workflow GitHub Actions sur chaque PR.

## Boundaries & Constraints

**Always:**
- INV-1 : aucun secret versionné. INV-3 : URL existante → 409, y compris en insertion concurrente. INV-4 : schéma géré par Flyway seul, `ddl-auto: validate`. INV-5 : `openapi.yaml` (OpenAPI 3.0) fait foi pour le client Angular.
- `/api/**` accessible sans authentification (Decision 2026-12-28).
- Entités, attributs et commentaires en français ; méthodes en anglais.
- Décision (2026-12-28) : `GET /api/articles` inclut les filtres `q` (titre) et `tags` (logique OU, US-09).
- Décision (2026-12-28) : en PATCH article, une chaîne vide efface `description` ou `nomSource` ; `null` ou absent laisse inchangé.
- Décision (2026-12-28) : la CI échoue sous 60 % de couverture ; 70 % reste l'objectif de l'epic, non bloquant.

**Never:**
- Modifier les fichiers Docker Compose existants.
- JWT, rôles, `GET /api/articles/search` (CAP-6), tables V2 à V4, SonarQube en CI, publication d'image.
- Frontend et client généré : story 1.2.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|--------------|---------------------------|----------------|
| E01-REQ-01 | Création | POST titre, url, publishedAt | 201, `id`, `tags: []` ; `tagIds` associés en MANUAL | 400 si champ requis absent, URL non http(s) ou tagId inconnu |
| E01-REQ-02 | Doublon | URL déjà en base | Rien n'est créé | 409 |
| E01-REQ-03 | Liste | `page=0&size=20` | 200, page triée par `publishedAt` décroissant | 400 si page < 0 ou size hors 1..100 |
| E01-REQ-03 | Filtres | `q=java&tags=1,2` | Titre contenant `q` sans tenir compte de la casse ET au moins un des tags ; chaque article une seule fois, avec tous ses tags | Aucun résultat → 200, `content: []` |
| E01-REQ-04 | Détail | id existant | 200, ArticleFeedDto | 404 si absent |
| E01-REQ-05 | Modification | PATCH partiel | 200 ; `tagIds` remplace les MANUAL, conserve AUTO/AI ; `description: ""` efface | 404 article ; 400 titre vide ou tagId inconnu |
| E01-REQ-06 | Suppression | id existant | 204, puis GET → 404 | 404 si absent |
| E01-REQ-07 | Tag créé | `{nom: "Java"}` | 201, TagDto | 400 si nom vide |
| E01-REQ-08 | Doublon de casse | `java` alors que `Java` existe | Rien n'est créé | 409 |
| E01-REQ-09 | Tags listés | 3 tags | 200, tri alphabétique insensible à la casse, `articleCount`, `keywords` | — |
| E01-REQ-10 | Renommage | PATCH `{nom}` ; changer la seule casse est permis | 200 | 404 ; 409 si pris par un autre tag |
| E01-REQ-11 | Tag supprimé | tag associé | 204, associations retirées, articles conservés | 404 |
| E01-REQ-12 | Mots-clés | `["spring","spring"]` | 201, liste des seuls ajouts ; doublons ignorés sans tenir compte de la casse | 400 si tableau vide ou élément vide ; 404 |
| E01-REQ-13 | Mot-clé supprimé | `spring`, ou `CI%2FCD` (exemple d'US-21) | 204 | 404 |

</frozen-after-approval>

## Code Map

**Structure de packages (architecture Winston, 2026-12-29) :**
- `fr/devfeed/backend/api/` -- adaptateur HTTP : interfaces `*Endpoint`, `*Request`, `*Response` — ne contient jamais de logique métier
- `fr/devfeed/backend/server/` -- domaine : `*Controller` (implémente `*Endpoint`), `*Service`, `*Repository`, `*` (entités `@Entity`), `*Mapper`, `*Exception` — ne dépend jamais de `api.*`
- `fr/devfeed/backend/server/common/` -- `ErrorHandler` (`@RestControllerAdvice`), `PagedResponse`, config sécurité, tests ArchUnit

**Fichiers existants :**
- `backend/pom.xml` -- Boot 4.1.1 ; springdoc 2.8.6 vise Boot 3 → 3.1.1. Manquent `spring-boot-testcontainers`, `testcontainers-postgresql`, `testcontainers-junit-jupiter` (2.0.5, gérés par le BOM), failsafe, JaCoCo 0.8.16, MapStruct 1.6.x.
- `backend/src/main/java/fr/devfeed/backend/DevfeedBackendApplication.java` -- seul fichier Java ; à préserver tel quel.
- `backend/src/main/resources/application.yml` -- `ddl-auto: validate`, JSON `non_null` ; à préserver.
- `backend/src/test/.../DevfeedBackendApplicationTests.java` -- exige une base, donc échoue sous `mvn test` ; à déplacer en `*IT.java`.
- `backend/Dockerfile` -- multi-stage, JRE, non-root : couvre E01-REQ-14, à vérifier sans réécrire.
- `docker-compose.yml` -- healthcheck sur `/actuator/health` ; Prometheus lit `/actuator/prometheus`.
- `README.md` -- badge `ci-backend.yml` avec `GITHUB_USERNAME` à remplacer par `l3miage-khalili`.
- `_bmad-output/architecture-devfeed.md` -- « Schéma de base de données », « Contrats API », « Conventions de cohérence » : SQL, DTO, enveloppe d'erreur.

## Tasks & Acceptance

**Execution:**
- [ ] `backend/pom.xml` -- springdoc 3.1.1, Testcontainers BOM + modules postgresql/junit-jupiter, failsafe, JaCoCo 0.8.16 (rapport XML), MapStruct 1.6.x, `sonar-maven-plugin` fixé -- socle
- [ ] `backend/src/main/resources/db/migration/V1__init_articles_tags.sql` -- tables `article` (sans FK rss_source), `tag`, `article_tag`, `tag_keyword` et leurs index -- INV-4
- [ ] `backend/src/main/java/fr/devfeed/backend/server/common/` -- `ErrorResponse`, `ErrorHandler` (`@RestControllerAdvice`), `PagedResponse<T>`, `SecurityConfig` (ouvre `/api/**`, health, swagger, prometheus ; désactive CSRF), `StrictHttpFirewall` autorisant `%2F` -- transversal
- [ ] `backend/src/main/java/fr/devfeed/backend/api/articles/` + `backend/src/main/java/fr/devfeed/backend/server/articles/` -- tracer bullet : `ArticleEndpoint`, `ArticleController`, `ArticleService`, `Article` (@Entity), `ArticleRepository`, `ArticleMapper`, `CreateArticleRequest`, `ArticleFeedResponse` — création et GET/{id} sans tags -- E01-REQ-01, 04
- [ ] `backend/src/main/java/fr/devfeed/backend/api/tags/` + `backend/src/main/java/fr/devfeed/backend/server/tags/` -- `TagEndpoint`, `TagController`, `TagService`, `Tag`, `TagKeyword`, `ArticleTag` (@Entity), `TagRepository`, `TagKeywordRepository`, `TagMapper`, requêtes/réponses -- E01-REQ-07 à 13
- [ ] `backend/src/main/java/fr/devfeed/backend/server/articles/` (complétion) -- `tagIds` sur création/modification, liste paginée avec filtres `q` et `tags`, suppression -- E01-REQ-01, 02, 03, 05, 06
- [ ] `openapi.yaml` -- à la racine ; tous les endpoints de cette story, `operationId` explicites, schémas `ArticleFeedResponse`/`TagResponse`/`PagedArticleResponse`, codes d'erreur -- INV-5
- [ ] `backend/src/test/java/fr/devfeed/backend/` -- tests unitaires Mockito des services (`*Test.java`) ; `*IT.java` Testcontainers couvrant chaque ligne de la matrice I/O ; test ArchUnit vérifiant que `server.*` n'importe pas `api.*` ; IT comparant routes réelles à `openapi.yaml` -- OKR-1, INV-5
- [ ] `.github/workflows/ci-backend.yml` -- sur toute PR et push `main` : `./mvnw verify`, rapport JaCoCo en artefact, `docker build` de l'image ; permissions `contents: read` -- E01-REQ-16
- [ ] `.env.example` -- ligne `SONAR_TOKEN=` vide et commentée -- INV-1
- [ ] `README.md` -- badge backend (`l3miage-khalili`) ; procédure SonarQube locale (`docker compose up -d sonarqube`, créer le jeton, `export SONAR_TOKEN=...`, `./mvnw verify sonar:sonar`) -- OKR-2

**Acceptance Criteria:**
- E01-REQ-14: WHEN `docker build` est lancé sur `backend/`, the system shall produire une image dont le conteneur démarre avec PostgreSQL et Redis.
- E01-REQ-16: WHEN une PR est ouverte, the pipeline shall exécuter les tests backend et publier leur résultat sur la PR (constat humain).
- OKR-1: IF la couverture de lignes JaCoCo est inférieure à 60 %, THEN the build shall échouer.
- INV-5: IF une route et `openapi.yaml` divergent, THEN the build shall échouer.

## Implementation Notes

## Plan Change Log

- 2026-12-29 : structure de packages mise à jour suite à la révision d'architecture de Winston — `api/` (adaptateur HTTP) et `server/` (domaine) remplacent le package plat ; MapStruct ajouté comme dépendance. Tâches alignées sur la nouvelle structure.

## Review Triage Log

## Design Notes

- **`rss_source_id`** : colonne et index créés en V1 sans clé étrangère ; V2 ajoutera la contrainte avec la table `rss_source`.
- **Sécurité** : starter présent, donc tout répond 401 par défaut. Ouvrir `/api/**`, health, prometheus et Swagger ; refuser le reste ; CSRF désactivé jusqu'à CAP-4.
- **Slash encodé** : adapter Tomcat et `StrictHttpFirewall` pour `%2F` uniquement.
- **Unicité** : contrôle préalable dans le service, contrainte SQL en dernier recours, toutes deux traduites en 409.
- **SonarQube local** : analyse manuelle, non bloquante, hors CI ; jeton passé par `SONAR_TOKEN`, jamais versionné. L'image du projet est en 9.9.8 (analyseur Java 7.16), prise en charge de Java 21 à vérifier.
- **Liste** : charger les tags d'une page sans N+1.

## Verification

Java 21 est installé sur la machine : utiliser `./mvnw` directement ; Docker requis pour les IT.

**Commands:**
- `cd backend && ./mvnw test` -- expected: tests unitaires verts sans base
- `cd backend && ./mvnw verify` -- expected: IT verts, couverture ≥ 60 % (viser 70 %)
- `docker build -f backend/Dockerfile backend/` -- expected: image construite
- `git diff --stat -- 'docker-compose*.yml'` -- expected: vide

**Manual checks (if no CLI):**
- `POST http://localhost:8081/api/articles` sous Docker Compose → 201.
- `./mvnw sonar:sonar` après `verify`, SonarQube local démarré et `SONAR_TOKEN` créé par l'utilisateur → analyse et couverture visibles sur `http://localhost:9000`.
- PR ouverte par l'utilisateur : check CI vert.
