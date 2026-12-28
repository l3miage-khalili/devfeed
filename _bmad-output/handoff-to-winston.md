# Handoff pour Winston — Architecte DevFeed

**De :** Sally (UX Designer)  
**Pour :** Winston (Architecte)  
**Date :** 2026-12-17  
**Statut :** Prêt à démarrer — étape 3/5 du workflow agents

---

## Ce qui a été fait avant toi

| Étape | Agent | Livrable | Localisation |
|---|---|---|---|
| 1 ✅ | **Mary** (BA) | Brief produit + 61 user stories + diagramme de classes | `_bmad-output/brief-devfeed.md`, `docs/expression-du-besoin.md`, `docs/modelisation/devfeed.drawio.png` |
| 2 ✅ | **Sally** (UX) | Wireframes HTML (14 écrans) + contrat comportemental EXPERIENCE.md | `docs/design/mockup.html`, `docs/design/EXPERIENCE.md` |

---

## Ce que tu dois produire

1. **Schéma de base de données complet** — toutes les tables, colonnes, types, contraintes, index, avec justifications
2. **Contrats API REST** — tous les endpoints organisés par domaine, avec request/response bodies, codes HTTP, règles d'autorisation
3. **Décisions d'architecture** — stratégie de cache Redis, pagination, gestion du scoring, authentification JWT

**Livrable attendu :** un fichier `_bmad-output/architecture-devfeed.md` qui servira de référence à Sofia (PO) pour le découpage en stories, puis à l'agent build pour l'implémentation.

---

## Stack imposée (ne pas remettre en question)

| Couche | Choix |
|---|---|
| Backend | Java 21, Spring Boot 3.3.x, Spring Security (JWT httpOnly), Spring Data JPA, Flyway |
| BDD | PostgreSQL 17 (full-text search natif avec tsvector) |
| Cache | Redis 7 (scores de recommandation, TTL 1h) |
| IA | Claude API (Anthropic SDK Java) |
| Frontend | Angular 21 — génère son client HTTP via openapi-generator depuis le contrat OpenAPI que tu vas produire |

---

## Décisions UX avec impact direct sur BD et API

Les décisions ci-dessous ont été arrêtées côté UX. Elles contraignent directement tes choix de modélisation et de contrat.

### 1. Origine des tags : trois valeurs

L'UX distingue visuellement les tags ✦ auto (violet) des tags manuels (bleu). La Phase 8 ajoute l'origine `AI`.  
→ La table de jointure `article_tag` doit porter une colonne `origine` : enum `MANUAL | AUTO | AI`

### 2. Infinite scroll sur le fil (visiteur et connecté)

Les deux fils utilisent l'infinite scroll, **pas de pagination par page**.  
→ L'endpoint `GET /api/feed` doit supporter une pagination par **curseur** (ou offset + limit), retourner un champ `hasMore` ou `nextCursor`, et exclure les articles déjà lus + "pas intéressé" de l'utilisateur connecté.

### 3. Score de recommandation visible sur chaque article

Le score (ex. `8.4`) est affiché directement sur la card dans le fil.  
→ `GET /api/feed` doit retourner le score calculé **dans la réponse** pour chaque article (pas un appel séparé). Redis cache ce score par `(userId, articleId)`, TTL 1h.

### 4. "Pas intéressé" : exclusion immédiate

Cliquer "Pas intéressé" retire la card du fil instantanément côté client et doit exclure l'article des appels suivants.  
→ Table d'interactions utilisateur avec `type` : enum `READ | SAVED | NOT_INTERESTED`. Les articles avec `NOT_INTERESTED` sont filtrés dans `GET /api/feed` pour cet utilisateur.

### 5. Sauvegarde : état bouton reflète la réalité

Le bouton "Sauvegardé" change d'état visuellement sans rechargement. L'état initial du bouton doit être connu à l'affichage du fil.  
→ `GET /api/feed` doit retourner `isSaved: boolean` par article pour l'utilisateur connecté (ou null pour visiteur).

### 6. Profil : vue séparée de la modification

La page `/profil` est lecture seule, `/profil/modifier` porte les formulaires. Deux sections indépendantes : infos personnelles + mot de passe.  
→ Deux endpoints distincts : `PATCH /api/users/me` (nom + email) et `POST /api/users/me/password` (changement mot de passe avec vérification de l'ancien).

### 7. Tags favoris : PATCH live (pas de bouton Enregistrer)

L'ajout/retrait de tag favori sur `/profil` est immédiat, sans confirmation.  
→ `POST /api/users/me/favorite-tags/{tagId}` et `DELETE /api/users/me/favorite-tags/{tagId}` — appels unitaires, pas de remplacement en masse.

### 8. Mots-clés de tagging : suppression live inline

Dans l'admin Tags, le × sur un mot-clé est une suppression immédiate (sans confirmation).  
→ `DELETE /api/tags/{id}/keywords/{keyword}` (ou `{keywordId}`) — endpoint distinct du renommage du tag.

### 9. Run RSS : état "en cours" bloque toutes les actions

Pendant un run, tous les boutons ▶ (global + individuels) sont `disabled`. Le frontend a besoin de connaître l'état du run.  
→ Envisager un endpoint `GET /api/scraping/status` ou un champ `isRunning` dans la réponse de `GET /api/sources`.

### 10. Monitoring : détail d'erreur par source par run

L'accordéon dans Monitoring affiche le message d'exception complet d'une source spécifique dans un run.

La relation `rss_source` ↔ `scraping_run` est **Many-to-Many** (un run global traite N sources, une source apparaît dans N runs). Deux designs sont envisageables — à trancher :

**Design A — un seul enregistrement par run global, métriques par source dans une entité associative :**
```
scraping_run        (id, startedAt, endedAt, totalArticles, totalDuplicates, totalErrors, status, isRunning)
scraping_run_source (id, run_id, source_id, articlesIngested, duplicatesIgnored, durationMs, status,
                     error_messages TEXT[])   ← colonne PostgreSQL array, List<String> en Java
```
`error_messages` stocke la liste des messages d'erreur de la source pour ce run. Préférer `List<String>` (et non `Set<String>`) : `Set` déduplique, ce qui masque les erreurs répétées (ex. 50 timeouts = 1 seule entrée).  
Mapping JPA : `@JdbcTypeCode(SqlTypes.ARRAY) @Column(columnDefinition = "text[]")`.

**Design B — un enregistrement par source par run (plus simple) :**
```
scraping_run (id, source_id NOT NULL, startedAt, endedAt, articlesIngested, duplicatesIgnored,
              error_messages TEXT[], status)
```
Un "lancer un run global" crée N enregistrements (un par source active). L'UI agrège par fenêtre temporelle pour afficher une "session". Pas de Many-to-Many.

### 11. Recherche : pagination classique + 0 résultat explicite

La recherche full-text utilise la pagination par page (pas infinite scroll). Le compteur "X résultats pour « ... »" doit être exact.  
→ `GET /api/articles/search?q=...&page=0&size=20` retourne `{ content: [...], totalElements: int, totalPages: int }`. PostgreSQL `tsvector` sur `titre` + `description`.

### 12. Cold start : popularité globale comme fallback

Si l'utilisateur n'a ni historique ni favori, le fil affiche les articles les plus populaires (sauvegardes + lectures globales), triés par fraîcheur.  
→ Colonne `savesCount` + `readsCount` dénormalisée sur la table `article` (ou vue matérialisée), mise à jour à chaque interaction.

### 13. Résumé IA et explication : mis en cache en BDD

Les résumés générés par Claude (US-58) et les explications de recommandation (US-60) ne rappellent pas l'API à chaque affichage.  
→ Table ou colonnes de cache IA sur `article` : `aiSummary TEXT`, `aiSummaryGeneratedAt TIMESTAMP`. L'explication (US-60) est contextuelle à l'utilisateur → envisager un cache Redis `explain:{userId}:{articleId}`.

### 14. MCP : token API distinct du JWT utilisateur

Le serveur MCP (US-61) nécessite une authentification distincte des sessions utilisateur.  
→ Table `api_token` ou config d'un token statique via variable d'environnement, non lié au système JWT httpOnly.

---

## Entités métier identifiées (à partir du diagramme de classes + UX)

Ces entités sont le point de départ de ton modélisation — à toi de les affiner, compléter, normaliser.

| Entité | Notes clés |
|---|---|
| `article` | titre, url (unique), description, source, publishedAt, `savesCount`, `readsCount`, `aiSummary`, `aiSummaryGeneratedAt` |
| `tag` | nom (unique insensible casse), description |
| `article_tag` | jointure article ↔ tag + `origine` (MANUAL/AUTO/AI) |
| `tag_keyword` | règles de tagging automatique : un mot-clé déclenche l'assignation d'un tag à l'ingestion (US-21–24). Ex : `(devops_id, 'kubernetes')`, `(java_id, 'spring')`. Un même mot-clé peut pointer vers N tags. Consulté par le job de scraping sur titre + description de chaque article ingéré. |
| `rss_source` | nom, url (unique), fréquence, actif, dernierRunAt |
| `scraping_run` | startedAt, endedAt, totalArticles, totalDuplicates, totalErrors, status, isRunning |
| `scraping_run_source` | entité associative Many-to-Many run ↔ source, porte les métriques par source + `error_messages TEXT[]` (Design A) — ou fusionnée avec `scraping_run` si Design B |
| `utilisateur` | nom d'affichage, email (unique), passwordHash, rôle (USER/ADMIN), createdAt |
| `user_favorite_tag` | userId ↔ tagId (unique par paire) |
| `user_interaction` | userId, articleId, `type` (READ/SAVED/NOT_INTERESTED), createdAt, unique sur (userId, articleId, type) |
| `api_token` | token, description, createdAt (pour MCP) |

---

## Routes Angular déjà définies (informent l'organisation des endpoints)

```
GET  /api/feed                    # fil visiteur ou connecté (curseur + filtres tags + tri)
GET  /api/articles                # liste admin paginée
POST /api/articles                # créer article
PATCH/DELETE /api/articles/{id}   # modifier / supprimer

GET  /api/tags                    # liste tous les tags (+ article count)
POST /api/tags                    # créer
PATCH /api/tags/{id}              # renommer
DELETE /api/tags/{id}             # supprimer (avec confirmation UX)
POST /api/tags/{id}/keywords      # ajouter mot-clé
DELETE /api/tags/{id}/keywords/{k}# supprimer mot-clé (live)

GET  /api/sources                 # liste sources RSS
POST /api/sources                 # ajouter source
PATCH /api/sources/{id}           # modifier (active/inactive)
DELETE /api/sources/{id}          # supprimer

POST /api/scraping/run            # lancer run global (toutes sources actives)
POST /api/scraping/run/{sourceId} # lancer run sur une source
GET  /api/scraping/runs           # historique runs

GET  /api/users/me                # profil connecté
PATCH /api/users/me               # modifier nom + email
POST /api/users/me/password       # changer mot de passe
GET  /api/users/me/favorite-tags  # liste des tags favoris
POST /api/users/me/favorite-tags/{tagId}
DELETE /api/users/me/favorite-tags/{tagId}
GET  /api/users/me/saved          # articles sauvegardés (paginés)
POST /api/users/me/saved/{articleId}
DELETE /api/users/me/saved/{articleId}

POST /api/users/me/interactions   # READ / NOT_INTERESTED — aligné sous /users/me/ comme saved et favorite-tags
                                  # body : { articleId, type: "READ"|"NOT_INTERESTED" }
                                  # NB : SAVED n'est PAS envoyé ici — il passe par POST /users/me/saved/{articleId}
                                  # (saved a une liste consultable paginée, les autres interactions n'en ont pas)

GET  /api/articles/search         # full-text search paginé

POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout

POST /api/articles/{id}/summary   # générer résumé IA (US-58)
GET  /api/articles/{id}/recommend-explain # explication recommandation (US-60)
```

---

## Documents de référence

| Document | Contenu |
|---|---|
| `docs/expression-du-besoin.md` | 61 user stories avec critères d'acceptation complets (Phases 1–8) |
| `docs/modelisation/devfeed.drawio.png` | Diagramme de classes initial (entités métier) |
| `docs/design/EXPERIENCE.md` | Comportement de chaque écran, états vide/loading/erreur, composants partagés |
| `docs/design/mockup.html` | Wireframes HTML interactifs (14 écrans, ouvrir dans un navigateur) |
| `_bmad-output/brief-devfeed.md` | Brief BA complet, contexte projet, stack, 8 phases, critères de succès |

---

## Contraintes et garde-fous

- **Flyway** gère le schéma BD — les migrations SQL sont la seule source de vérité, pas `ddl-auto`
- **JWT httpOnly** strict : `Secure`, `SameSite=Strict` en production. Pas de token dans le body ou localStorage
- **openapi-generator** : Angular génère son client HTTP depuis ta spec OpenAPI 3.0 — ta spec doit être complète et cohérente
- **Pas de révocation JWT server-side** (AF-07 hors scope MVP) — TTL court suffisant
- **Mot de passe oublié** hors scope MVP (AF-03) — le lien "Mot de passe oublié ?" est visible dans l'UI mais non fonctionnel
