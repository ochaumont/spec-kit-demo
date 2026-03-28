# Spécification Fonctionnelle Complète — ATOM Project Management

> Document de référence pour recréer l'application à l'identique.
> Organisé par domaine métier, dans l'ordre logique de construction.

---

## 1. Vision & Objectifs

ATOM est un outil de gestion de projets macro-niveau pour des projets de développement logiciel/matériel dans le contexte Airbus. Il permet le suivi des produits, releases, livrables, jalons, phases, risques, ressources et équipes.

### Utilisateurs cibles
| Rôle | Landing page | Périmètre |
|------|-------------|-----------|
| Product Owner (PO) | `/produits` | Gestion produits, releases, livrables |
| Chef de Projet (CP) | `/projets` | Gestion projets, jalons, phases, risques |
| Manager | `/dashboard/projets` | Vue transverse, alertes, dashboards |
| Admin | `/dashboard/projets` | Configuration, rôles utilisateurs |

---

## 2. Modèle de Données

### 2.1 Entités principales

#### BaseEntity (abstraite)
- `id`: UUID (généré automatiquement)
- `createdAt`: LocalDateTime
- `updatedAt`: LocalDateTime

#### Utilisateur
- `nom`, `prenom`, `email`, `motDePasse`: String
- `role`: RoleUtilisateur (ADMIN | PRODUCT_OWNER | CHEF_DE_PROJET | MANAGER)

#### Produit
- `nom`, `description`: String
- `type`: TypeProduit (SOFTWARE | HARDWARE)
- `responsableId`: UUID (référence Ressource)
- `productManager`, `architect`: String (noms libres)
- `externalReference`: String
- `origine`: OrigineProduit (CREATED | IMPORTED)

#### Release
- `nom`, `version`, `description`: String
- `dateDebut`, `dateLivraisonPrevue`, `dateLivraisonReelle`: String (ISO date)
- `statut`: StatutRelease (PLANIFIEE → EN_COURS → LIVREE | ANNULEE)
- `produitId`: UUID (parent)

#### Livrable
- `nom`, `description`: String
- `statut`: StatutLivrable (A_FAIRE → EN_COURS → TERMINE | ANNULE)
- `priorite`: Priorite (HAUTE | MOYENNE | BASSE)
- `typeLivrable`: TypeLivrable (EVENT | ACTIVITY)
- `dateDebut`, `dateLivraison`: String (ISO date)
- `estimationCharge`: BigDecimal (jours)
- `progress`: Integer (0-100%)
- `releaseId`: UUID (propriétaire release, mutuellement exclusif avec projetId)
- `projetId`: UUID (propriétaire projet, mutuellement exclusif avec releaseId)

#### Projet
- `nom`, `description`: String
- `type`: TypeProjet (PROJECT | WORK_PACKAGE)
- `statut`: StatutProjet (INITIATION → EN_COURS → TERMINE | SUSPENDU)
- `dateDebut`, `dateFinPrevue`: String (ISO date)
- `chefDeProjetId`, `technicalLeaderId`, `functionalLeaderId`: UUID (références Ressource)
- `parentId`: UUID (null pour PROJECT, obligatoire pour WORK_PACKAGE)

#### Milestone (Jalon)
- `nom`, `description`, `commentaire`: String
- `type`: TypeMilestone (G2_SCOPE | G5_BUDGET | G7_DEPLOIEMENT | G9_CLOTURE | CUSTOM)
- `statut`: StatutMilestone (TODO | IN_PROGRESS | DONE)
- `datePrevue`, `dateReelle`: String (ISO date)
- `projetId`: UUID (parent)

#### ProjectPhase
- `nom`, `description`: String
- `statut`: StatutPhase (TODO | IN_PROGRESS | DONE)
- `startDate`, `endDate`: String (ISO date)
- `displayOrder`: Integer
- `projetId`: UUID (parent)

#### Risque
- `titre`, `description`, `planMitigation`: String
- `probabilite`: ProbabiliteRisque (FAIBLE | MOYENNE | ELEVEE)
- `impact`: ImpactRisque (FAIBLE | MOYEN | ELEVE)
- `statut`: StatutRisque (IDENTIFIE → EN_COURS_MITIGATION → RESOLU | ACCEPTE)
- `dateIdentification`: String (ISO date)
- `projetId`, `responsableId`: UUID

#### Ressource
- `nom`, `prenom`, `email`: String
- `regimeTravail`: RegimeTravail (TEMPS_PLEIN | TEMPS_PARTIEL)
- `pourcentageTempsTravail`: BigDecimal (%)
- `equipe`: String
- `origine`: OrigineRessource (CREATED | IMPORTED)

#### PeriodeConges
- `dateDebut`, `dateFin`: String (ISO date)
- `type`: TypeConges (CONGES_PAYES | RTT | MALADIE | AUTRE)
- `ressourceId`: UUID (parent)

#### UserRole
- `name`: String

### 2.2 Entités de liaison (M:N)

| Entité | Champs | Relation |
|--------|--------|----------|
| Affectation | livrableId, ressourceId, pourcentageAffectation (%) | Livrable ↔ Ressource |
| ProjetLivrable | projetId, livrableId | Projet ↔ Livrable (association) |
| PhaseLivrable | phaseId, livrableId | Phase ↔ Livrable |
| MilestonePhase | milestoneId, phaseId | Milestone ↔ Phase |
| ProjetTeamMember | projetId, ressourceId, roleIds[] | Projet ↔ Ressource (équipe) |
| ProduitTeamMember | produitId, ressourceId, roleIds[] | Produit ↔ Ressource (équipe) |
| ProjetLivrableAssignment | projetId, livrableId, ressourceId, pourcentage (%) | Allocation ressource sur livrable projet |
| ProduitLivrableAssignment | produitId, livrableId, ressourceId, pourcentage (%) | Allocation ressource sur livrable produit |

### 2.3 Diagramme des relations

```
Produit ──1:N──> Release ──1:N──> Livrable ──1:N──> Affectation ──> Ressource
                                      │
Projet ──1:N──> Milestone             │
   │                                  │
   ├──1:N──> ProjectPhase ──M:N──> Livrable
   │              │
   │              └──M:N──> Milestone (via MilestonePhase)
   │
   ├──M:N──> Livrable (via ProjetLivrable — association)
   │
   ├──1:N──> Risque
   │
   ├──1:N──> ProjetTeamMember ──> Ressource
   │
   └──parent/child──> Projet (Work Packages)

Produit ──1:N──> ProduitTeamMember ──> Ressource

Ressource ──1:N──> PeriodeConges
```

---

## 3. Authentification & Autorisation

### 3.1 Login
- Page `/login` avec sélection d'un utilisateur de démo (pas de mot de passe réel)
- Endpoint POST `/api/auth/login` : email + motDePasse → retourne LoginResponse (utilisateur complet)
- Endpoint GET `/api/auth/me` : header `X-User-Email` → retourne utilisateur courant

### 3.2 Persistence de session
- Stockage dans `localStorage` (clé: `atom_user`)
- AuthContext React fournit `{ user, login, logout, isAuthenticated }`
- Pas de JWT, pas de token — authentification simulée côté client

### 3.3 Redirection par rôle
- PRODUCT_OWNER → `/produits`
- CHEF_DE_PROJET → `/projets`
- MANAGER, ADMIN → `/dashboard/projets`

---

## 4. Navigation & Structure des Pages

### 4.1 Barre de navigation (Navbar)
- Logo + liens : Dashboard, Projets, Produits, Ressources
- Lien actif surligné
- Sélecteur de langue (drapeaux inline : EN/FR/DE)
- Bouton paramètres (icône engrenage → SettingsModal)
- Affichage utilisateur connecté (nom + rôle traduit)
- Icône notifications (badge "3" — placeholder)
- Bouton déconnexion

### 4.2 Fil d'Ariane (Breadcrumb)
- Mode automatique : découpe du pathname, résolution via i18n ou overrides
- Mode custom : tableau de breadcrumbs explicites
- Masqué quand ≤ 1 segment
- Dernier élément en gras (non-lien)

### 4.3 Arborescence des pages

```
/                           → Redirect /dashboard
/login                      → Page de connexion démo
/dashboard                  → Redirect selon rôle
/dashboard/projets          → Dashboard projets (Manager)
/dashboard/ressources       → Dashboard ressources (Manager)
/dashboard/alertes          → Alertes de planification (RG-05)

/produits                   → Liste des produits
/produits/[id]              → Détail produit (5 onglets)
/produits/[id]/releases/[releaseId] → Détail release

/projets                    → Liste des projets (tree table)
/projets/[id]               → Détail projet (11 onglets)

/ressources                 → Liste des ressources
/ressources/[id]            → Détail ressource (4 onglets)
```

---

## 5. Fonctionnalités — Pages de Liste

### 5.1 Liste des Produits (`/produits`)

**Affichage :**
- DataTable avec colonnes : Nom, Type, Responsable, Référence externe, Origine, Actions
- Barre d'outils : recherche textuelle, export Excel, paramètres colonnes
- Pagination configurable (lignes par page)
- Tri multi-colonnes (clic header)

**Actions :**
- Créer un produit (modal formulaire : nom, description, type, responsableId, productManager, architect, externalReference)
- Importer depuis référentiel externe (modal avec liste filtrée des produits non encore importés)
- Éditer (icône crayon dans colonne Actions)
- Supprimer (icône corbeille → modal de confirmation)
- Clic sur ligne → navigation vers `/produits/[id]`
- Export Excel du tableau filtré

**Paramètres table :**
- Visibilité des colonnes (toggle on/off)
- Ordre des colonnes (drag-and-drop)
- Lignes par page
- Persisté dans localStorage (`atom_table_products`)

### 5.2 Liste des Projets (`/projets`)

**Affichage :**
- ProjetTreeTable : table hiérarchique avec expand/collapse pour les Work Packages
- Projets parents (type=PROJECT) au premier niveau
- Work Packages (type=WORK_PACKAGE) en sous-niveaux
- Colonnes : Nom, Statut, Chef de projet, Date début, Date fin, Actions
- Barre d'outils identique aux produits

**Actions :**
- Créer un projet (modal : nom, description, type, statut, dates, chefDeProjetId, technicalLeaderId, functionalLeaderId, parentId si WP)
- Créer un Work Package enfant (bouton "+" sur ligne projet)
- Éditer / Supprimer
- Clic sur ligne → navigation vers `/projets/[id]`
- Export Excel

**Contraintes :**
- Un PROJECT ne peut pas avoir de parentId
- Un WORK_PACKAGE doit avoir un parentId
- Détection de cycles dans la hiérarchie
- Suppression bloquée si le projet a des enfants (HasChildrenException)

### 5.3 Liste des Ressources (`/ressources`)

**Affichage :**
- DataTable : Nom, Prénom, Email, Équipe, Régime, % temps, Origine, Actions
- Barre d'outils standard

**Actions :**
- Créer une ressource (modal formulaire)
- Importer depuis référentiel externe
- Éditer / Supprimer
- Clic sur ligne → navigation vers `/ressources/[id]`
- Export Excel

---

## 6. Fonctionnalités — Détail Produit (`/produits/[id]`)

### 6.1 En-tête
- Card avec informations produit : nom, type, responsable, product manager, architecte, référence externe
- Boutons éditer / supprimer en haut à droite

### 6.2 Onglets

#### 6.2.1 Overview (OverviewTab)
- Informations générales du produit
- Statistiques : nombre de releases, livrables, progression globale

#### 6.2.2 Releases (ReleasesTab)
- ReleaseHierarchicalTable : table hiérarchique release → livrables
- Expand/collapse par release
- Drag-and-drop de livrables entre releases (@dnd-kit)
- CRUD release (modal formulaire)
- CRUD livrable dans une release (LivrableModal partagé)
- Statuts release avec badge coloré
- **RG-07** : Passage d'une release en LIVREE requiert que tous les livrables soient TERMINE ou ANNULE (modal bloquant)

#### 6.2.3 Roadmap (RoadmapTab)
- ReleaseGantt : diagramme de Gantt interactif
- Barres horizontales par release (couleur selon statut)
- Drag-to-move et drag-to-resize des barres
- Modes de vue : Mois, Trimestre, Année
- Navigation temporelle (flèches)
- Popup de paramètres d'affichage (toggle charge/statut)
- Tooltip au survol avec détails release

#### 6.2.4 Risks (RisksTab)
- Matrice de risques et gestion CRUD des risques liés au produit

#### 6.2.5 Team (TeamTab)
- Gestion équipe produit (ProduitTeamMember)
- Ajout de membres (sélection ressource + rôles)
- Édition des rôles (multi-select avec checkboxes)
- Suppression avec confirmation
- Hook partagé `useTeamCRUD`

---

## 7. Fonctionnalités — Détail Release (`/produits/[id]/releases/[releaseId]`)

**En-tête :**
- Informations release : nom, version, dates, statut
- Boutons éditer / supprimer

**Contenu :**
- Table des livrables de la release
- CRUD livrable (LivrableModal)
- Gestion des affectations (AssignmentModal) :
  - Allocation ressource par % (total ≤ 100% — **RG-02**)
  - Redistribution automatique des pourcentages
  - Ajout/suppression de ressources
- Barre d'outils : recherche, export Excel, paramètres colonnes

---

## 8. Fonctionnalités — Détail Projet (`/projets/[id]`)

### 8.1 En-tête
- Card info projet : nom, type, statut, dates, responsables (CP, tech lead, functional lead)
- Boutons éditer / supprimer

### 8.2 Système d'onglets (11 onglets)

Le composant parent (`page.tsx`) orchestre :
- Chargement initial de toutes les données via `Promise.allSettled`
- Pattern `settledData(result, fallback)` pour dégradation gracieuse
- Ref `initialLoadDone` pour éviter le remontage des composants au refetch
- Callback `onRefresh()` passé à chaque onglet

#### 8.2.1 Synthèse (SyntheseTab) — Lecture seule

**KPI Cards (4) :**
- Nombre de jalons
- Nombre de livrables
- Jalons en retard (détection auto **RG-04**)
- Risques de criticité haute

**Diagramme de progression des jalons (SVG) :**
- Timeline horizontale avec cercles pour chaque jalon
- Phases affichées au-dessus/en-dessous (alternance)
- Barres de progression par phase
- Codes couleur par index de jalon (palette de 10 couleurs cycliques)
- Cadres de détail avec informations jalon + phases liées
- Espacement configurable (S/M/L)
- Export image (PNG/JPG/SVG avec options de qualité)

**Carte d'alertes :**
- **RG-04** : Jalons dont `datePrevue < aujourd'hui` et `statut ≠ DONE`
- **RG-06** : Avertissement si G2/G5/G7/G9 ne sont pas dans l'ordre chronologique

#### 8.2.2 Milestones (MilestonesTab) — CRUD complet

**Table :**
- Colonnes : Nom, Type, Date prévue, Date réelle, Statut, Conformité (ON_TIME/LATE), Actions
- Lignes expansibles montrant les phases liées

**CRUD Jalon :**
- Création/édition (modal + validation Zod : nom requis, datePrevue requise, type requis)
- Suppression avec confirmation (cascade : supprime les MilestonePhase liés)

**Liaison Milestone ↔ Phase :**
- Modal de liaison : sélection de phases à lier
- Affichage des phases liées dans la ligne expansible
- Déliaison possible

**Règles métier :**
- **RG-04** : Calcul `getPlanCompliance(milestone)` → ON_TIME si datePrevue ≥ aujourd'hui ou statut=DONE, sinon LATE
- **RG-06** : Bannière jaune si G2, G5, G7, G9 ne sont pas ordonnés chronologiquement

#### 8.2.3 Livrables (LivrablesTab) — Deux sections

**Section 1 — Livrables propriétaires (OwnedLivrablesSection) :**
- Livrables dont `projetId = projet courant` (pas de releaseId)
- CRUD complet : création, édition, suppression
- Gestion des assignments (ProjetLivrableAssignment) via AssignmentModal
- Barre de progression par livrable

**Section 2 — Livrables associés (AssociatedLivrablesSection) :**
- Association M:N via ProjetLivrable (livrables de releases liés au projet)
- Modal d'association : sélection de livrables existants à associer
- Résolution par batch : fetch tous produits → releases → livrables, construction d'une Map
- Désassociation possible

**Colonnes communes :** Nom, Type, Statut, Priorité, Dates, Progression, Charge, Assignations, Actions

#### 8.2.4 Work Packages (WorkpackagesTab)

- Affichage des projets enfants (type=WORK_PACKAGE, parentId=projet courant)
- WpHierarchySvg : visualisation SVG de la hiérarchie en organigramme
- CRUD Work Package (création avec parentId pré-rempli)
- Navigation vers le détail du WP en cliquant

#### 8.2.5 Phases (PhasesTab) — CRUD complet

**Table :**
- Colonnes : Nom, Ordre, Date début, Date fin, Statut, Progression, Actions
- Lignes expansibles montrant les livrables liés à chaque phase

**CRUD Phase :**
- Création/édition (modal : nom, description, startDate, endDate, statut, displayOrder)
- Suppression (cascade : supprime PhaseLivrable liés)

**Liaison Phase ↔ Livrable :**
- Modal de liaison : sélection de livrables du projet à lier
- Inclut les livrables de releases associés au projet
- Progression calculée = moyenne pondérée des livrables liés

#### 8.2.6 Gantt (GanttTab)

- MilestoneGantt : visualisation temporelle des jalons et releases
- Jalons représentés comme triangles/losanges sur une piste
- Barres de releases en overlay
- Contrôles de zoom (plage de dates)
- Tooltip au survol
- Légende avec palette de couleurs par jalon

#### 8.2.7 Charge (ChargeTab)

- Graphique de charge des ressources sur les livrables du projet
- Données issues des ProjetLivrableAssignment
- Clic sur ressource → navigation vers détail ressource

#### 8.2.8 Risques (RisquesTab) — CRUD complet

**Matrice de risques 3×3 :**
- Axes : Probabilité (FAIBLE, MOYENNE, ELEVEE) × Impact (FAIBLE, MOYEN, ELEVE)
- Cellules colorées par criticité (score = probabilité × impact)
- Risques positionnés dans leurs cellules respectives

**Table :**
- Colonnes : Titre, Description, Probabilité, Impact, Statut, Plan mitigation, Responsable, Actions
- Barre d'outils standard

**CRUD Risque :**
- Création/édition (modal + validation Zod)
- Statuts : IDENTIFIE → EN_COURS_MITIGATION → RESOLU | ACCEPTE
- Suppression avec confirmation

#### 8.2.9 Team (TeamTab)

- Gestion équipe projet (ProjetTeamMember)
- Même pattern que l'onglet Team produit (hook `useTeamCRUD` partagé)
- Ajout membre : sélection ressource parmi celles non encore dans l'équipe
- Édition : multi-select rôles (UserRole) avec checkboxes
- Suppression : confirmation en deux étapes
- Résolution rôles : mapping roleIds[] → noms de rôles

---

## 9. Fonctionnalités — Détail Ressource (`/ressources/[id]`)

### 9.1 En-tête
- Informations : nom, prénom, email, équipe, régime de travail, % temps

### 9.2 Onglets (4)

#### 9.2.1 Profil (ProfileTab)
- Affichage/édition des informations personnelles

#### 9.2.2 Capacité (CapaciteTab)
- Graphique de capacité mensuelle (**RG-03**)
- Formule : `capacité = joursOuvrés × (pourcentage/100) − joursConges`
- Calcul des jours ouvrés (lun-ven) par mois
- Soustraction des congés (gestion des périodes à cheval sur plusieurs mois)
- Affichage sur 12 mois

#### 9.2.3 Charge (ChargeTab)
- Graphique de charge (affectations sur livrables)
- Données issues des Affectation + ProjetLivrableAssignment + ProduitLivrableAssignment

#### 9.2.4 Congés (CongesTab) — CRUD
- Table des périodes de congés
- CRUD : création, édition, suppression
- Types : CONGES_PAYES, RTT, MALADIE, AUTRE
- Dates début/fin

---

## 10. Fonctionnalités — Dashboards

### 10.1 Dashboard Projets (`/dashboard/projets`)
- Vue transverse de tous les projets
- KPIs globaux
- Table récapitulative

### 10.2 Dashboard Ressources (`/dashboard/ressources`)
- Vue transverse des ressources
- Charge globale

### 10.3 Alertes (`/dashboard/alertes`)
- **RG-05** : Détection d'incompatibilités de planification
- Condition : `milestone.datePrevue < release.dateLivraisonPrevue` pour les livrables associés
- Calcul : pour chaque projet, croisement milestones ↔ ProjetLivrables ↔ Livrables ↔ Releases
- Dédoublication : même paire milestone-release comptée une seule fois
- Affichage : liste d'alertes avec projet, milestone, release, dates concernées

---

## 11. Fonctionnalités — Paramètres

### 11.1 SettingsModal
Accessible via icône engrenage dans la Navbar.

**Section 1 — Rôles applicatifs :**
- Affichage lecture seule des rôles système (ADMIN, PO, CP, MANAGER)

**Section 2 — Rôles utilisateur :**
- CRUD dynamique via `/api/settings/user-roles`
- Stockage dans `userRoles.json`
- Utilisés dans les équipes projet/produit (roleIds[])

**Section 3 — Filtres UI :**
- Configuration des filtres Ressources/Produits : Internal/External/Both
- Stockage localStorage (`atom_settings`)

---

## 12. Fonctionnalités — Import Référentiels

### 12.1 Import Produits
- Endpoint GET `/api/referential/products` → liste de produits externes
- Modal d'import : affiche les produits non encore importés
- Sélection multiple → création avec `origine: IMPORTED`
- UUID conservé depuis le référentiel

### 12.2 Import Ressources
- Endpoint GET `/api/referential/resources` → liste de ressources externes
- Même pattern que l'import produits
- UUID conservé depuis le référentiel

---

## 13. Fonctionnalités — Export Excel

- Bouton export dans la barre d'outils de chaque table
- Utilise la bibliothèque `xlsx`
- Exporte les données filtrées/visibles
- Colonnes exportées = colonnes visibles dans les paramètres
- Nom de fichier contextuel (ex: `produits.xlsx`, `milestones.xlsx`)

---

## 14. Fonctionnalités — Internationalisation (i18n)

- Support EN, FR, DE
- Sélecteur de langue dans la Navbar (drapeaux SVG inline)
- Persistance dans localStorage (`atom_locale`)
- 10 namespaces de traduction : common, enums, nav, components, settings, produits, projets, ressources, releases, dashboards
- Toutes les chaînes UI sont traduites (labels, boutons, messages, statuts, types)

---

## 15. Règles Métier

| Code | Nom | Description | Lieu d'application |
|------|-----|-------------|-------------------|
| RG-02 | Affectation ≤ 100% | Le total des pourcentages d'affectation sur un livrable ne doit pas dépasser 100% | AssignmentModal (release detail) |
| RG-03 | Capacité mensuelle | `capacité = joursOuvrés × (pct/100) − joursConges` | capacity.ts → CapaciteTab |
| RG-04 | Jalon EN_RETARD | Auto-détection : `datePrevue < aujourd'hui` et `statut ≠ DONE` | constants.ts → SyntheseTab, MilestonesTab |
| RG-05 | Incompatibilité planning | `milestone.datePrevue < release.dateLivraisonPrevue` pour livrables associés | alerts.ts → Dashboard alertes, SyntheseTab |
| RG-06 | Ordre chronologique G2/G5/G7/G9 | Avertissement si les jalons standard ne sont pas ordonnés chronologiquement | MilestonesTab (bannière jaune) |
| RG-07 | Release LIVREE | Passage en LIVREE requiert tous livrables TERMINE ou ANNULE | Produit detail (modal bloquant) |

---

## 16. Gestion des erreurs

- Intercepteur Axios global : affiche un toast (`sonner`) sur toute erreur 4xx/5xx/réseau
- Les fonctions de mutation utilisent try-catch (catch peut être vide car l'intercepteur gère le toast)
- Gestion spécifique des conflits 409 dans certains catch blocks (ex: doublon équipe)
- Backend : exceptions `ValidationException` et `HasChildrenException` avec codes HTTP appropriés

---

## 17. Patterns de données

### 17.1 Chargement initial (pages de détail)
```
fetchAll() → Promise.allSettled([api1, api2, ...])
→ settledData(result, fallback) → extraction sûre ou tableau vide
→ setState pour chaque entité
→ initialLoadDone.current = true (évite re-mount au refetch)
```

### 17.2 Résolution batch des livrables
Pour obtenir les détails d'un livrable depuis un ProjetLivrable :
1. Fetch tous les produits
2. Fetch toutes les releases de chaque produit
3. Fetch tous les livrables de chaque release
4. Construire une Map<livrableId, Livrable>
5. Résoudre chaque ProjetLivrable.livrableId via la Map

### 17.3 CRUD Modals
- État géré par hooks dédiés (`useCrudModal`, `useDeleteConfirm`, `useFormValidation`)
- Modal unique réutilisé pour création et édition
- Validation Zod au submit
- Après succès : appel API → fermeture modal → `onRefresh()` → re-fetch données

### 17.4 Paramètres table (draft/apply/cancel)
- État "live" (appliqué) et état "draft" (en édition)
- Ouverture popup : copie live → draft
- Apply : commit draft → live, persistance localStorage
- Cancel : rejet du draft
