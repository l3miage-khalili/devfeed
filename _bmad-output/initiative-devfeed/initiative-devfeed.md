---
tracker_id: ""
type: initiative
title: "DevFeed — Plateforme de veille technologique personnalisée"
parent: ""
covers: []
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-5]
sources:
  - _bmad-output/architecture-devfeed.md
  - _bmad-output/brief-devfeed.md
  - docs/expression-du-besoin.md
companions:
  - _bmad-output/architecture-devfeed.md
after: []
risk: medium
---

# DevFeed — Plateforme de veille technologique personnalisée

## Description

DevFeed est une plateforme de veille technologique solo construite comme projet de portfolio CV. Elle ingère des flux RSS, recommande des articles par scoring personnalisé, et expose un connecteur MCP pour agents IA. L'initiative couvre huit phases allant du CRUD de base au déploiement production avec fonctionnalités IA.

## Résultat visé

Un développeur solo dispose d'une plateforme de veille technologique déployée en production avec fil personnalisé, ingestion RSS automatique et connecteur MCP, démontrable lors d'entretiens de recrutement.

## OKRs

| ID | Mesure | Passable | Good | Comment mesurer | Épics concernés |
|---|---|---|---|---|---|
| OKR-1 | Couverture de tests | ≥ 60 % | ≥ 70 % | Rapport Maven Jacoco / couverture CI | CAP-1 à CAP-8 |
| OKR-2 | Pipeline CI/CD | Vert sur GitHub | Badge affiché dans README | Statut GitHub Actions | CAP-1 |
| OKR-3 | Déploiement | URL stable accessible | HTTPS + domaine stable | Smoke test URL post-déploiement | CAP-7 |
| OKR-4 | Historique GitHub | Conventional Commits + PRs | Issues fermées au fur et à mesure | Revue dépôt GitHub | CAP-1 à CAP-8 |
| OKR-5 | Démo fonctionnelle | Fil personnalisé + résumé IA | + Connecteur MCP opérationnel | Démo manuelle en entretien | CAP-5, CAP-8 |

## Capacités

| ID | Capacité | Épic | OKRs déplacés |
|---|---|---|---|
| CAP-1 | CRUD articles + tags manuels + CI GitHub Actions + Docker multi-stage | epic-crud-ci | OKR-1, OKR-2, OKR-4 |
| CAP-2 | Ingestion RSS + déduplication + monitoring Prometheus/Grafana | epic-rss-monitoring | OKR-1, OKR-4 |
| CAP-3 | Tagging automatique par mots-clés | epic-tagging-auto | OKR-1, OKR-4 |
| CAP-4 | Auth JWT + profils + favoris | epic-auth-profils | OKR-1, OKR-4 |
| CAP-5 | Scoring + interactions + cold start | epic-scoring-interactions | OKR-1, OKR-4, OKR-5 |
| CAP-6 | Cache Redis + pagination + full-text search | epic-cache-search | OKR-1, OKR-4 |
| CAP-7 | Déploiement prod + IaC Terraform | epic-deploiement-prod | OKR-3, OKR-4 |
| CAP-8 | Résumé IA + tagging IA + explication reco + connecteur MCP | epic-ia-mcp | OKR-1, OKR-4, OKR-5 |

## Invariants

- **INV-1 — Pas de secrets versionnés :** Le système shall ne jamais versionner de secrets — les variables d'environnement sont l'unique vecteur ; `.env` n'est pas commité, `.env.example` l'est.
- **INV-2 — JWT httpOnly exclusivement :** Le système shall stocker le JWT exclusivement dans un cookie `httpOnly` ; jamais dans le body, jamais dans `localStorage`.
- **INV-3 — URL d'article unique :** IF une URL d'article existe déjà en base, THEN le système shall rejeter silencieusement l'insertion (doublon ignoré).
- **INV-4 — Flyway gère le schéma :** Le système shall déléguer exclusivement à Flyway tous les changements de schéma de base de données (`spring.jpa.hibernate.ddl-auto=validate` ou `none` en production).
- **INV-5 — OpenAPI source de vérité :** Le système shall utiliser la spec OpenAPI 3.0 comme unique source de vérité pour le client HTTP Angular, générée via `openapi-generator`.

## Terminé quand

- La couverture de tests est ≥ 70 % (OKR-1 Good) vérifiée par le rapport CI.
- Le pipeline CI/CD affiche un badge vert dans le README (OKR-2 Good).
- Une URL stable HTTPS est accessible en production (OKR-3 Good).
- Le fil personnalisé fonctionne et un résumé IA est affiché sur un article (OKR-5 Passable).
- Le connecteur MCP répond à `search_articles` et `get_feed` en production (OKR-5 Good).

## Limites

- Non-goal : Architecture microservices — un seul processus Spring Boot (AD-1).
- Non-goal : Révocation JWT server-side (AF-07) — TTL cookie 24 h uniquement pour le MVP.
- Non-goal : Elasticsearch — full-text PostgreSQL tsvector uniquement (AD-6, AF-05).
- Non-goal : Réinitialisation de mot de passe (AF-03) — aucune intégration service e-mail.
- Non-goal : Protection anti-brute-force login (AF-06) — différée post-MVP.
- Non-goal : Cap automatique de dépense Claude API — surveillance manuelle via tableau de bord Anthropic.

## Références

- architecture — _bmad-output/architecture-devfeed.md (schéma BD, contrats API, ADs)
- source — _bmad-output/brief-devfeed.md
- source — docs/expression-du-besoin.md

## Notes

- Open question: OQ-1 — Le scraping RSS tourne-t-il dans `@Scheduled` asynchrone (`@Async`) ou dans un thread Quartz ? (concerne CAP-2 build)
- Open question: OQ-2 — Le TTL Redis de 24 h pour `explain:{userId}:{articleId}` est-il adapté si l'utilisateur change ses favoris ? Option : inclure le changement de favoris dans l'invalidation. (concerne CAP-8 build)
- Assumption: A-1 — Timeout sur appel Claude API : 10 s (à ajuster Phase 8 si latence observée).
- Assumption: A-2 — Dépense Claude API surveillée manuellement ; pas de cap automatique en code.
- Assumption: A-3 — Modèles par défaut : Haiku pour tagging/résumé, Sonnet pour explication.
- Assumption: A-4 — Backups BDD : snapshots Render/Railway rétention 7 jours (à valider avant Phase 7).
- Assumption: A-5 — BCrypt force 12 pour le hachage des mots de passe (peut être réduit à 10 si latence gênante en Phase 4).
