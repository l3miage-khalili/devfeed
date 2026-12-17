# Brief Produit — DevFeed

**Auteur :** Mary (Business Analyst)  
**Date :** 2026-12-17  
**Statut :** Finalisé — prêt pour Sally (UX Designer) → Winston (Architecte) → Sofia (PO)

---

## Contexte et problème

Jeune diplômé M2 MIAGE (Toulouse, promo 2026) en recherche de CDI ingénieur logiciel / full-stack en France. Le marché exige des profils couvrant backend, frontend, DevOps et IA. Ce projet personnel est conçu pour démontrer ces quatre dimensions sur CV et GitHub.

---

## Utilisateurs cibles

| Acteur | Rôle dans la plateforme |
|---|---|
| **Visiteur** | Consulte les articles publics, filtre par tags, recherche |
| **Utilisateur** | Compte personnel, fil personnalisé, sauvegarde, interactions |
| **Administrateur** | Gère les sources RSS, les tags, les règles de tagging ; consulte les métriques |
| **Développeur / Agent IA** | Interagit avec DevFeed via le connecteur MCP (Phase 8) |

---

## Solution

Plateforme de veille technologique qui :
1. Agrège automatiquement des articles depuis des flux RSS configurables
2. Les catégorise par tags (manuellement, par mots-clés, puis par IA)
3. Propose à chaque utilisateur un fil personnalisé via un algorithme de scoring pondéré (tags favoris × 3 + similarité historique × 2 + fraîcheur × 1)
4. Expose ses fonctionnalités à des agents IA via un connecteur MCP

---

## Périmètre — 8 phases

| Phase | Capacité clé |
|---|---|
| 1 | CRUD articles + tags manuels, affichage simple |
| 2 | Ingestion RSS automatique + déduplication par URL |
| 3 | Tagging automatique par mots-clés |
| 4 | Authentification JWT (cookie httpOnly) + profils + rôles |
| 5 | Algorithme de recommandation + tracking interactions + cold start |
| 6 | Cache Redis, pagination, recherche full-text PostgreSQL |
| 7 | CI/CD GitHub Actions, Docker multi-stage, monitoring Prometheus/Grafana, Terraform |
| 8 | Résumés IA (Claude API), tagging IA, explication de recommandation, serveur MCP |

**61 user stories** détaillées avec critères d'acceptation dans `docs/expression-du-besoin.md`.

---

## Hors scope (MVP)

- Application mobile
- Notifications push / alertes e-mail sur nouveaux articles
- Partage social d'articles
- Réinitialisation de mot de passe (AF-03)
- Suppression de compte RGPD (AF-04)
- Elasticsearch (AF-05)
- Protection anti-brute-force login (AF-06) — adressée en amélioration future
- Révocation JWT server-side (AF-07) — adressée en amélioration future

---

## Stack technique retenue

| Couche | Choix |
|---|---|
| Backend | Java 21, Spring Boot 3.3.x, Spring Security (JWT httpOnly), Spring Data JPA, Flyway |
| Frontend | Angular 21, standalone components, Signals, client HTTP généré via openapi-generator |
| Base de données | PostgreSQL (full-text search natif) |
| Cache | Redis (scores de recommandation, TTL 1h) |
| IA | Claude API (Anthropic SDK Java), prompt caching |
| MCP | Serveur MCP exposant `search_articles`, `get_feed`, `get_article`, `save_article` |
| DevOps | Docker multi-stage, Docker Compose, GitHub Actions CI/CD, GHCR, Render/Railway, Terraform (IaC) |
| Qualité | JUnit 5, Mockito, Testcontainers, SonarQube, Prometheus/Grafana |

---

## Critères de succès (portfolio)

- Application déployée et accessible via une URL stable documentée dans le README
- Pipeline CI/CD vert visible sur GitHub (badge)
- Couverture de tests ≥ 70 % (badge SonarQube)
- Historique GitHub propre : Conventional Commits, PRs systématiques, issues fermées au fur et à mesure
- Démonstration fonctionnelle du fil personnalisé + résumé IA + connecteur MCP

---

## Workflow agents (projet solo)

| Étape | Agent | Livrable attendu |
|---|---|---|
| 1 ✅ | **Mary** (BA) | Brief + expression du besoin + diagramme de classes validé |
| 2 | **Sally** (UX) | DESIGN.md tokens, flows utilisateur, wireframes Angular |
| 3 | **Winston** (Architecte) | Schéma BD complet, contrats API (informés par les specs UX) |
| 4 | **Sofia** (PO) | Backlog organisé en épics et stories prêtes à builder |
| 5 | **bmad-build** | Construction itérative story par story |

> Sally avant Winston : les décisions UX (infinite scroll, carte article, dashboard) déterminent directement les contrats d'API et la stratégie de pagination que Winston doit concevoir.

---

## Documents de référence

- `docs/sujet.md` — Brief technique complet (stack, phases, bonnes pratiques GitHub)
- `docs/expression-du-besoin.md` — 61 user stories avec critères d'acceptation (Phases 1–8)
- `docs/modelisation/devfeed.drawio.png` — Diagramme de classes (entités métier validées)
