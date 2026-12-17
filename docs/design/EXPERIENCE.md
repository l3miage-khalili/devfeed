# EXPERIENCE.md — DevFeed

> Contrat comportemental pour l'implémentation Angular. Ce document décrit ce que chaque écran fait, pas comment il est codé.
> Source de vérité visuelle : `docs/design/mockup.html`

---

## 1. Modèle de navigation

### Routes Angular

| Route | Composant | Guard |
|---|---|---|
| `/` | Redirect → `/actualites` | — |
| `/actualites` | `FeedComponent` | — |
| `/connexion` | `LoginComponent` | `GuestGuard` (redirige si déjà connecté) |
| `/inscription` | `RegisterComponent` | `GuestGuard` |
| `/profil` | `ProfileComponent` | `AuthGuard` |
| `/profil/modifier` | `EditProfileComponent` | `AuthGuard` |
| `/sauvegardes` | `SavedComponent` | `AuthGuard` |
| `/recherche` | `SearchComponent` | — |
| `/admin/articles` | `AdminArticlesComponent` | `AdminGuard` |
| `/admin/tags` | `AdminTagsComponent` | `AdminGuard` |
| `/admin/sources` | `AdminSourcesComponent` | `AdminGuard` |
| `/admin/monitoring` | `AdminMonitoringComponent` | `AdminGuard` |

### Navigation top bar (connecté)

La top bar des écrans connectés affiche toujours : **Mon fil · Sauvegardés · Recherche · Mon profil**.  
L'item actif est mis en surbrillance (`font-weight: 600`, `background: surface-2`).  
Sur mobile (≤ 640 px), la navigation passe par la sidebar transformée en tab bar horizontal.

### Redirections post-action

- Connexion réussie → retour à la route d'origine (si `returnUrl` en query param) ou `/actualites`.
- Inscription réussie → connexion automatique → `/actualites`.
- Déconnexion → `/actualites`.
- "Modifier le profil" (bouton dans `/profil`) → navigation vers `/profil/modifier`.
- "Retour au profil" (lien dans `/profil/modifier`) → navigation vers `/profil`.

---

## 2. Comportements transversaux

### Liens articles externes

Tous les boutons/liens "Lire ↗" ouvrent l'URL de la source RSS dans un **nouvel onglet** (`target="_blank" rel="noopener noreferrer"`). Il n'y a pas de page de détail interne.

### Toasts / feedback post-action

| Action | Feedback |
|---|---|
| Sauvegarder un article | Bouton change d'état immédiatement (`🔖 Sauvegardé`, style accent). Pas de toast. |
| Retirer un article sauvegardé | Suppression de la card avec animation de sortie. |
| "Pas intéressé" | Disparition immédiate de la card du fil. |
| Enregistrer infos profil | Banner succès vert en haut de la page `/profil/modifier`, disparaît après 4 s. |
| Changer le mot de passe | Même banner succès, sections indépendantes. |
| Ajouter / retirer un tag favori | Mise à jour inline immédiate de la liste. |
| Supprimer un mot-clé de tag (admin) | Suppression live de la pill, sans confirmation. |
| Supprimer un tag entier (admin) | Modale de confirmation avant suppression. |
| Lancer un run RSS (admin) | Bouton global et boutons individuels passent en `disabled` + spinner. Réactivation à la fin du run. |

### Infinite scroll vs pagination

| Écran | Stratégie |
|---|---|
| `/actualites` (fil visiteur et connecté) | Infinite scroll (spinner en bas, chargement automatique) |
| `/sauvegardes` | Pagination classique |
| `/recherche` | Pagination classique |
| Admin : Articles | Pagination classique |

### Tags automatiques vs manuels

- **Tag automatique** : assigné par les règles de mots-clés configurées en admin. Affiché avec le préfixe ✦ et un fond violet pâle.
- **Tag manuel** : assigné manuellement en admin. Affiché sans icône, fond bleu pâle.
- La légende ✦ est affichée sous le fil visiteur uniquement (premier contact).

---

## 3. Inventaire des écrans

### 3.1 Fil d'actualité — `/actualites`

**Comportement selon l'état de connexion :**

| État | Top bar | Articles | Score |
|---|---|---|---|
| Visiteur | Connexion + S'inscrire | Triés par date | Non affiché |
| Connecté | Mon fil · Sauvegardés · Recherche · Mon profil + Avatar | Triés par score (défaut), re-triables par date | Affiché (badge rond) |

**Filtres :**
- Tags : multi-sélection, filtre les articles affichés. Visiteur voit tous les tags ; connecté voit ses tags favoris marqués ★ en tête de liste.
- Tri : "Score" (défaut connecté) ou "Plus récents" (défaut visiteur). Tri par score désactivé pour visiteur.

**États vides :**
- Si aucun article ne correspond au filtre de tag actif : remplacer la liste par `EmptyStateComponent` avec message "Aucun article pour ce tag pour l'instant" et CTA "Voir tous les articles" (désélectionne le filtre).

**Loading :**
- Chargement initial : skeleton cards (3 lignes).
- Infinite scroll : spinner en bas de liste.

---

### 3.2 Connexion — `/connexion`

**Champs :** e-mail, mot de passe.

**États du formulaire :**

| État | Comportement |
|---|---|
| Initial | Formulaire vide, bouton actif |
| Loading | Bouton `disabled` + spinner inline, champs `readonly` |
| Erreur d'identifiants | Message générique sous le champ mot de passe : "Identifiants incorrects. Vérifiez votre e-mail et votre mot de passe." Bouton réactivé. |
| Erreur réseau | Message sous le bouton : "Impossible de se connecter. Réessayez." |

**Éléments :**
- Lien "Mot de passe oublié ?" sous le champ mot de passe (fonctionnalité hors scope MVP, lien visible mais non fonctionnel avec mention "Bientôt disponible").
- Lien "S'inscrire" vers `/inscription`.

---

### 3.3 Inscription — `/inscription`

**Champs :** nom d'affichage, e-mail, mot de passe.

**Validation (client-side avant envoi) :**
- Nom d'affichage : 2 caractères minimum.
- E-mail : format valide.
- Mot de passe : 8 caractères minimum, au moins 1 chiffre. Indicateur sous le champ.

**États :**
- Erreur e-mail déjà utilisé : message inline sous le champ e-mail.
- Loading : même pattern que `/connexion`.

---

### 3.4 Profil — `/profil`

**Mode lecture seule.** Aucun formulaire éditable sur cette page.

**Colonne gauche :**
- Avatar initiales (générées depuis le nom d'affichage).
- Nom d'affichage, e-mail.
- Bouton primaire "Modifier le profil →" → navigue vers `/profil/modifier`.
- Bouton "Se déconnecter" → appel logout + redirection `/actualites`.

**Colonne droite :**
- Section "Informations personnelles" : affichage des valeurs (nom, e-mail, mot de passe masqué). Pas de bouton.
- Section "Tags favoris" : liste des tags avec × de suppression live + champ d'ajout. Les modifications sont sauvegardées immédiatement (PATCH sur chaque ajout/retrait, pas de bouton "Enregistrer").

---

### 3.5 Modifier le profil — `/profil/modifier`

**Lien retour** "← Retour au profil" en haut du contenu (pas dans la nav).

**Section "Informations personnelles" :**
- Champs : nom d'affichage, e-mail.
- Bouton "Enregistrer" : PATCH `/api/users/me`, feedback par banner succès vert.
- Erreur e-mail déjà utilisé : message inline.

**Section "Sécurité — Modifier le mot de passe" :**
- Champs : mot de passe actuel, nouveau mot de passe, confirmation.
- Bouton "Changer le mot de passe" : POST `/api/users/me/password`.
- Erreur mot de passe actuel incorrect : message inline.
- Validation : nouveau mot de passe ≠ actuel, confirmation identique.

**Feedback :**
- Banner succès affiché en haut de la page après chaque enregistrement réussi.
- Le banner disparaît après 4 s ou dès qu'un champ est modifié.
- Les deux sections sauvegardent indépendamment.

---

### 3.6 Articles sauvegardés — `/sauvegardes`

**État normal :** liste triée par date de sauvegarde (plus récent en tête), paginée (10 par page).

**Chaque card :**
- Date de sauvegarde, titre (cliquable → ouvre l'article dans nouvel onglet), source, tags.
- Bouton "Lire ↗" → nouvel onglet.
- Bouton "Retirer" → suppression immédiate de la card, sans confirmation.

**État vide :**
- Affiché quand la liste est vide (premier accès ou après avoir tout retiré).
- Icône 🔖, message "Aucun article sauvegardé pour l'instant", description, CTA "Voir mon fil →" vers `/actualites`.

---

### 3.7 Recherche — `/recherche`

**Champ de recherche :** full-text search via l'API backend (PostgreSQL tsvector). Soumission sur Entrée ou bouton.

**Résultats :**
- Méta-ligne : "X résultats pour « requête »" · triés par pertinence.
- Cards articles avec bouton "Lire ↗" (nouvel onglet) + bouton 🔖 (sauvegarder si connecté).
- Pagination classique.

**État 0 résultat :**
- Méta-ligne en rouge : "0 résultat pour « requête »".
- Empty state : icône 🔍, message d'aide, suggestions de recherche populaires (tags cliquables qui relancent la recherche).

**État loading :**
- Skeleton ou spinner dans la zone de résultats pendant l'appel API.

**Visiteur vs connecté :**
- Le bouton 🔖 est masqué pour les visiteurs non connectés.

---

### 3.8 Admin — Articles — `/admin/articles`

**Liste paginée** de tous les articles avec recherche par titre.

**Actions par article :**
- "Modifier" → page ou modale d'édition (titre, URL, source, tags manuels).
- "Suppr." → modale de confirmation → suppression.

**Bouton "+ Nouvel article"** → page ou modale de création (titre, URL, description, source, tags).

---

### 3.9 Admin — Tags — `/admin/tags`

**Deux niveaux d'interaction distincts :**

1. **Mots-clés (keywords) — édition inline live :**
   - × sur une pill → `DELETE /api/tags/{id}/keywords/{keyword}`, suppression immédiate, sans confirmation.
   - "+ Ajouter" → champ inline → `POST /api/tags/{id}/keywords`, ajout immédiat.

2. **Tag lui-même — actions :**
   - "Modifier" → modale ou inline edit du **nom uniquement** (`PATCH /api/tags/{id}`).
   - "Suppr." → modale de confirmation → `DELETE /api/tags/{id}` (désassocie les articles).

**Colonne "Articles" :** nombre d'articles actuellement associés au tag, en lecture seule.

---

### 3.10 Admin — Sources RSS — `/admin/sources`

**Bouton "Lancer un run" global :**
- Déclenche le scraping de toutes les sources **actives**.
- Pendant l'exécution : bouton global + boutons ▶ individuels passent en `disabled` + spinner inline. Les sources inactives sont ignorées.
- Fin du run → réactivation des boutons + rafraîchissement du "Dernier run".

**Toggle actif/inactif :** `PATCH /api/sources/{id}` avec `{ active: true/false }`. Le bouton ▶ individuel est `disabled` quand la source est inactive.

**Bouton "+ Nouvelle source"** → modale ou page : nom, URL du flux, fréquence (sélecteur).

---

### 3.11 Admin — Monitoring — `/admin/monitoring`

**4 stat-cards** en haut : Articles total, Ingérés (24 h), Doublons ignorés, Erreurs (24 h). Rafraîchissement à l'ouverture de la page.

**Table des runs :** historique paginé, plus récent en tête.

**Détail d'erreur :** composant `<details>` / accordéon sous la ligne du run en erreur. Affiche le message d'exception complet.

---

## 4. Composants partagés Angular

| Composant | Usage |
|---|---|
| `ArticleCardComponent` | Cards du fil, recherche |
| `ScoreBadgeComponent` | Badge rond de score (fil connecté) |
| `TagPillComponent` | Tags auto/manuel sur les cards |
| `FilterBarComponent` | Barre de filtres tags + tri |
| `EmptyStateComponent` | État vide (icon, titre, desc, CTA optionnel) |
| `PaginationComponent` | Pagination classique (Sauvegardés, Recherche, Admin) |
| `AppNavComponent` | Top bar contextuelle (visiteur / connecté / admin) |
| `SuccessBannerComponent` | Banner succès auto-dismiss (Modifier profil) |
| `ConfirmModalComponent` | Modale de confirmation (Supprimer tag, Supprimer article) |

---

## 5. Design tokens

Définis comme variables CSS dans `mockup.html` (:root). À transposer en variables SCSS ou en fichier de tokens Angular.

| Token | Valeur light | Rôle |
|---|---|---|
| `--accent` | `#2563eb` | Couleur primaire, liens actifs |
| `--success` | `#16a34a` | Badges OK, toggles actifs, banners succès |
| `--warning` | `#d97706` | Badge Partiel |
| `--danger` | `#dc2626` | Erreurs, boutons destructeurs |
| `--tag-auto-fg` | `#7c3aed` | Tags assignés automatiquement |
| `--tag-manual-fg` | `#0369a1` | Tags assignés manuellement |
| `--fg-muted` | `#6b7280` | Texte secondaire |
| `--fg-faint` | `#9ca3af` | Métadonnées, annotations |

Le dark mode est entièrement supporté via `prefers-color-scheme` et `[data-theme="dark"]`.
