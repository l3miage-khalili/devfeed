---
tracker_id: ""
id: 2
type: story
title: "Interface admin Angular articles + tags"
parent: "epic-crud-ci"
covers: [E01-REQ-15, E01-REQ-17, E01-REQ-18, E01-REQ-19]
okrs: [OKR-1, OKR-4]
invariants: [INV-5]
context:
  - _bmad-output/architecture-devfeed.md
after: [1]
refined: true
hitl: false
risk: low
---

# Interface admin Angular articles + tags

## Description

Ajoute le Dockerfile frontend multi-stage, génère le client HTTP Angular depuis openapi.yaml via openapi-generator-cli, et implémente les vues AdminArticles et AdminTags. Un administrateur crée, consulte, modifie et supprime articles et tags depuis le navigateur.

## Requirements

- **E01-REQ-15 — Image frontend :** Le système shall produire une image Docker multi-stage prête pour la production pour le service frontend.
- **E01-REQ-17 — Client Angular généré :** Le système shall générer le client HTTP Angular depuis openapi.yaml via openapi-generator-cli à chaque build frontend.
- **E01-REQ-18 — UI admin articles :** Le système shall afficher une liste paginée d'articles avec les actions créer, modifier et supprimer dans l'interface admin.
- **E01-REQ-19 — UI admin tags :** Le système shall afficher une liste de tags avec les actions créer, renommer, supprimer et gérer les mots-clés dans l'interface admin.

## Invariants & Limites

- Binding invariants : `INV-5` (openapi.yaml est la seule source de vérité — le client Angular est généré, jamais écrit à la main)
- Doit laisser intacte : l'API backend et openapi.yaml produits par S1.
- Pas d'authentification dans cette story (voir Decision 2026-12-28 dans l'épic).

## Vérification

| Cas / ID | Entrée / Condition | Sortie observable attendue | Méthode |
|---|---|---|---|
| E01-REQ-15 | `docker build -f frontend/Dockerfile frontend/` | Image construite sans erreur | CLI Docker |
| E01-REQ-17 | `npm run generate` (ou équivalent) dans `frontend/` | Client Angular généré dans `src/app/core/api/` sans erreur | CLI |
| E01-REQ-18 | Admin navigue vers `/admin/articles`, clique « Créer » | Formulaire de création affiché ; soumission → article dans la liste | Manuel (navigateur) |
| E01-REQ-18 | Admin clique « Modifier » sur un article existant | Formulaire pré-rempli ; soumission → article mis à jour dans la liste | Manuel (navigateur) |
| E01-REQ-18 | Admin clique « Supprimer » sur un article | Article retiré de la liste paginée | Manuel (navigateur) |
| E01-REQ-19 | Admin navigue vers `/admin/tags`, clique « Créer » | Formulaire affiché ; soumission → tag dans la liste | Manuel (navigateur) |
| E01-REQ-19 | Admin ajoute un mot-clé à un tag | Mot-clé visible dans le détail du tag | Manuel (navigateur) |
| E01-REQ-19 | Admin supprime un tag | Tag retiré de la liste | Manuel (navigateur) |

Vérifier : via `http://localhost:4200/admin/articles`, l'admin crée un article, le voit dans la liste paginée, le modifie et le supprime ; idem pour les tags sur `/admin/tags`.

## Références

- parent — _bmad-output/initiative-devfeed/tickets/epic-crud-ci/epic-crud-ci.md, section Requirements
- architecture — _bmad-output/architecture-devfeed.md, sections Contrats API (Articles, Tags), Graine structurelle (frontend/src/app/admin/)

## Notes

- Assumption: Le chemin de génération du client Angular sera `frontend/src/app/core/api/` (à confirmer lors de la configuration openapi-generator-cli).
