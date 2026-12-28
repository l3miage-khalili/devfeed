---
tracker_id: ""
type: epic
title: "CRUD articles + tags manuels + CI/CD + Docker"
parent: "initiative-devfeed"
covers: [CAP-1]
okrs: [OKR-1, OKR-2, OKR-4]
invariants: [INV-1, INV-3, INV-4, INV-5]
sources:
  - _bmad-output/architecture-devfeed.md
companions:
  - _bmad-output/architecture-devfeed.md
after: []
refined: true
risk: medium
---

# CRUD articles + tags manuels + CI/CD + Docker

## Description

Un administrateur crée, modifie et supprime des articles et des tags via l'API REST ; les migrations Flyway V1 initialisent le schéma ; le pipeline CI GitHub Actions est vert et les images Docker multi-stage sont produites. L'interface admin Angular générée depuis openapi.yaml permet la gestion des articles et des tags depuis le navigateur.

## Résultat visé

Un administrateur dispose d'une API CRUD complète pour articles et tags avec CI vert, images Docker prêtes, et interface admin Angular opérationnelle.

## OKRs

| ID | Mesure | Passable | Good | Comment mesurer | Stories |
|---|---|---|---|---|---|
| OKR-1 | Couverture de tests | ≥ 60 % | ≥ 70 % | Rapport Jacoco CI | S1 |
| OKR-2 | Pipeline CI/CD | Vert sur GitHub | Badge dans README | Statut GitHub Actions | S1 |
| OKR-4 | Historique GitHub | Conventional Commits + PRs | Issues fermées | Revue dépôt | S1, S2 |

## Invariants

- **INV-1 — Pas de secrets versionnés :** Le système shall ne jamais versionner de secrets — les variables d'environnement sont l'unique vecteur.
- **INV-3 — URL d'article unique :** IF une URL d'article existe déjà en base, THEN le système shall retourner 409 sans créer de doublon.
- **INV-4 — Flyway gère le schéma :** Le système shall déléguer exclusivement à Flyway tous les changements de schéma de base de données.
- **INV-5 — OpenAPI source de vérité :** Le système shall utiliser openapi.yaml comme unique source de vérité pour le client HTTP Angular, généré via openapi-generator.

## Requirements

- **E01-REQ-01 — Article créé :** Le système shall persister un nouvel article et retourner 201 avec ArticleFeedDto quand un ADMIN POSTe sur `/api/articles` avec titre, url et publishedAt valides.
- **E01-REQ-02 — Article doublon rejeté :** IF l'URL de l'article POSTé existe déjà, THEN le système shall retourner 409 sans créer de doublon.
- **E01-REQ-03 — Articles listés :** Le système shall retourner une liste paginée d'ArticleFeedDto quand un ADMIN GETe `/api/articles` avec page et size.
- **E01-REQ-04 — Article consulté :** Le système shall retourner un ArticleFeedDto quand tout client GETe `/api/articles/{id}`.
- **E01-REQ-05 — Article modifié :** Le système shall mettre à jour titre, description, nomSource et tagIds MANUAL quand un ADMIN PATCHe `/api/articles/{id}`.
- **E01-REQ-06 — Article supprimé :** Le système shall supprimer l'article et retourner 204 quand un ADMIN DELETEe `/api/articles/{id}`.
- **E01-REQ-07 — Tag créé :** Le système shall persister un nouveau tag et retourner 201 avec TagDto quand un ADMIN POSTe sur `/api/tags` avec un nom valide.
- **E01-REQ-08 — Tag doublon rejeté :** IF un tag de même nom (insensible à la casse) existe déjà, THEN le système shall retourner 409.
- **E01-REQ-09 — Tags listés :** Le système shall retourner la liste triée alphabétiquement de tous les TagDto avec articleCount quand tout client GETe `/api/tags`.
- **E01-REQ-10 — Tag renommé :** Le système shall renommer le tag quand un ADMIN PATCHe `/api/tags/{id}` avec un nouveau nom.
- **E01-REQ-11 — Tag supprimé :** Le système shall supprimer le tag et désassocier tous ses articles quand un ADMIN DELETEe `/api/tags/{id}`.
- **E01-REQ-12 — Mots-clés ajoutés :** Le système shall ajouter les mots-clés fournis à un tag quand un ADMIN POSTe sur `/api/tags/{id}/keywords`, en ignorant silencieusement les doublons.
- **E01-REQ-13 — Mot-clé supprimé :** Le système shall supprimer un mot-clé d'un tag quand un ADMIN DELETEe `/api/tags/{id}/keywords/{keyword}`.
- **E01-REQ-14 — Image backend :** Le système shall produire une image Docker multi-stage prête pour la production pour le service backend.
- **E01-REQ-15 — Image frontend :** Le système shall produire une image Docker multi-stage prête pour la production pour le service frontend.
- **E01-REQ-16 — CI backend :** Le pipeline CI shall exécuter les tests unitaires backend et signaler le résultat sur chaque pull request GitHub.
- **E01-REQ-17 — Client Angular généré :** Le système shall générer le client HTTP Angular depuis openapi.yaml via openapi-generator-cli à chaque build frontend.
- **E01-REQ-18 — UI admin articles :** Le système shall afficher une liste paginée d'articles avec les actions créer, modifier et supprimer dans l'interface admin.
- **E01-REQ-19 — UI admin tags :** Le système shall afficher une liste de tags avec les actions créer, renommer, supprimer et gérer les mots-clés dans l'interface admin.

## Story Coverage Matrix

| Story | Tranche verticale | Exigences couvertes | Invariants liants | OKRs déplacés |
|---|---|---|---|---|
| S1 — API CRUD articles + tags + CI | Backend Spring Boot, DB migrations V1, openapi.yaml, Docker backend, CI GitHub Actions | E01-REQ-01 à E01-REQ-14, E01-REQ-16 | INV-1, INV-3, INV-4, INV-5 | OKR-1, OKR-2, OKR-4 |
| S2 — Interface admin Angular | Dockerfile prod frontend, client openapi-generator, AdminArticles, AdminTags | E01-REQ-15, E01-REQ-17, E01-REQ-18, E01-REQ-19 | INV-5 | OKR-1, OKR-4 |

## Terminé quand

- Couverture de tests backend ≥ 70 % (OKR-1 Good) vérifiée par le rapport Jacoco CI.
- Pipeline CI vert sur GitHub avec badge dans README (OKR-2 Good).
- `POST /api/articles` → 201 et `DELETE /api/tags/{id}` → 204 en local avec PostgreSQL.
- Interface admin Angular : admin crée un article et un tag depuis le navigateur et les voit dans leur liste respective.

## Limites

- Non-goal : endpoint de recherche full-text (`GET /api/articles/search`) — appartient à CAP-6 (epic-cache-search).
- Non-goal : sécurisation JWT des routes admin — les endpoints Admin sont accessibles sans authentification dans cet épic ; CAP-4 appliquera Spring Security et les rôles.
- Touch point : PostgreSQL 17 — base de données utilisée par Flyway V1 ; owner: docker-compose.
- Touch point : Redis — non utilisé dans cet épic.

## Références

- parent — _bmad-output/initiative-devfeed/initiative-devfeed.md, section Capacités
- architecture — _bmad-output/architecture-devfeed.md, sections Schéma de base de données (V1), Contrats API (Articles, Tags)

## Notes

- Decision (2026-12-28) : Les endpoints marqués Admin dans l'architecture ne sont pas sécurisés par JWT dans cet épic — toute requête y a accès. CAP-4 appliquera Spring Security et les rôles ADMIN.
- Assumption: A-5 — BCrypt force 12 non applicable ici (Auth absente de cet épic).
