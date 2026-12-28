---
tracker_id: ""
id: 1
type: story
title: "API CRUD articles + tags + CI"
parent: "epic-crud-ci"
covers: [E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-04, E01-REQ-05, E01-REQ-06, E01-REQ-07, E01-REQ-08, E01-REQ-09, E01-REQ-10, E01-REQ-11, E01-REQ-12, E01-REQ-13, E01-REQ-14, E01-REQ-16]
okrs: [OKR-1, OKR-2, OKR-4]
invariants: [INV-1, INV-3, INV-4, INV-5]
context:
  - _bmad-output/architecture-devfeed.md
after: []
refined: true
hitl: true
risk: medium
---

# API CRUD articles + tags + CI

## Description

Implémente les migrations Flyway V1, les endpoints CRUD articles et tags conformes à openapi.yaml, le Dockerfile backend multi-stage et le pipeline CI GitHub Actions. Un administrateur accède à l'API sans authentification (Auth différée à CAP-4). La personne configure le dépôt GitHub et vérifie que le pipeline CI passe au vert.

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
- **E01-REQ-16 — CI backend :** Le pipeline CI shall exécuter les tests unitaires backend et signaler le résultat sur chaque pull request GitHub.

## Invariants & Limites

- Binding invariants : `INV-1` (pas de secrets versionnés), `INV-3` (URL article unique → 409), `INV-4` (Flyway gère le schéma), `INV-5` (openapi.yaml source de vérité pour le client Angular)
- Doit laisser intacte : toute configuration Docker Compose existante.
- Les endpoints admin ne sont pas sécurisés par JWT dans cette story (Decision 2026-12-28).

## Vérification

| Cas / ID | Entrée / Condition | Sortie observable attendue | Méthode |
|---|---|---|---|
| E01-REQ-01 | POST /api/articles `{titre, url, publishedAt}` valides | 201 + ArticleFeedDto avec `id` et `tags: []` | Test d'intégration (Testcontainers) |
| E01-REQ-02 | POST /api/articles avec URL déjà en base | 409 + enveloppe d'erreur ; aucun article créé | Test d'intégration négatif |
| E01-REQ-03 | GET /api/articles?page=0&size=20 | 200 + `{ content, totalElements, totalPages }` | Test d'intégration |
| E01-REQ-04 | GET /api/articles/{id} existant | 200 + ArticleFeedDto complet | Test d'intégration |
| E01-REQ-04 | GET /api/articles/{id} inexistant | 404 + enveloppe d'erreur | Test d'intégration négatif |
| E01-REQ-05 | PATCH /api/articles/{id} `{titre: "Nouveau"}` | 200 + ArticleFeedDto avec titre mis à jour | Test d'intégration |
| E01-REQ-06 | DELETE /api/articles/{id} existant | 204 ; GET /api/articles/{id} → 404 | Test d'intégration |
| E01-REQ-07 | POST /api/tags `{nom: "Java"}` | 201 + TagDto avec `id` | Test d'intégration |
| E01-REQ-08 | POST /api/tags `{nom: "java"}` (doublon casse) | 409 | Test d'intégration négatif |
| E01-REQ-09 | GET /api/tags avec 3 tags créés | 200 + liste triée alphabétiquement avec `articleCount` | Test d'intégration |
| E01-REQ-10 | PATCH /api/tags/{id} `{nom: "Kotlin"}` | 200 + TagDto renommé | Test d'intégration |
| E01-REQ-11 | DELETE /api/tags/{id} associé à un article | 204 ; article-tag supprimé | Test d'intégration |
| E01-REQ-12 | POST /api/tags/{id}/keywords `{keywords: ["spring","spring"]}` | 201 ; un seul mot-clé ajouté | Test d'intégration |
| E01-REQ-13 | DELETE /api/tags/{id}/keywords/spring | 204 | Test d'intégration |
| E01-REQ-14 | `docker build -f backend/Dockerfile backend/` | Image construite sans erreur | CLI Docker |
| E01-REQ-16 | Ouverture d'une pull request sur GitHub | CI pipeline vert (✓ tests) dans l'interface GitHub | GitHub Actions (HITL) |

Vérifier : `POST /api/articles` → 201 en local avec PostgreSQL via Docker Compose ; pipeline CI vert sur GitHub ; `openapi.yaml` présent à la racine.

## Références

- parent — _bmad-output/initiative-devfeed/tickets/epic-crud-ci/epic-crud-ci.md, section Requirements
- architecture — _bmad-output/architecture-devfeed.md, sections Schéma de base de données (V1), Contrats API (Articles, Tags), Conventions de cohérence

## Notes

- HITL : la personne pousse la PR sur GitHub et vérifie que le pipeline CI passe au vert (E01-REQ-16).
- Assumption: Le Dockerfile backend multi-stage existant (`backend/Dockerfile`) couvre E01-REQ-14 — à confirmer que le build CI l'utilise.
