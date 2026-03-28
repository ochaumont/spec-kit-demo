# Architecture Technique — ATOM Project Management

> Document de référence pour les choix techniques, l'architecture et la structuration du code.

---

## 1. Stack Technique

### Backend
| Composant | Technologie | Version |
|-----------|-------------|---------|
| Langage | Java | 21 |
| Framework | Spring Boot | 3.4.3 |
| Build | Maven | — |
| Annotations | Lombok | @Data, @SuperBuilder, @NoArgsConstructor |
| API Docs | springdoc-openapi (Swagger UI) | 2.8.4 |
| Validation | spring-boot-starter-validation | — |
| Tests | spring-boot-starter-test | — |

### Frontend
| Composant | Technologie | Version |
|-----------|-------------|---------|
| Framework | Next.js (App Router) | 16 |
| Langage | TypeScript | — |
| Runtime | React | 19 |
| Styling | Tailwind CSS | — |
| HTTP Client | Axios | — |
| Formulaires | Zod (validation) | — |
| i18n | react-i18next + i18next-browser-languagedetector | — |
| Icônes | lucide-react | — |
| Modals | @headlessui/react (Dialog, Transition) | — |
| Drag & Drop | @dnd-kit/core + @dnd-kit/sortable | — |
| Export Excel | xlsx | — |
| Toast | sonner | — |
| CSS Utils | clsx | — |

---

## 2. Architecture Backend

### 2.1 Pattern : Layered Architecture

```
Controller (REST) → Service (logique métier) → Repository (stockage)
```

- **18 Controllers** : un par entité ou relation, endpoints REST standards
- **18 Services** : encapsulent la logique métier et les validations
- **18 Repositories** : étendent `InMemoryRepository<T>`

### 2.2 Stockage : In-Memory + JSON Persistence

**Pas de base de données.** Chaque repository utilise un `ConcurrentHashMap` en mémoire avec persistance JSON sur disque.

```
InMemoryRepository<T extends BaseEntity>
├── ConcurrentHashMap<UUID, T> store
├── @PostConstruct loadFromDisk()      → Lecture JSON au démarrage
├── save(T) → writeToDisk()            → Écriture après chaque mutation
├── update(UUID, T) → writeToDisk()
├── deleteById(UUID) → writeToDisk()
├── findAll() → List<T>
├── findById(UUID) → Optional<T>
└── Thread safety via writeLock (ReentrantReadWriteLock)
```

**Fichiers JSON** (dans `backend/data/`) :
- 19 fichiers, un par entité
- 2 fichiers référentiels (productReferential.json, resourceReferential.json)
- Format : tableau JSON avec UUIDs comme identifiants

### 2.3 Configuration

**CorsConfig.java :**
- Origine autorisée : `http://localhost:3000`
- Tous les méthodes HTTP et headers autorisés
- Credentials activés
- Appliqué sur tous les paths (`/**`)

**JacksonConfig.java :**
- Dates sérialisées en ISO 8601 (pas en timestamps)
- Propriétés inconnues ignorées
- Sortie indentée
- Module JavaTime enregistré

**DataInitializer.java :**
- `@PostConstruct` : log du nombre d'entités par type au démarrage
- Sert de vérification de l'intégrité des données

### 2.4 Conventions API REST

| Méthode | Pattern | Code retour |
|---------|---------|-------------|
| GET /entities | Liste complète | 200 |
| GET /entities/{id} | Par identifiant | 200 ou 404 |
| POST /entities | Création | 201 |
| PUT /entities/{id} | Mise à jour complète | 200 |
| DELETE /entities/{id} | Suppression | 204 |

**Routes imbriquées** suivant le modèle de domaine :
```
/api/produits/{produitId}/releases
/api/releases/{releaseId}/livrables
/api/projets/{projetId}/milestones
/api/projets/{projetId}/phases
/api/projets/{projetId}/risques
/api/projets/{projetId}/livrables
/api/projets/{projetId}/team
/api/projets/{projetId}/assignments
/api/projets/{projetId}/livrable-associations
/api/produits/{produitId}/team
/api/phases/{phaseId}/livrables
/api/milestones/{milestoneId}/phases
/api/livrables/{livrableId}/affectations
/api/ressources/{ressourceId}/conges
/api/settings/user-roles
/api/auth/login, /api/auth/me
/api/referential/products, /api/referential/resources
```

### 2.5 Gestion d'erreurs Backend

- `ValidationException` → 400 Bad Request
- `HasChildrenException` → 409 Conflict (tentative de suppression avec enfants)
- 404 via `Optional.orElseThrow()` dans les services

### 2.6 Logique métier Backend

**ProjetService :**
- Validation type/parentId (PROJECT ≠ parentId, WP = parentId obligatoire)
- Détection de cycles dans la hiérarchie parent-child
- Cascade delete des livrables lors de la suppression d'un projet
- Blocage suppression si le projet a des work packages enfants

**ProjetLivrableAssignmentService / ProduitLivrableAssignmentService :**
- Validation bulk : total des pourcentages = 100%

**ProjetTeamMemberService / ProduitTeamMemberService :**
- Unicité du couple (entitéId, ressourceId)

**ProjectPhaseService :**
- Cascade delete des PhaseLivrable à la suppression d'une phase

**MilestoneService :**
- Cascade delete des MilestonePhase à la suppression d'un milestone

---

## 3. Architecture Frontend

### 3.1 Structure des dossiers

```
frontend/src/
├── app/                    # Pages (App Router)
│   ├── page.tsx            # Root redirect
│   ├── layout.tsx          # Root layout (AuthProvider, I18nProvider)
│   ├── globals.css         # Tailwind + Airbus brand overrides
│   ├── login/
│   ├── dashboard/
│   │   ├── projets/
│   │   ├── ressources/
│   │   └── alertes/
│   ├── produits/
│   │   ├── page.tsx        # Liste
│   │   ├── [id]/
│   │   │   ├── page.tsx    # Détail (orchestrateur)
│   │   │   ├── tabs/       # 5 onglets
│   │   │   └── releases/[releaseId]/page.tsx
│   │   └── components/     # Composants spécifiques produit
│   ├── projets/
│   │   ├── page.tsx        # Liste (tree table)
│   │   ├── [id]/
│   │   │   ├── page.tsx    # Détail (orchestrateur, ~600 lignes max)
│   │   │   └── tabs/       # 11 onglets
│   │   └── components/
│   └── ressources/
│       ├── page.tsx
│       ├── [id]/
│       │   ├── page.tsx
│       │   └── tabs/       # 4 onglets
│       └── components/
├── components/
│   ├── layout/             # Navbar, MainLayout, Breadcrumb
│   └── ui/                 # Composants réutilisables (30+)
│       ├── DataTable.tsx
│       ├── TableToolbar.tsx
│       ├── Modal.tsx
│       ├── Combobox.tsx
│       ├── Tabs.tsx
│       ├── Badge.tsx, Button.tsx, Card.tsx, KpiCard.tsx
│       ├── ConfirmDeleteModal.tsx
│       ├── AssignmentModal.tsx
│       ├── LivrableModal.tsx
│       ├── SettingsModal.tsx
│       ├── FilterDropdown.tsx
│       ├── DiagramExporter.tsx
│       ├── ProjetTreeTable.tsx
│       ├── WpHierarchySvg.tsx
│       ├── ReleaseGantt/       # 7 fichiers
│       ├── MilestoneGantt/     # 8 fichiers
│       ├── ReleaseHierarchicalTable/ # 4 fichiers
│       └── Gantt/              # Utilitaires partagés
├── hooks/                  # 6 hooks custom
│   ├── useAssignment.ts
│   ├── useCrudModal.ts
│   ├── useDeleteConfirm.ts
│   ├── useFormValidation.ts
│   ├── useTableSettings.ts
│   └── useTeamCRUD.ts
├── lib/                    # Utilitaires et services
│   ├── api.ts              # Client Axios + 50+ fonctions typées
│   ├── auth.tsx            # AuthContext + localStorage
│   ├── constants.ts        # Couleurs, scoring, layout SVG
│   ├── capacity.ts         # RG-03
│   ├── alerts.ts           # RG-05
│   ├── livrables.ts        # Résolution batch
│   ├── schemas.ts          # Schémas Zod
│   ├── i18n.tsx            # Configuration i18next
│   └── exportExcel.ts      # Export vers Excel
├── types/
│   └── index.ts            # 30+ interfaces TypeScript
└── i18n/
    └── locales/
        ├── en/             # 10 fichiers namespace
        ├── fr/             # 10 fichiers namespace
        └── de/             # 10 fichiers namespace
```

### 3.2 Patterns architecturaux

#### Toutes les pages sont "use client"
- Pas de Server Components utilisés
- Tout le rendu est côté client
- Raison : interactivité omniprésente (modals, formulaires, drag-and-drop)

#### Pattern de page de liste
```
1. useState pour les données, loading, recherche
2. useEffect pour le fetch initial
3. useCrudModal<Entity, Form> pour la modal CRUD
4. useDeleteConfirm<Entity> pour la confirmation de suppression
5. useTableSettings pour la configuration table
6. useMemo pour le filtrage par recherche
7. Rendu : MainLayout > Card > TableToolbar + DataTable + Modals
```

#### Pattern de page de détail
```
1. fetchAll() avec Promise.allSettled pour charger toutes les données liées
2. settledData(result, fallback) pour extraction sûre
3. initialLoadDone ref pour éviter le re-mount au refetch
4. Tabs composant avec onglet contrôlé (activeTab state)
5. Chaque onglet reçoit : données partagées (props) + onRefresh callback
6. Chaque onglet gère son propre état modal/form/filtre
```

#### Pattern modal CRUD (draft/apply)
```
useCrudModal<T, F>(defaultForm, toForm?) →
  { modalOpen, form, editItem, isEditing, setForm, openCreate, openEdit, close }

useFormValidation(zodSchema) →
  { errors, validate, fieldError, clearErrors }

Flow: openCreate/openEdit → remplir form → validate → API call → close → onRefresh
```

#### Pattern paramètres table (draft/live)
```
useTableSettings(defaultColumns, defaultRows, storageKey) →
  { settings (live), draft, openSettings, applySettings, cancelSettings, toggleDraftColumn, moveDraftColumn }

Flow: clic engrenage → openSettings (copy live→draft) → modifications draft → Apply (commit) ou Cancel (discard)
Persistance : localStorage key = atom_table_{storageKey}
```

### 3.3 Client API centralisé

**`src/lib/api.ts`** (383 lignes) :
- Instance Axios avec `baseURL: http://localhost:8080/api`
- Intercepteur de réponse global : toast sonner sur erreurs
- 50+ fonctions exportées, typées, une par endpoint
- Pattern : `export async function getXxx(): Promise<T[]>` ou `Promise<T>`

### 3.4 Types TypeScript

**`src/types/index.ts`** (484 lignes) :
- Miroir exact des entités backend
- Enums TypeScript comme union types : `type StatutProjet = 'INITIATION' | 'EN_COURS' | ...`
- Interfaces pour les formulaires et types dérivés

### 3.5 Styling

**Tailwind CSS** avec overrides Airbus dans `globals.css` :
- Primary : `#00A3E0` (Airbus light blue) → remplace indigo-500
- Dark : `#00205B` (Airbus navy) → remplace indigo-600
- Pas de CSS modules, pas de styled-components
- Classes utilitaires exclusivement

### 3.6 Internationalisation

- `react-i18next` avec détection auto du navigateur
- 3 langues : EN (défaut), FR, DE
- 10 namespaces de traduction par langue
- Provider dans `layout.tsx`
- Persistance : localStorage (`atom_locale`)

---

## 4. Conventions de Code

### 4.1 Backend
- Entités : `@Data @SuperBuilder @NoArgsConstructor`, étendent `BaseEntity`
- Controllers : annotations `@RestController @RequestMapping`
- Services : `@Service`, injection via constructeur
- Repositories : `@Repository`, étendent `InMemoryRepository<T>`
- Noms en anglais, commentaires minimaux

### 4.2 Frontend
- Fichiers : PascalCase pour composants (.tsx), camelCase pour utilitaires (.ts)
- Composants : functional components avec arrow functions
- Hooks : prefix `use`, fichiers dans `/hooks/`
- Types : dans `/types/index.ts`, pas de types inline
- Imports : absolus depuis `@/` (alias src)
- État : `useState` + `useEffect`, pas de state manager externe
- Pas de Server Components, tout est `"use client"`

### 4.3 Gestion d'erreurs Frontend
- Intercepteur Axios global (toast automatique)
- try-catch dans les fonctions de mutation (catch souvent vide)
- Gestion spécifique des 409 dans certains cas
- `e.stopPropagation()` sur les boutons d'action dans les tables

### 4.4 Persistence locale (localStorage)
| Clé | Contenu |
|-----|---------|
| `atom_user` | Utilisateur connecté (JSON) |
| `atom_locale` | Langue sélectionnée (en/fr/de) |
| `atom_settings` | Filtres UI (internal/external/both) |
| `atom_table_{key}` | Paramètres table (colonnes, tri, lignes/page) |

---

## 5. Build & Déploiement

### Backend
```bash
cd backend
mvn compile                # Compilation
mvn spring-boot:run        # Démarrage sur localhost:8080
mvn test                   # Tests
```
- Swagger UI : http://localhost:8080/swagger-ui.html

### Frontend
```bash
cd frontend
npm run dev                # Dev server sur localhost:3000
npm run build              # Build production (inclut vérification TypeScript)
npm run lint               # ESLint
```

### Prérequis
- Java 21
- Maven
- Node.js (compatible Next.js 16)
- npm

---

## 6. Sécurité & Limitations

- **Pas de vraie authentification** : simulation via email/password en mémoire
- **Pas de HTTPS** en développement
- **CORS** restreint à localhost:3000
- **Pas de rate limiting**
- **Données volatiles** : en mémoire avec persistence JSON (pas de BDD)
- **Pas de migration de schéma** : les fichiers JSON sont la source de vérité
