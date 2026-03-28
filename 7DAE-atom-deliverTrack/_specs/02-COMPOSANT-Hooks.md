# Composants Complexes : Hooks Custom

> Documentation des 6 hooks réutilisables de l'application.

---

## 1. useAssignment (`src/hooks/useAssignment.ts`)

**Rôle** : Gestion de l'état du modal d'affectation ressources avec redistribution automatique.

### API
| Méthode | Description |
|---------|-------------|
| `openModal(livrable, existing, e)` | Ouvre le modal avec les affectations existantes |
| `addResource(ressourceId)` | Ajoute une ressource, redistribue les % |
| `removeResource(idx)` | Retire une ressource, redistribue les % |
| `splitEvenly()` | Redistribution manuelle égale |
| `setEntries(entries)` | Mise à jour directe de la liste |
| `close()` | Ferme le modal |

### État
- `open`: boolean
- `livrable`: Livrable | null
- `entries`: AssignmentEntry[] (ressourceId + pourcentage)

### Algorithme de redistribution
```
N = nombre d'entrées
base = floor(100 / N)
remainder = 100 - base * N
Pour i de 0 à N-1:
  entries[i].pourcentage = (i < remainder) ? base + 1 : base
```

---

## 2. useCrudModal (`src/hooks/useCrudModal.ts`)

**Rôle** : État générique pour les modals de création/édition d'entités.

### Paramètres génériques
- `T` : type de l'entité
- `F` : type du formulaire

### API
| Méthode | Description |
|---------|-------------|
| `openCreate()` | Ouvre le modal en mode création (form = defaultForm) |
| `openEdit(item, toFormOverride?)` | Ouvre en mode édition (form pré-rempli) |
| `close()` | Ferme le modal (form/editItem préservés) |
| `setForm(form)` | Met à jour le formulaire |

### État
- `modalOpen`: boolean
- `form`: F (état du formulaire)
- `editItem`: T | null
- `isEditing`: boolean (= !!editItem)

### Callback `toForm`
- Optionnel, passé au constructeur
- Convertit `T` → `F` pour le pré-remplissage en mode édition
- Peut être overridé par `toFormOverride` dans `openEdit`

---

## 3. useDeleteConfirm (`src/hooks/useDeleteConfirm.ts`)

**Rôle** : Confirmation en deux étapes avant suppression.

### API
| Méthode | Description |
|---------|-------------|
| `requestDelete(item)` | Affiche la confirmation |
| `cancel()` | Annule la suppression |
| `handleConfirmed()` | Nettoie après suppression réussie |

### État
- `target`: T | null (entité à supprimer)
- `isConfirming`: boolean (= !!target)

### Pattern d'utilisation
```
1. Clic corbeille → requestDelete(item)
2. ConfirmDeleteModal s'affiche (target non null)
3. Utilisateur confirme → appel API → handleConfirmed()
   OU utilisateur annule → cancel()
```

---

## 4. useFormValidation (`src/hooks/useFormValidation.ts`)

**Rôle** : Wrapper léger autour de Zod pour la validation de formulaires.

### Paramètre
- `schema`: ZodSchema — schéma de validation Zod

### API
| Méthode | Description |
|---------|-------------|
| `validate(data)` | Parse les données, retourne true/false, peuple les erreurs |
| `fieldError(field)` | Premier message d'erreur pour un champ donné |
| `clearErrors()` | Remet toutes les erreurs à zéro |

### État
- `errors`: Record<string, string[]> (champ → messages d'erreur)

### Pattern
- Validation au submit explicitement (pas en temps réel)
- `clearErrors()` appelé à l'ouverture du modal
- Erreurs affichées sous chaque champ : `{fieldError("nom") && <span className="text-red-500">...</span>}`

---

## 5. useTableSettings (`src/hooks/useTableSettings.ts`)

**Rôle** : Gestion des paramètres de table (colonnes, pagination) avec persistance localStorage.

### Paramètres
- `defaultColumns`: `{ key: string, label: string, visible: boolean }[]`
- `defaultRowsPerPage`: number
- `storageKey`: string (optionnel, pour persistance)

### API
| Méthode | Description |
|---------|-------------|
| `openSettings()` | Ouvre le popup, copie live → draft |
| `applySettings()` | Commit draft → live, persist localStorage |
| `cancelSettings()` | Rejet du draft |
| `toggleDraftColumn(key)` | Toggle visibilité d'une colonne (draft) |
| `moveDraftColumn(from, to)` | Réordonne une colonne (draft) |

### État
- `settings` (live) : `{ columns, rowsPerPage, settingsOpen }`
- `draft` : copie de travail

### Pattern Draft/Live
```
[État live] ← Apply ← [État draft] ← modifications utilisateur
                Cancel → rejet draft
```

### Persistance
- Clé : `atom_table_{storageKey}`
- Sauvegardé au Apply
- Au chargement : merge des colonnes stockées avec les defaults (nouvelles colonnes ajoutées automatiquement)

### Colonne Actions
- Toujours épinglée en première ou dernière position
- Non déplaçable par drag-and-drop

---

## 6. useTeamCRUD (`src/hooks/useTeamCRUD.ts`)

**Rôle** : Logique CRUD agnostique pour les équipes projet et produit.

### Paramètres (callbacks API)
- `onAdd(member)` : POST team member
- `onUpdate(id, member)` : PUT team member
- `onRemove(id)` : DELETE team member

### API
| Méthode | Description |
|---------|-------------|
| `openAddModal()` | Ouvre le modal d'ajout |
| `openEditModal(member)` | Ouvre le modal d'édition |
| `closeModal()` | Ferme le modal |
| `handleSave()` | Crée ou met à jour via callbacks |
| `requestDelete(member)` | Confirmation suppression |
| `confirmDelete()` | Exécute la suppression |
| `toggleTeamRole(roleId)` | Ajoute/retire un rôle du formulaire |
| `resolveRoles(roleIds)` | Map roleIds → noms de rôles |

### État
- `modalOpen`, `form`, `editMember`
- `deleteTarget` (confirmation deux étapes)
- `availableTeamRessources` : ressources non encore dans l'équipe

### Données nécessaires
- `teamMembers` : membres actuels de l'équipe
- `ressources` : toutes les ressources
- `userRoles` : tous les rôles utilisateur (pour résolution)

### Réutilisation
| Page | Callbacks API |
|------|--------------|
| Projet detail → TeamTab | `addProjetTeamMember`, `updateProjetTeamMember`, `removeProjetTeamMember` |
| Produit detail → TeamTab | `addProduitTeamMember`, `updateProduitTeamMember`, `removeProduitTeamMember` |
