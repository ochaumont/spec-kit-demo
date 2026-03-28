# Composant Complexe : ReleaseHierarchicalTable

> Table hiérarchique expansible Release → Livrable avec drag-and-drop pour déplacer les livrables entre releases.

---

## Localisation
`src/components/ui/ReleaseHierarchicalTable/` (4 fichiers)

## Fichiers
| Fichier | Rôle |
|---------|------|
| `index.tsx` | Composant principal, DndContext provider |
| `DraggableLivrableRow.tsx` | Ligne livrable draggable |
| `DroppableReleaseRow.tsx` | Ligne release droppable (zone de dépôt) |
| `helpers.ts` | Fonctions utilitaires |
| `types.tsx` | Types spécifiques |

---

## Props principales

| Prop | Type | Description |
|------|------|-------------|
| `releases` | `Release[]` | Liste des releases |
| `livrablesByRelease` | `Map<string, Livrable[]>` | Livrables groupés par releaseId |
| `onLivrableMove` | `(livrableId: string, newReleaseId: string) => void` | Callback après déplacement |
| `onLivrableCreate` | `(releaseId: string) => void` | Création inline |
| `onLivrableEdit` | `(livrable: Livrable) => void` | Édition |
| `onLivrableDelete` | `(livrable: Livrable) => void` | Suppression |
| `onReleaseEdit` | `(release: Release) => void` | Édition release |
| `onReleaseDelete` | `(release: Release) => void` | Suppression release |
| `columnOrder` | `string[]` | Ordre des colonnes (optionnel) |

---

## Fonctionnalités

### 1. Structure hiérarchique
- Niveau 1 : lignes Release (fond légèrement différent)
- Niveau 2 : lignes Livrable (indentées) sous chaque release
- Expand/collapse par release (icône chevron)

### 2. Drag-and-drop (@dnd-kit)
- **Draggable** : chaque ligne livrable est draggable
- **Droppable** : chaque ligne release est une zone de dépôt
- Pendant le drag :
  - Feedback visuel sur la ligne draggée (opacité, outline)
  - Highlight de la zone de dépôt survolée
- Au drop : appel `onLivrableMove(livrableId, newReleaseId)`
  - API call pour mettre à jour le releaseId du livrable
  - Refresh automatique

### 3. Colonnes livrables
- Nom, Type (EVENT/ACTIVITY), Statut (badge coloré), Priorité (badge), Dates, Progression (barre), Charge, Actions

### 4. Colonnes releases
- Nom, Version, Dates, Statut (badge), Nombre de livrables, Progression agrégée, Actions

### 5. Actions inline
- Release : éditer, supprimer, ajouter livrable
- Livrable : éditer, supprimer, gérer assignments
- Toutes les actions utilisent `e.stopPropagation()` pour ne pas déclencher l'expand

### 6. Ordre des colonnes dynamique
- Prop `columnOrder` optionnel
- Réordonne les colonnes selon la configuration de useTableSettings
- Colonne Actions toujours en dernière position
