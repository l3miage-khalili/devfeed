---
title: "Architecture DevFeed"
template: arch-spine
label: "Architecture Spine"
version: 1.0.0
status: final
created: "2026-12-17"
updated: "2026-12-27"
sources:
  - _bmad-output/brief-devfeed.md
  - _bmad-output/handoff-to-winston.md
  - docs/expression-du-besoin.md
  - docs/design/EXPERIENCE.md
companions: []
---

# Architecture DevFeed

> Document de référence pour Sofia (PO) et l'agent build. Il arrête les invariants, le schéma BD complet, et les contrats API REST de toutes les phases.

## Table des matières

- [Contexte et invariants hérités](#contexte-et-invariants-hérités)
- [Paradigme de conception et périmètre](#paradigme-de-conception-et-périmètre)
- [Frontières IA et probabilistes](#frontières-ia-et-probabilistes)
- [Invariants et décisions architecturales](#invariants-et-décisions-architecturales)
- [Conventions de cohérence](#conventions-de-cohérence)
- [Stack](#stack)
- [Graine structurelle et opérations](#graine-structurelle-et-opérations)
- [Schéma de base de données](#schéma-de-base-de-données)
- [Contrats API](#contrats-api)
- [Carte des capacités](#carte-des-capacités)
- [Décisions explicitement différées](#décisions-explicitement-différées)
- [Questions ouvertes](#questions-ouvertes)
- [Hypothèses](#hypothèses)

---

## Contexte et invariants hérités

**Projet :** DevFeed — plateforme de veille technologique solo, portfolio CV.
**Sources :** [`brief-devfeed.md`](brief-devfeed.md) · [`handoff-to-winston.md`](handoff-to-winston.md) · [`expression-du-besoin.md`](../docs/expression-du-besoin.md)
Pas de parent `arch-enterprise`. Pas d'initiative multi-équipe.

### Critères de succès (OKRs)

| ID | Critère | Seuil Passable | Seuil Good |
|---|---|---|---|
| OKR-1 | Couverture de tests | ≥ 60 % | ≥ 70 % |
| OKR-2 | Pipeline CI/CD | vert sur GitHub | badge affiché dans README |
| OKR-3 | Déploiement | URL stable accessible | HTTPS + domaine stable |
| OKR-4 | Historique GitHub | Conventional Commits + PRs | issues fermées au fur et à mesure |
| OKR-5 | Démo fonctionnelle | fil personnalisé + résumé IA | + connecteur MCP opérationnel |

### Invariants durs (INVs)

| ID | Invariant |
|---|---|
| INV-1 | Aucun secret versionné — variables d'environnement uniquement ; `.env` non commité, `.env.example` versionné |
| INV-2 | JWT stocké exclusivement dans un cookie `httpOnly` ; jamais dans le body, jamais dans `localStorage` |
| INV-3 | URL d'article unique en base — toute tentative d'insertion d'une URL existante est rejetée par un `409 Conflict` (doublon ignoré côté scraping, `409` retourné sur `POST /api/articles` manuel) |
| INV-4 | Flyway gère tous les changements de schéma — `spring.jpa.hibernate.ddl-auto=validate` ou `none` en prod |
| INV-5 | La spec OpenAPI 3.0 est la seule source de vérité pour le client HTTP Angular — elle doit être complète, cohérente, et génère le client via `openapi-generator` |

---

## Paradigme de conception et périmètre

### Paradigme : monolithe modulaire

Application Spring Boot unique packagée en modules métier. Pas de microservices — un seul déploiement, une seule base PostgreSQL, un seul cache Redis.

```mermaid
flowchart TD
    Browser["Angular SPA\n(openapi-generator client)"]
    MCP["Agents IA\n(MCP client)"]
    API["Spring Boot API\n:8081 (hôte) → :8080 (conteneur)"]
    Auth["Module Auth\n(JWT httpOnly)"]
    Feed["Module Feed\n(scoring + cache)"]
    Articles["Module Articles\n(CRUD + search)"]
    Tags["Module Tags\n(mots-clés)"]
    Sources["Module Sources\n(RSS scraping)"]
    Interactions["Module Interactions\n(READ/SAVED/NOT_INTERESTED)"]
    AI["Module IA\n(Claude API)"]
    PG["PostgreSQL 17"]
    Redis["Redis 7"]
    Claude["Claude API\n(Anthropic)"]

    Browser -->|"HTTP + Cookie JWT"| API
    MCP -->|"Bearer token"| API
    API --> Auth
    API --> Feed
    API --> Articles
    API --> Tags
    API --> Sources
    API --> Interactions
    API --> AI
    Auth --> PG
    Feed --> PG
    Feed --> Redis
    Articles --> PG
    Tags --> PG
    Sources --> PG
    Interactions --> PG
    AI --> Claude
    AI --> PG
```

### Propriété des entités par module

| Module | Entités possédées |
|---|---|
| Auth | `utilisateur` |
| Articles | `article` |
| Tags | `tag`, `tag_keyword`, `article_tag` |
| Sources | `rss_source`, `scraping_run`, `scraping_run_source` |
| Interactions | `user_interaction`, `user_favorite_tag` |
| Feed | lecture transversale (scoring) + Redis |
| IA | colonnes `ai_summary*` sur `article`, cache Redis `explain:*` |
| MCP | `api_token` |

### Backbone auth/tenancy

- Tous les endpoints protégés valident le JWT depuis le cookie via `Spring Security`.
- Rôles : `USER` et `ADMIN`. Les routes `/api/admin/**` et `/api/sources/**` requièrent `ADMIN`.
- Le serveur MCP s'authentifie via `Authorization: Bearer <api_token>` — table `api_token` distincte.

### Hooks télémétrie (OKR-2)

- `spring-boot-actuator` expose `/actuator/prometheus` et `/actuator/health`.
- Métriques métier custom via Micrometer : `articles.ingested`, `scraping.errors`, `feed.requests`.

---

## Frontières IA et probabilistes

Le système utilise Claude API (Anthropic) pour trois fonctions non-déterministes.

### Carte des limites probabilistes

```mermaid
flowchart LR
    Det["Code déterministe\n(auth, scoring, state)"]
    Claude["Claude API"]

    subgraph "Appels IA Phase 8"
        S["Résumé article\nUS-58"]
        T["Tagging IA\nUS-59"]
        E["Explication reco\nUS-60"]
    end

    Det --> S & T & E
    S & T & E --> Claude
    S -->|"fallback: null (pas de résumé)"| Det
    T -->|"fallback: tagging mots-clés Phase 3"| Det
    E -->|"fallback: message générique"| Det
```

### Règles d'isolation

| Règle | Détail |
|---|---|
| **Code déterministe en charge** | Auth, calcul de score, mutations BDD, déduplication d'articles par URL (INV-3) : jamais délégués à Claude — la contrainte `UNIQUE(url)` PostgreSQL est la seule source de vérité pour savoir si un article est un doublon |
| **Pas de prompt injection** | Les données utilisateur passées à Claude (titre, description) sont traitées comme contenu pur — jamais comme instructions |
| **Cache obligatoire** | Résumés cachés en BDD (`ai_summary`), explications cachées en Redis (`explain:{userId}:{articleId}`) — aucun rappel redondant |
| **Dégradation gracieuse** | Si Claude API est indisponible : résumé = null affiché côté UI, tagging = fallback mots-clés, explication = message générique |
| **Flag d'activation** | Tagging IA (US-59) activable/désactivable via `app.ai.tagging.enabled=true/false` pour maîtriser les coûts |
| **Prompt caching** | System prompt mis en cache via l'API Anthropic (réduction coûts) |

### Circuit breakers IA

- Timeout sur appel Claude : 10 s (voir Assumptions — A-1).
- Pas de boucle agent (appels simples request/response) — pas de circuit breaker de tour.
- Dépense journalière : pas de cap automatique au niveau code (surveillance manuelle via tableau de bord Anthropic) (voir Assumptions — A-2).

### Modèle Claude

Configuré via variable d'environnement `ANTHROPIC_MODEL` — pas hardcodé dans le code. Valeur par défaut : `claude-haiku-4-5-20251001` pour minimiser les coûts sur les opérations en masse (tagging, résumé), `claude-sonnet-4-6` pour l'explication de recommandation (voir Assumptions — A-3).

---

## Invariants et décisions architecturales

### AD-1 — Monolithe modulaire, pas de microservices

- **Binds :** all
- **Prevents :** split en services séparés, messagerie asynchrone inter-services
- **Rule :** Un seul processus Spring Boot ; packages Java organisés par domaine métier (`auth`, `feed`, `articles`, `tags`, `sources`, `interactions`, `ai`, `mcp`).
- **Why :** Solo portfolio ; complexité opérationnelle des microservices injustifiée pour un seul développeur. [ADOPTED]

### AD-2 — JWT httpOnly cookie strict

- **Binds :** module Auth, tous les clients
- **Prevents :** `Authorization: Bearer` header pour le browser client, `localStorage`, `sessionStorage`
- **Rule :** JWT émis dans `Set-Cookie: access_token=…; HttpOnly; Secure; SameSite=Strict` en production. TTL : 24 h. En développement local : `SameSite=Lax`, `Secure=false`.
- **Why :** INV-2 ; protection contre le vol de token par XSS. [ADOPTED]

### AD-3 — Pagination offset+limit pour l'infinite scroll du fil

- **Binds :** `GET /api/feed`
- **Prevents :** Pagination par curseur keyset
- **Rule :** Paramètres `?limit=20&offset=0`. Réponse inclut `hasMore: boolean`. Taille max par requête : 50.
- **Why :** Simplicité suffisante à l'échelle MVP. Le curseur apporterait stabilité sur insertions concurrentes mais complexifie sans bénéfice mesurable pour un portfolio. [ADOPTED]

### AD-4 — Score et isSaved inline dans la réponse du fil

- **Binds :** `GET /api/feed`, `ArticleFeedDto`
- **Prevents :** Endpoint séparé pour le score ; appels Angular séparés par article
- **Rule :** `score` (nullable pour visiteur) et `isSaved` (nullable pour visiteur) sont inclus dans chaque `ArticleFeedDto` retourné par `GET /api/feed`.
- **Why :** Évite N+1 requêtes ; décisions UX Sally #3 et #5. [ADOPTED]

### AD-5 — Cache Redis par Hash utilisateur pour les scores

- **Binds :** module Feed, Phase 6
- **Prevents :** Recalcul systématique à chaque requête sur le fil
- **Rule :** Clé Redis `feed:scores:{userId}` = Hash de `{articleId → score}`, TTL 1 h. Invalidation complète (`DEL feed:scores:{userId}`) à chaque interaction (READ, SAVED, NOT_INTERESTED, favori ajouté/retiré).
- **Why :** Invalidation simple et correcte ; TTL court comme filet de sécurité. [ADOPTED]

### AD-6 — Full-text search PostgreSQL tsvector

- **Binds :** `GET /api/articles/search`, table `article`
- **Prevents :** Elasticsearch (AF-05 hors scope MVP)
- **Rule :** Colonne générée `search_vector TSVECTOR GENERATED ALWAYS AS (to_tsvector('english', coalesce(titre,'') || ' ' || coalesce(description,''))) STORED`. Index GIN sur `search_vector`.
- **Why :** Natif PostgreSQL, zéro service additionnel ; suffisant pour le volume attendu. [ADOPTED]

### AD-7 — Authentification MCP via token API dédié

- **Binds :** module MCP, Phase 8
- **Prevents :** Réutilisation du cookie JWT utilisateur pour les agents IA
- **Rule :** Table `api_token` ; requêtes MCP s'authentifient via `Authorization: Bearer <token>`. Non lié aux sessions `utilisateur`.
- **Why :** Cookie httpOnly inaccessible aux agents ; pattern API key standard. [ADOPTED]

### AD-8 — Résumé IA mis en cache en BDD

- **Binds :** `POST /api/articles/{id}/summary`, Phase 8
- **Prevents :** Rappel Claude API à chaque consultation de l'article
- **Rule :** Colonnes `ai_summary TEXT` et `ai_summary_generated_at TIMESTAMPTZ` sur la table `article`. Si non null, retourner le cache sans appeler Claude.
- **Why :** Réduction des coûts API ; latence améliorée. [ADOPTED]

### AD-9 — Explication reco mise en cache Redis

- **Binds :** `GET /api/articles/{id}/recommend-explain`, Phase 8
- **Prevents :** Appel Claude à chaque ouverture du panneau d'explication
- **Rule :** Clé Redis `explain:{userId}:{articleId}`, TTL 24 h. Contextuel à l'utilisateur → Redis (pas BDD article).
- **Why :** Explication dépend du profil utilisateur ; Redis évite une table de cache dédiée. [ADOPTED]

### AD-10 — Pas de révocation JWT server-side (MVP)

- **Binds :** module Auth
- **Prevents :** Blacklist Redis de tokens, rotation refresh token (AF-07)
- **Rule :** Déconnexion = cookie expiré côté client uniquement. TTL court (24 h) est l'unique mécanisme d'expiration.
- **Why :** AF-07 explicitement hors scope MVP ; amélioration future documentée. [ADOPTED]

### AD-11 — Scores dénormalisés sur article pour le cold start

- **Binds :** table `article`, module Feed
- **Prevents :** Agrégation temps-réel sur `user_interaction` pour le tri cold start
- **Rule :** Colonnes `reads_count INT DEFAULT 0` et `saves_count INT DEFAULT 0` sur `article`, incrémentées à chaque interaction.
- **Why :** Décision UX Sally #12 ; évite une agrégation coûteuse à chaque requête cold start. [ADOPTED]

### AD-12 — `article_tag` : (article_id, tag_id) unique, origine = origine de la première assignation

- **Binds :** table `article_tag`, modules Tags et IA
- **Prevents :** PK composite incluant `origine` (qui permettrait un doublon tag sur un article)
- **Rule :** PK `(article_id, tag_id)`. Si un article est tagué AUTO puis tagué manuellement avec le même tag, l'entrée existante est conservée telle quelle (l'origine AUTO reste — le tag est déjà là).
- **Why :** Un article n'affiche un tag qu'une seule fois en UI ; l'origine de création est l'information pertinente. [ADOPTED]

### AD-13 — Design A pour le scraping : Many-to-Many via `scraping_run_source`

- **Binds :** module Sources, schéma BD, DTOs scraping
- **Prevents :** Design B (un `scraping_run` par source, agrégation côté UI par fenêtre temporelle)
- **Rule :** Un `scraping_run` = une session de scraping (globale ou ciblée). Les métriques par source sont portées par `scraping_run_source`, avec `error_messages TEXT[]` (mapping JPA `@JdbcTypeCode(SqlTypes.ARRAY)`). Un run global sur N sources actives crée 1 `scraping_run` + N `scraping_run_source`.
- **Why :** Relation Many-to-Many correctement modélisée ; `TEXT[]` PostgreSQL démontre une feature native avancée (portfolio) ; l'UI de monitoring obtient le détail par source sans agrégation temporelle côté Angular. [ADOPTED]

---

## Conventions de cohérence

| Concern | Convention |
|---|---|
| **Noms d'entités BDD** | `snake_case` français (ex: `rss_source`, `nom_affichage`, `published_at`) |
| **Noms de propriétés JSON** | `camelCase` français (ex: `nomAffichage`, `publishedAt`, `isSaved`) |
| **Noms de classes Java** | `PascalCase` anglais autorisé (ex: `ArticleService`, `FeedController`) |
| **Noms de méthodes Java** | `camelCase`, verbe en anglais, substantif dérivé de l'attribut Java (ex: `findByUtilisateurId`, `calculateScore`, `deleteByArticleId`) |
| **IDs** | `BIGSERIAL` / `BIGINT` en BDD ; `Long` en Java ; `integer` (int64) en OpenAPI. Chaque entité, y compris les tables de jointure, porte un champ `id BIGSERIAL PRIMARY KEY` dédié ; l'unicité métier est garantie par une contrainte `UNIQUE` séparée |
| **Dates** | `TIMESTAMPTZ` en BDD ; `Instant` en Java pour tous les timestamps ; `string (date-time)` ISO 8601 UTC (`Z`) en JSON — `OffsetDateTime` et `LocalDateTime` sont à éviter pour les timestamps persistés |
| **Enveloppe d'erreur** | `{ "status": int, "error": string, "message": string, "timestamp": string }` — Spring `@ControllerAdvice` |
| **Pagination offset** | `{ "content": [], "hasMore": boolean, "offset": int, "limit": int }` |
| **Pagination page** | `{ "content": [], "totalElements": int, "totalPages": int, "number": int, "size": int }` |
| **Auth** | Spring Security `SecurityContextHolder` → `UserPrincipal` custom |
| **Logging** | SLF4J + Logback ; niveau INFO en prod, DEBUG en dev |
| **Config** | `application.yml` + `application-{profile}.yml` ; secrets en variables d'environnement |
| **Migrations Flyway** | `V{n}__{description}.sql` dans `src/main/resources/db/migration/` |
| **Commits** | Conventional Commits (`feat:`, `fix:`, `chore:`, etc.) en français |

---

## Stack

| Composant | Version | Note |
|---|---|---|
| Java | 21 (LTS) | Virtual threads disponibles |
| Spring Boot | 4.1.1 | Spring Security 6, Actuator, Web, Data JPA |
| Spring Security | 6.x | Inclus dans Spring Boot 4 |
| Flyway | 11.x | Inclus dans Spring Boot 4 |
| PostgreSQL | 17 | Full-text search tsvector natif |
| Redis | 7.x | Spring Data Redis / Lettuce |
| Angular | 21 | Standalone components, Signals |
| openapi-generator-cli | 7.x | Génération client Angular depuis spec |
| Anthropic SDK Java | dernière stable | `com.anthropic:anthropic-java` |
| Docker | 27.x | Multi-stage builds |
| Docker Compose | v2 | Environnement local complet |
| GitHub Actions | — | CI/CD |
| Terraform | 1.9.x | IaC Render/Railway |
| JUnit 5 | 5.x | Inclus Spring Boot Test |
| Testcontainers | 1.20.x | Tests d'intégration PostgreSQL + Redis |
| Mockito | 5.x | Inclus Spring Boot Test |
| Micrometer | 1.13.x | Métriques Prometheus |
| Prometheus | 2.x | Scraping métriques |
| Grafana | 11.x | Dashboard monitoring |

---

## Graine structurelle et opérations

### Structure de répertoires

```
DevFeed/
├── backend/                        # Spring Boot — un seul module Maven, un seul fat JAR
│   ├── src/main/java/fr/devfeed/
│   │   ├── api/                    # Adaptateur HTTP (requests, responses, endpoints, errors)
│   │   │   ├── articles/
│   │   │   │   ├── endpoints/      # ArticleEndpoint (interface + annotations OpenAPI)
│   │   │   │   ├── requests/       # CreateArticleRequest, UpdateArticleRequest (@Builder)
│   │   │   │   ├── responses/      # ArticleResponse, ArticleFeedResponse (@Builder)
│   │   │   │   └── errors/         # ArticleErrorResponse
│   │   │   ├── tags/
│   │   │   │   ├── endpoints/      # TagEndpoint
│   │   │   │   ├── requests/       # CreateTagRequest, AddKeywordsRequest
│   │   │   │   └── responses/      # TagResponse
│   │   │   ├── auth/
│   │   │   │   ├── endpoints/      # AuthEndpoint
│   │   │   │   ├── requests/       # RegisterRequest, LoginRequest
│   │   │   │   └── responses/      # AuthResponse, UserResponse
│   │   │   ├── feed/
│   │   │   │   ├── endpoints/      # FeedEndpoint
│   │   │   │   └── responses/      # FeedResponse, ArticleFeedResponse
│   │   │   ├── sources/
│   │   │   │   ├── endpoints/      # SourceEndpoint, ScrapingEndpoint
│   │   │   │   ├── requests/       # CreateSourceRequest, PatchSourceRequest
│   │   │   │   └── responses/      # SourceResponse, ScrapingRunResponse
│   │   │   ├── interactions/
│   │   │   │   ├── endpoints/      # InteractionEndpoint
│   │   │   │   └── requests/       # CreateInteractionRequest
│   │   │   ├── ai/
│   │   │   │   ├── endpoints/      # AiEndpoint
│   │   │   │   └── responses/      # SummaryResponse, ExplanationResponse
│   │   │   └── mcp/
│   │   │       ├── endpoints/      # McpEndpoint
│   │   │       └── responses/      # McpArticleResponse
│   │   ├── server/                 # Domaine — ne dépend jamais de api.*
│   │   │   ├── articles/
│   │   │   │   ├── controllers/    # ArticleController (@RestController implements ArticleEndpoint)
│   │   │   │   ├── services/       # ArticleService (@Service)
│   │   │   │   ├── repositories/   # ArticleRepository (@Repository)
│   │   │   │   ├── models/         # Article (@Entity)
│   │   │   │   ├── mappers/        # ArticleMapper (MapStruct)
│   │   │   │   └── exceptions/     # ArticleNotFoundException
│   │   │   ├── tags/
│   │   │   │   ├── controllers/    # TagController
│   │   │   │   ├── services/       # TagService
│   │   │   │   ├── repositories/   # TagRepository, TagKeywordRepository
│   │   │   │   ├── models/         # Tag, TagKeyword (@Entity)
│   │   │   │   ├── mappers/        # TagMapper
│   │   │   │   └── exceptions/     # TagNotFoundException
│   │   │   ├── auth/
│   │   │   │   ├── controllers/    # AuthController
│   │   │   │   ├── services/       # AuthService, JwtService
│   │   │   │   ├── repositories/   # UtilisateurRepository
│   │   │   │   ├── models/         # Utilisateur (@Entity), UserPrincipal
│   │   │   │   ├── mappers/        # UserMapper
│   │   │   │   └── config/         # SecurityConfig, JwtAuthFilter
│   │   │   ├── feed/
│   │   │   │   ├── controllers/    # FeedController
│   │   │   │   ├── services/       # FeedService, ScoringService
│   │   │   │   └── mappers/        # FeedMapper
│   │   │   ├── sources/
│   │   │   │   ├── controllers/    # SourceController, ScrapingController
│   │   │   │   ├── services/       # SourceService, ScrapingService, RssParser
│   │   │   │   ├── repositories/   # RssSourceRepository, ScrapingRunRepository
│   │   │   │   ├── models/         # RssSource, ScrapingRun, ScrapingRunSource (@Entity)
│   │   │   │   ├── mappers/        # SourceMapper, ScrapingRunMapper
│   │   │   │   ├── schedulers/     # ScrapingJob (@Scheduled)
│   │   │   │   └── exceptions/     # SourceNotFoundException, ScrapingException
│   │   │   ├── interactions/
│   │   │   │   ├── controllers/    # InteractionController
│   │   │   │   ├── services/       # InteractionService
│   │   │   │   ├── repositories/   # UserInteractionRepository, UserFavoriteTagRepository
│   │   │   │   ├── models/         # UserInteraction, UserFavoriteTag (@Entity)
│   │   │   │   ├── enums/          # InteractionType (READ, SAVED, NOT_INTERESTED)
│   │   │   │   └── mappers/        # InteractionMapper
│   │   │   ├── ai/
│   │   │   │   ├── controllers/    # AiController
│   │   │   │   ├── services/       # AiService, SummaryService, ExplanationService
│   │   │   │   ├── mappers/        # AiMapper
│   │   │   │   └── config/         # ClaudeClientConfig
│   │   │   ├── mcp/
│   │   │   │   ├── controllers/    # McpController
│   │   │   │   ├── services/       # McpService
│   │   │   │   ├── repositories/   # ApiTokenRepository
│   │   │   │   ├── models/         # ApiToken (@Entity)
│   │   │   │   └── config/         # McpAuthFilter
│   │   │   └── common/             # ErrorHandler, PagedResponse, ApiResponse, ArchUnit tests
│   ├── src/main/resources/
│   │   ├── db/migration/           # Flyway V1__*.sql, V2__*.sql, …
│   │   ├── application.yml
│   │   └── application-prod.yml
│   └── Dockerfile
├── frontend/                       # Angular
│   ├── src/app/
│   │   ├── core/                   # AuthService, ApiClient (généré), Guards
│   │   ├── feed/                   # FeedComponent, ArticleCardComponent
│   │   ├── auth/                   # LoginComponent, RegisterComponent
│   │   ├── profile/                # ProfileComponent, EditProfileComponent
│   │   ├── search/                 # SearchComponent
│   │   ├── saved/                  # SavedComponent
│   │   └── admin/                  # AdminArticles, AdminTags, AdminSources, AdminMonitoring
│   └── Dockerfile
├── infra/                          # Terraform
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── .github/workflows/
│   ├── ci-backend.yml              # Test + SonarQube sur PR
│   └── cd.yml                      # Build + push GHCR + deploy sur merge main
├── docker-compose.yml              # Backend + Frontend + PostgreSQL + Redis + Prometheus + Grafana
├── docker-compose.override.yml     # Overrides dev (ports exposés, volumes)
├── .env.example
└── openapi.yaml                    # Spec OpenAPI 3.0 source de vérité
```

### Environnements

| Env | Stack | URL |
|---|---|---|
| Local | Docker Compose | `http://localhost:4200` (frontend) · `http://localhost:8081` (API) |
| CI | GitHub Actions + Testcontainers | — |
| Production | Render ou Railway | URL stable dans README |

### Enveloppe opérationnelle

| Dimension | Choix |
|---|---|
| Backups BDD | Snapshots automatiques Render/Railway (rétention 7 jours) (voir Assumptions — A-4) |
| Scaling | Instance unique en prod (MVP solo — pas de charge multi-instances) |
| SLO informel | Disponibilité best-effort (portfolio, pas production commerciale) |
| Coût Claude API | Surveillé manuellement via tableau de bord Anthropic ; flag `app.ai.tagging.enabled` pour maîtriser Phase 8 |
| Vérification pré-ship | Tests verts CI + couverture ≥ 70 % (OKR-1) + déploiement smoke test URL stable (OKR-3) |

---

## Schéma de base de données

> Toutes les migrations sont gérées par Flyway. Les scripts SQL ci-dessous correspondent aux fichiers `V{n}__*.sql`.

### ERD (entités et relations)

```mermaid
erDiagram
    article ||--o{ article_tag : "taggé par"
    tag ||--o{ article_tag : "associé à"
    tag ||--o{ tag_keyword : "possède"
    rss_source ||--o{ article : "source de"
    scraping_run ||--o{ scraping_run_source : "détaillé par"
    rss_source ||--o{ scraping_run_source : "concernée par"
    utilisateur ||--o{ user_favorite_tag : "a en favori"
    tag ||--o{ user_favorite_tag : "favori de"
    utilisateur ||--o{ user_interaction : "effectue"
    article ||--o{ user_interaction : "sujet de"
```

### Tables

#### `article`

```sql
-- V1__create_articles.sql
CREATE TABLE article (
    id                        BIGSERIAL PRIMARY KEY,
    titre                     VARCHAR(500)  NOT NULL,
    url                       TEXT          NOT NULL,
    description               TEXT,
    nom_source                VARCHAR(255),
    published_at              TIMESTAMPTZ   NOT NULL,
    created_at                TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    reads_count               INT           NOT NULL DEFAULT 0,
    saves_count               INT           NOT NULL DEFAULT 0,
    ai_summary                TEXT,
    ai_summary_generated_at   TIMESTAMPTZ,
    rss_source_id             BIGINT,       -- FK ajoutée en V2 (rss_source créée en V2)
    search_vector             TSVECTOR GENERATED ALWAYS AS (
        to_tsvector('english',
            coalesce(titre, '') || ' ' || coalesce(description, ''))
    ) STORED
);

CREATE UNIQUE INDEX idx_article_url ON article(url);
CREATE INDEX idx_article_published_at ON article(published_at DESC);
CREATE INDEX idx_article_rss_source ON article(rss_source_id);
CREATE INDEX idx_article_search ON article USING GIN(search_vector);
CREATE INDEX idx_article_cold_start ON article(saves_count DESC, reads_count DESC, published_at DESC);
```

**Notes :**
- `url` UNIQUE → déduplication garantie (INV-3)
- `rss_source_id` nullable → articles créés manuellement
- `nom_source` : chaîne libre (affichage) ≠ `rss_source.nom` (source RSS configurée)
- `search_vector` : colonne générée, maintenue automatiquement par PostgreSQL
- `reads_count` / `saves_count` : dénormalisés (AD-11), incrémentés transactionnellement

#### `tag`

```sql
-- V1__create_tags.sql
CREATE TABLE tag (
    id          BIGSERIAL PRIMARY KEY,
    nom         VARCHAR(100) NOT NULL,
    description TEXT,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_tag_nom_lower ON tag(lower(nom));
```

**Note :** Unicité insensible à la casse via index fonctionnel. La contrainte est enforced à l'application via `lower(nom)` avant insertion.

#### `article_tag`

```sql
-- V1__create_article_tags.sql
CREATE TABLE article_tag (
    id          BIGSERIAL   PRIMARY KEY,
    article_id  BIGINT      NOT NULL REFERENCES article(id) ON DELETE CASCADE,
    tag_id      BIGINT      NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    origine     VARCHAR(10) NOT NULL CHECK (origine IN ('MANUAL', 'AUTO', 'AI')),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (article_id, tag_id)
);

CREATE INDEX idx_article_tag_tag ON article_tag(tag_id);
```

**Note (AD-12) :** `id` PK synthétique + contrainte `UNIQUE(article_id, tag_id)` — un article n'a qu'une entrée par tag. L'origine reflète la première assignation.

#### `tag_keyword`

```sql
-- V1__create_tag_keywords.sql
CREATE TABLE tag_keyword (
    id      BIGSERIAL PRIMARY KEY,
    tag_id  BIGINT      NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    keyword VARCHAR(100) NOT NULL,
    UNIQUE (tag_id, keyword)
);

CREATE INDEX idx_tag_keyword_tag ON tag_keyword(tag_id);
```

**Note :** Un mot-clé peut être associé à plusieurs tags (ex: `docker` → `DevOps` ET `Containers`). Unicité par `(tag_id, keyword)` uniquement.

#### `rss_source`

```sql
-- V2__create_rss_sources.sql
CREATE TABLE rss_source (
    id                 BIGSERIAL PRIMARY KEY,
    nom                VARCHAR(255) NOT NULL,
    url                TEXT         NOT NULL,
    frequence_minutes  INT          NOT NULL DEFAULT 60,
    actif              BOOLEAN      NOT NULL DEFAULT TRUE,
    dernier_run_at     TIMESTAMPTZ,
    created_at         TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_rss_source_url ON rss_source(url);

-- Rattachement de la FK article → rss_source (rss_source créée dans cette migration)
ALTER TABLE article
    ADD CONSTRAINT fk_article_rss_source
    FOREIGN KEY (rss_source_id) REFERENCES rss_source(id) ON DELETE SET NULL;
```

#### `scraping_run`

```sql
-- V2__create_scraping_runs.sql
CREATE TABLE scraping_run (
    id               BIGSERIAL   PRIMARY KEY,
    started_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ended_at         TIMESTAMPTZ,
    is_running       BOOLEAN     NOT NULL DEFAULT TRUE,
    statut           VARCHAR(10) NOT NULL DEFAULT 'RUNNING'
                         CHECK (statut IN ('RUNNING', 'OK', 'PARTIEL', 'ECHEC')),
    total_articles   INT         NOT NULL DEFAULT 0,
    total_duplicates INT         NOT NULL DEFAULT 0,
    total_errors     INT         NOT NULL DEFAULT 0
);

CREATE INDEX idx_scraping_run_started ON scraping_run(started_at DESC);
```

**Note :** Un `scraping_run` représente une session de scraping (globale ou ciblée). `is_running = TRUE` → run en cours → frontend désactive les boutons (décision UX #9). `statut` est le statut UX global calculé en fin de run : `OK` (toutes sources SUCCESS), `PARTIEL` (certaines ERROR), `ECHEC` (toutes ERROR ou run interrompu). `statut` ≠ `scraping_run_source.status` : ce dernier est le statut d'avancement *par source*, résolu avant la consolidation globale. Les totaux sont agrégés depuis `scraping_run_source` à la fin du run. La relation avec les sources est Many-to-Many portée par `scraping_run_source` (AD-13).

#### `scraping_run_source`

```sql
-- V2__create_scraping_run_sources.sql
CREATE TABLE scraping_run_source (
    id                 BIGSERIAL PRIMARY KEY,
    run_id             BIGINT       NOT NULL REFERENCES scraping_run(id) ON DELETE CASCADE,
    source_id          BIGINT       REFERENCES rss_source(id) ON DELETE SET NULL,
    articles_ingested  INT          NOT NULL DEFAULT 0,
    duplicates_ignored INT          NOT NULL DEFAULT 0,
    tags_auto_assigned INT          NOT NULL DEFAULT 0,
    tags_ai_assigned   INT          NOT NULL DEFAULT 0,
    duration_ms        BIGINT,
    status             VARCHAR(10)  NOT NULL DEFAULT 'PENDING'
                           CHECK (status IN ('PENDING', 'RUNNING', 'SUCCESS', 'ERROR')),
    error_messages     TEXT[]
);

CREATE INDEX idx_scraping_run_source_run    ON scraping_run_source(run_id);
CREATE INDEX idx_scraping_run_source_source ON scraping_run_source(source_id);
```

**Note :** `error_messages TEXT[]` stocke la liste des messages d'erreur de cette source pour ce run. `List<String>` en Java (pas `Set<String>` — le Set déduplique et masquerait les erreurs répétées, ex. 50 timeouts = 1 seule entrée). Mapping JPA : `@JdbcTypeCode(SqlTypes.ARRAY) @Column(columnDefinition = "text[]")`. `source_id` nullable → la source peut être supprimée après le run. Un run ciblé sur une source crée un `scraping_run` + un seul `scraping_run_source`.

#### `utilisateur`

```sql
-- V3__create_utilisateurs.sql
CREATE TABLE utilisateur (
    id             BIGSERIAL PRIMARY KEY,
    nom_affichage  VARCHAR(100) NOT NULL,
    email          VARCHAR(255) NOT NULL,
    password_hash  VARCHAR(255) NOT NULL,
    role           VARCHAR(10)  NOT NULL DEFAULT 'USER' CHECK (role IN ('USER', 'ADMIN')),
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_utilisateur_email ON utilisateur(lower(email));
```

**Note :** Email unique insensible à la casse. `password_hash` : BCrypt (force 12, voir Assumptions — A-5).

#### `user_favorite_tag`

```sql
-- V3__create_user_favorite_tags.sql
CREATE TABLE user_favorite_tag (
    id         BIGSERIAL   PRIMARY KEY,
    user_id    BIGINT      NOT NULL REFERENCES utilisateur(id) ON DELETE CASCADE,
    tag_id     BIGINT      NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, tag_id)
);
```

#### `user_interaction`

```sql
-- V3__create_user_interactions.sql
CREATE TABLE user_interaction (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT      NOT NULL REFERENCES utilisateur(id) ON DELETE CASCADE,
    article_id  BIGINT      NOT NULL REFERENCES article(id) ON DELETE CASCADE,
    type        VARCHAR(20) NOT NULL CHECK (type IN ('READ', 'SAVED', 'NOT_INTERESTED')),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, article_id, type)
);

CREATE INDEX idx_user_interaction_user_type ON user_interaction(user_id, type);
CREATE INDEX idx_user_interaction_article   ON user_interaction(article_id);
```

**Note :** Idempotence garantie par `UNIQUE(user_id, article_id, type)`. `GET /api/users/me/saved` → `WHERE type = 'SAVED'`. Filtre feed → `WHERE type IN ('READ', 'NOT_INTERESTED')`.

#### `api_token`

```sql
-- V4__create_api_tokens.sql (Phase 8)
CREATE TABLE api_token (
    id          BIGSERIAL PRIMARY KEY,
    token       VARCHAR(255) NOT NULL,
    description VARCHAR(255),
    is_active   BOOLEAN     NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_api_token_token ON api_token(token);
```

### Plan de migration Flyway

| Fichier | Contenu |
|---|---|
| `V1__init_articles_tags.sql` | `article` (sans FK `rss_source_id`), `tag`, `article_tag`, `tag_keyword` |
| `V2__init_sources_scraping.sql` | `rss_source`, `scraping_run`, `scraping_run_source` + `ALTER TABLE article ADD CONSTRAINT fk_article_rss_source` |
| `V3__init_utilisateurs_interactions.sql` | `utilisateur`, `user_favorite_tag`, `user_interaction` |
| `V4__init_api_tokens.sql` | `api_token` (Phase 8) |

---

## Contrats API

> Référence complète de tous les endpoints. Le fichier `openapi.yaml` à la racine du projet est la source de génération du client Angular (INV-5). Ce tableau constitue le contrat narratif ; `openapi.yaml` est le contrat machine.

### Conventions générales

- Base URL : `/api`
- Format : JSON (`Content-Type: application/json`)
- Auth visiteur : aucune
- Auth utilisateur : cookie `access_token` (JWT httpOnly)
- Auth admin : cookie `access_token` + rôle `ADMIN`
- Auth MCP : `Authorization: Bearer <api_token>`
- Codes d'erreur : `400` (validation), `401` (non authentifié), `403` (rôle insuffisant), `404` (resource absente), `409` (conflit unicité), `500` (erreur serveur)

### Schémas partagés (réutilisés dans les réponses)

```yaml
# Extrait OpenAPI — schémas de référence

TagDto:
  type: object
  properties:
    id:           { type: integer, format: int64 }
    nom:          { type: string }
    origine:      { type: string, enum: [MANUAL, AUTO, AI], nullable: true }
    articleCount: { type: integer, nullable: true }
    keywords:     { type: array, items: { type: string }, nullable: true }

ArticleFeedDto:
  type: object
  properties:
    id:            { type: integer, format: int64 }
    titre:         { type: string }
    url:           { type: string }
    description:   { type: string, nullable: true }
    nomSource:     { type: string, nullable: true }
    publishedAt:   { type: string, format: date-time }
    tags:          { type: array, items: { $ref: '#/components/schemas/TagDto' } }
    score:         { type: number, format: double, nullable: true }
    isSaved:       { type: boolean, nullable: true }
    readsCount:    { type: integer }
    savesCount:    { type: integer }
    aiSummary:     { type: string, nullable: true }

FeedResponse:
  type: object
  properties:
    content:  { type: array, items: { $ref: '#/components/schemas/ArticleFeedDto' } }
    hasMore:  { type: boolean }
    offset:   { type: integer }
    limit:    { type: integer }

PagedArticleResponse:
  type: object
  properties:
    content:       { type: array, items: { $ref: '#/components/schemas/ArticleFeedDto' } }
    totalElements: { type: integer, format: int64 }
    totalPages:    { type: integer }
    number:        { type: integer }
    size:          { type: integer }
```

---

### Domaine : Auth

| Méthode | Endpoint | Auth | Résumé |
|---|---|---|---|
| POST | `/api/auth/register` | — | Inscription |
| POST | `/api/auth/login` | — | Connexion |
| POST | `/api/auth/logout` | Utilisateur | Déconnexion |

#### `POST /api/auth/register`

**Request body :**
```json
{
  "nomAffichage": "string (min 2 chars, required)",
  "email": "string (email format, required)",
  "password": "string (min 8 chars, 1 chiffre, required)"
}
```

**Responses :**
- `201 Created` → `UserDto` + `Set-Cookie: access_token`
- `400` → champs invalides
- `409` → email déjà utilisé

#### `POST /api/auth/login`

**Request body :**
```json
{ "email": "string", "password": "string" }
```

**Responses :**
- `200 OK` → `UserDto` + `Set-Cookie: access_token`
- `401` → identifiants incorrects (message générique)

#### `POST /api/auth/logout`

**Responses :**
- `200 OK` + `Set-Cookie: access_token=; Max-Age=0` (cookie expiré)

---

### Domaine : Feed

| Méthode | Endpoint | Auth | Résumé |
|---|---|---|---|
| GET | `/api/feed` | — / Utilisateur | Fil principal (visiteur ou personnalisé) |

#### `GET /api/feed`

**Query params :**

| Param | Type | Défaut | Note |
|---|---|---|---|
| `limit` | integer | 20 | Max 50 |
| `offset` | integer | 0 | — |
| `tags` | array[integer] | — | Filtre OU sur tag IDs |
| `sort` | enum `SCORE\|DATE` | `SCORE` si connecté, `DATE` si visiteur | — |

**Response `200 OK` :**
```json
{
  "content": [ArticleFeedDto],
  "hasMore": true,
  "offset": 0,
  "limit": 20
}
```

**Comportement :**
- Visiteur : tri par `published_at DESC` ; `score = null` ; `isSaved = null`
- Connecté avec historique : tri par score calculé (AD-5) — formule : `score = (nb_tags_favoris_matches × 3) + (nb_tags_historique_matches × 2) + fraîcheur` (fraîcheur : 1.0 si < 24 h, 0.8 si < 48 h, 0.6 si < 7 j, 0.4 si < 30 j, sinon 0.2) ; articles `READ` et `NOT_INTERESTED` exclus
- Connecté cold start (aucune interaction + aucun favori) : tri par `saves_count DESC, reads_count DESC, published_at DESC` (AD-11)

---

### Domaine : Articles

| Méthode | Endpoint | Auth | Résumé |
|---|---|---|---|
| GET | `/api/articles` | Admin | Liste paginée (vue admin) |
| POST | `/api/articles` | Admin | Créer un article |
| GET | `/api/articles/{id}` | — | Détail d'un article |
| PATCH | `/api/articles/{id}` | Admin | Modifier un article |
| DELETE | `/api/articles/{id}` | Admin | Supprimer un article |
| GET | `/api/articles/search` | — | Recherche full-text paginée |
| POST | `/api/articles/{id}/summary` | Utilisateur | Générer résumé IA (Phase 8) |
| GET | `/api/articles/{id}/recommend-explain` | Utilisateur | Explication reco (Phase 8) |

#### `GET /api/articles`

**Query params :** `page` (défaut 0), `size` (défaut 20), `q` (recherche titre), `tags` (array)

**Response `200 OK` :** `PagedArticleResponse`

#### `POST /api/articles`

**Request body :**
```json
{
  "titre": "string (required)",
  "url": "string (required)",
  "publishedAt": "string (date-time, required)",
  "description": "string (nullable)",
  "nomSource": "string (nullable)",
  "tagIds": [1, 2]
}
```

**Responses :** `201 Created` → `ArticleFeedDto` · `400` · `409` (URL déjà existante)

#### `PATCH /api/articles/{id}`

**Request body :**
```json
{
  "titre": "string (nullable)",
  "description": "string (nullable)",
  "nomSource": "string (nullable)",
  "tagIds": [1, 2]
}
```

**Note :** `url` non modifiable (AD-12 — clé métier). `tagIds` remplace entièrement les tags MANUAL de l'article (les tags AUTO/AI sont conservés).

**Responses :** `200 OK` → `ArticleFeedDto` · `404`

#### `DELETE /api/articles/{id}`

**Responses :** `204 No Content` · `404`

#### `GET /api/articles/search`

**Query params :** `q` (required), `page` (défaut 0), `size` (défaut 20)

**Response `200 OK` :** `PagedArticleResponse` avec `totalElements`

#### `POST /api/articles/{id}/summary` _(Phase 8)_

**Comportement :** Si `ai_summary` non null → retourne le cache sans appeler Claude.

**Response `200 OK` :**
```json
{ "articleId": 42, "summary": "string" }
```

**Responses :** `200` · `404` · `503` (Claude indisponible → message d'erreur discret)

#### `GET /api/articles/{id}/recommend-explain` _(Phase 8)_

**Comportement :** Vérifie Redis `explain:{userId}:{articleId}` ; si absent, appelle Claude avec le détail de scoring.

**Response `200 OK` :**
```json
{ "articleId": 42, "explanation": "string (2-3 phrases)" }
```

---

### Domaine : Tags

| Méthode | Endpoint | Auth | Résumé |
|---|---|---|---|
| GET | `/api/tags` | — | Liste tous les tags (avec articleCount) |
| POST | `/api/tags` | Admin | Créer un tag |
| PATCH | `/api/tags/{id}` | Admin | Renommer un tag |
| DELETE | `/api/tags/{id}` | Admin | Supprimer un tag |
| POST | `/api/tags/{id}/keywords` | Admin | Ajouter un ou plusieurs mots-clés |
| DELETE | `/api/tags/{id}/keywords/{keyword}` | Admin | Supprimer un mot-clé (live, sans confirmation) |

#### `GET /api/tags`

**Response `200 OK` :**
```json
[{ "id": 1, "nom": "Java", "articleCount": 42, "keywords": ["spring", "jvm"] }]
```

Triés alphabétiquement.

#### `POST /api/tags`

**Request body :** `{ "nom": "string (required)", "description": "string (nullable)" }`

**Responses :** `201 Created` → `TagDto` · `409` (nom déjà existant)

#### `PATCH /api/tags/{id}`

**Request body :** `{ "nom": "string (required)" }` (renommage uniquement)

**Responses :** `200 OK` → `TagDto` · `404` · `409`

#### `DELETE /api/tags/{id}`

**Comportement :** Désassocie le tag de tous les articles (cascade sur `article_tag`). Ne supprime pas les articles.

**Responses :** `204 No Content` · `404`

#### `POST /api/tags/{id}/keywords`

**Request body :** `{ "keywords": ["spring", "jvm", "aop"] }` — tableau d'au moins 1 élément

**Responses :**
- `201 Created` → liste des mots-clés ajoutés (les doublons existants sont ignorés silencieusement)
- `400` → tableau vide ou format invalide

#### `DELETE /api/tags/{id}/keywords/{keyword}`

**Responses :** `204 No Content` · `404`

---

### Domaine : Sources RSS

| Méthode | Endpoint | Auth | Résumé |
|---|---|---|---|
| GET | `/api/sources` | Admin | Liste des sources + état du run global |
| POST | `/api/sources` | Admin | Ajouter une source |
| PATCH | `/api/sources/{id}` | Admin | Modifier (actif/inactif, nom, fréquence) |
| DELETE | `/api/sources/{id}` | Admin | Supprimer une source |
| GET | `/api/scraping/status` | Admin | État du run en cours |
| POST | `/api/scraping/run` | Admin | Lancer run global |
| POST | `/api/scraping/run/{sourceId}` | Admin | Lancer run sur une source |
| GET | `/api/scraping/runs` | Admin | Historique des runs |
| GET | `/api/admin/stats` | Admin | Métriques stat-cards monitoring |

#### `GET /api/sources`

**Response `200 OK` :**
```json
{
  "sources": [
    {
      "id": 1,
      "nom": "Blog Baeldung",
      "url": "https://feeds.feedburner.com/baeldung",
      "frequenceMinutes": 60,
      "actif": true,
      "dernierRunAt": "2026-12-17T10:00:00Z"
    }
  ]
}
```

#### `POST /api/sources`

**Request body :**
```json
{
  "nom": "string (required)",
  "url": "string (required, format RSS valide)",
  "frequenceMinutes": 60
}
```

**Responses :** `201 Created` → `SourceDto` · `400` (URL invalide ou inaccessible) · `409` (URL déjà existante)

#### `PATCH /api/sources/{id}`

**Request body :**
```json
{
  "actif": true,
  "nom": "string (nullable)",
  "frequenceMinutes": 30
}
```

**Responses :** `200 OK` → `SourceDto` · `404`

#### `DELETE /api/sources/{id}`

**Comportement :** Les articles ingérés depuis cette source sont conservés (`rss_source_id` → NULL via SET NULL).

**Responses :** `204 No Content` · `404`

#### `GET /api/scraping/status`

**Response `200 OK` :**
```json
{ "isRunning": false }
```

#### `POST /api/scraping/run`

**Comportement :** Déclenche le scraping de toutes les sources actives. Asynchrone — retourne immédiatement `202 Accepted`. Bloqué si un run est déjà en cours (`is_running = TRUE`).

**Responses :** `202 Accepted` → `{ "runId": 42 }` · `409` (run déjà en cours)

#### `POST /api/scraping/run/{sourceId}`

**Responses :** `202 Accepted` → `{ "runId": 43 }` · `404` · `409`

#### `GET /api/scraping/runs`

**Query params :** `page` (défaut 0), `size` (défaut 20)

**Response `200 OK` :** `PagedResponse<ScrapingRunDto>` incluant le détail par source (`sources`) pour chaque run.

```json
{
  "content": [
    {
      "id": 42,
      "startedAt": "2026-12-17T10:00:00Z",
      "endedAt": "2026-12-17T10:01:30Z",
      "isRunning": false,
      "totalArticles": 15,
      "totalDuplicates": 3,
      "totalErrors": 1,
      "sources": [
        {
          "id": 1,
          "sourceId": 2,
          "articlesIngested": 15,
          "duplicatesIgnored": 3,
          "tagsAutoAssigned": 4,
          "tagsAiAssigned": 0,
          "durationMs": 1200,
          "status": "SUCCESS",
          "errorMessages": []
        },
        {
          "id": 2,
          "sourceId": 5,
          "articlesIngested": 0,
          "duplicatesIgnored": 0,
          "tagsAutoAssigned": 0,
          "tagsAiAssigned": 0,
          "durationMs": 500,
          "status": "ERROR",
          "errorMessages": ["Connection refused", "Connection refused"]
        }
      ]
    }
  ]
}
```

#### `GET /api/admin/stats`

**Response `200 OK` :**
```json
{
  "totalArticles": 1240,
  "ingestedLast24h": 87,
  "duplicatesLast24h": 12,
  "errorsLast24h": 2
}
```

---

### Domaine : Utilisateurs

| Méthode | Endpoint | Auth | Résumé |
|---|---|---|---|
| GET | `/api/users/me` | Utilisateur | Profil connecté |
| PATCH | `/api/users/me` | Utilisateur | Modifier nom + email |
| POST | `/api/users/me/password` | Utilisateur | Changer le mot de passe |
| GET | `/api/users/me/favorite-tags` | Utilisateur | Liste des tags favoris |
| POST | `/api/users/me/favorite-tags/{tagId}` | Utilisateur | Ajouter un tag favori (live) |
| DELETE | `/api/users/me/favorite-tags/{tagId}` | Utilisateur | Retirer un tag favori (live) |
| GET | `/api/users/me/saved` | Utilisateur | Articles sauvegardés paginés |
| POST | `/api/users/me/saved/{articleId}` | Utilisateur | Sauvegarder un article |
| DELETE | `/api/users/me/saved/{articleId}` | Utilisateur | Retirer un article sauvegardé |

#### `GET /api/users/me`

**Response `200 OK` :**
```json
{
  "id": 1,
  "nomAffichage": "Khalil",
  "email": "khalil@example.com",
  "role": "USER",
  "createdAt": "2026-01-01T00:00:00Z"
}
```

#### `PATCH /api/users/me`

**Request body :**
```json
{ "nomAffichage": "string (nullable)", "email": "string (nullable)" }
```

**Responses :** `200 OK` → `UserDto` · `409` (email déjà utilisé)

#### `POST /api/users/me/password`

**Request body :**
```json
{
  "currentPassword": "string (required)",
  "newPassword": "string (min 8 chars, 1 chiffre, required)"
}
```

**Responses :** `200 OK` · `400` (nouveau mot de passe invalide) · `401` (mot de passe actuel incorrect)

#### `GET /api/users/me/favorite-tags`

**Response `200 OK` :** `TagDto[]`

#### `POST /api/users/me/favorite-tags/{tagId}`

**Comportement :** Idempotent — pas d'erreur si déjà en favori.

**Responses :** `201 Created` · `404` (tag inexistant)

**Effet secondaire :** Invalide `feed:scores:{userId}` dans Redis.

#### `DELETE /api/users/me/favorite-tags/{tagId}`

**Responses :** `204 No Content` · `404`

**Effet secondaire :** Invalide `feed:scores:{userId}` dans Redis.

#### `GET /api/users/me/saved`

**Query params :** `page` (défaut 0), `size` (défaut 20)

**Response `200 OK` :** `PagedArticleResponse` trié par `created_at DESC` de `user_interaction`.

#### `POST /api/users/me/saved/{articleId}`

**Comportement :** Insère `user_interaction(type=SAVED)` — idempotent.

**Responses :** `201 Created` · `404` (article inexistant)

**Effets secondaires :** Incrémente `article.saves_count`. Invalide `feed:scores:{userId}`.

#### `DELETE /api/users/me/saved/{articleId}`

**Comportement :** Supprime `user_interaction(type=SAVED)`.

**Responses :** `204 No Content` · `404`

**Effets secondaires :** Décrémente `article.saves_count`. Invalide `feed:scores:{userId}`.

---

### Domaine : Interactions

| Méthode | Endpoint | Auth | Résumé |
|---|---|---|---|
| POST | `/api/users/me/interactions` | Utilisateur | Enregistrer READ ou NOT_INTERESTED |

#### `POST /api/users/me/interactions`

**Request body :**
```json
{
  "articleId": 42,
  "type": "READ"
}
```

`type` : `READ` ou `NOT_INTERESTED` uniquement (SAVED passe par `/api/users/me/saved`).

**Comportement :** Idempotent — `ON CONFLICT DO NOTHING` via contrainte UNIQUE.

**Responses :** `201 Created` · `404` (article inexistant)

**Effets secondaires :**
- `READ` → incrémente `article.reads_count`
- Tous types → invalide `feed:scores:{userId}` dans Redis

---

### Domaine : MCP _(Phase 8)_

| Outil MCP | Paramètres | Description |
|---|---|---|
| `search_articles` | `query: string`, `tags: string[]`, `limit: int` | Recherche d'articles |
| `get_feed` | `userId: int`, `limit: int` | Fil personnalisé d'un utilisateur |
| `get_article` | `articleId: int` | Détail d'un article |
| `save_article` | `userId: int`, `articleId: int` | Sauvegarder un article |

**Auth :** `Authorization: Bearer <api_token>` vérifié sur table `api_token` (`is_active = TRUE`).

Le serveur MCP réutilise les services Java internes — pas de logique dupliquée.

---

## Carte des capacités

| Phase | Capacité | Module(s) | ADs applicables |
|---|---|---|---|
| **1** | CRUD articles + tags manuels + CI GitHub Actions + Docker multi-stage | Articles, Tags, Infra | AD-1, AD-6, OKR-1/2, INV-1 |
| **2** | Ingestion RSS + déduplication + monitoring Prometheus/Grafana | Sources, Infra | AD-1, AD-13, INV-3 |
| **3** | Tagging automatique par mots-clés | Tags, Sources | AD-12 |
| **4** | Auth JWT + profils + favoris | Auth, Utilisateurs, Interactions | AD-2, AD-10 |
| **5** | Scoring + interactions + cold start | Feed, Interactions | AD-3, AD-4, AD-11 |
| **6** | Cache Redis + pagination + full-text | Feed, Articles | AD-5, AD-6 |
| **7** | Déploiement prod + IaC Terraform | Infra | OKR-3 |
| **8** | Résumé IA + tagging IA + explication + MCP | IA, MCP | AD-7, AD-8, AD-9 |

---

## Décisions explicitement différées

| Décision | Propriétaire | Déclencheur |
|---|---|---|
| Modèle Claude exact par cas d'usage | Phase 8 build | Benchmarking qualité/coût lors de l'implémentation IA |
| TTL exact des cookies JWT (24 h assumé) | Phase 4 build | Tests utilisateur + retour sécurité |
| Fréquence globale de scraping (60 min assumé) | Phase 2 build | Paramètre `app.scraping.frequence-minutes` dans `application.yml` |
| Nombre exact d'articles par page par défaut (20 assumé) | Phase 5 build | Peut être rendu configurable via param `size` |
| Strategy d'incrémentation de `reads_count` / `saves_count` | Phase 5 build | Transactionnel synchrone vs job batch asynchrone (synchrone recommandé pour le MVP) |
| Révocation JWT (AF-07) | Amélioration future | Besoin de sécurité post-MVP |
| Mot de passe oublié (AF-03) | Amélioration future | Intégration service e-mail |
| Elasticsearch (AF-05) | Amélioration future | Montée en charge ou besoin de fuzzy search |
| Protection anti-brute-force login (AF-06) | Amélioration future | Compteur Redis par IP |
| Cap de dépense journalier Claude API | Phase 8 | Si utilisation en production active au-delà du portfolio |

---

## Questions ouvertes

| # | Question | Concerne | Qui peut répondre |
|---|---|---|---|
| OQ-1 | Le scraping RSS doit-il tourner dans le thread Spring Boot principal (via `@Scheduled`) ou dans un thread séparé / job Quartz ? Pour le MVP, `@Scheduled` asynchrone (`@Async`) est suffisant. | Phase 2 | Phase 2 build |
| OQ-2 | L'explication de recommandation (US-60) — le TTL Redis de 24 h est-il adapté ? Si l'utilisateur change ses favoris, l'explication en cache devient incohérente. Option : inclure le changement de favoris dans l'invalidation du cache `explain:*`. | Phase 8 | Phase 8 build |

---

## Hypothèses

Inférences non confirmées par l'utilisateur. À valider avant la phase concernée.

| ID | Assumption | Concerne | Revisiter |
|---|---|---|---|
| A-1 | Timeout sur appel Claude API : 10 s | AI boundaries | Phase 8 — ajuster si latence observée |
| A-2 | Dépense Claude API surveillée manuellement (pas de cap code) | AI boundaries | Phase 8 — ajouter un compteur Redis si besoin |
| A-3 | Modèles par défaut : Haiku pour tagging/résumé, Sonnet pour explication | Stack IA | Phase 8 — benchmarker qualité/coût avant de fixer |
| A-4 | Backups BDD : snapshots Render/Railway rétention 7 jours | Opérations | Avant déploiement prod (Phase 7) |
| A-5 | BCrypt force 12 pour le hachage des mots de passe | Schéma BD | Phase 4 — peut être réduit à 10 si latence gênante |
