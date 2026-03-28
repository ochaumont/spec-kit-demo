# Composant Complexe : ProjetTreeTable

> Table hiérarchique affichant les projets et leurs work packages en arborescence avec expand/collapse.

---

## Localisation
`src/components/ui/ProjetTreeTable.tsx`

---

## Props

| Prop | Type | Description |
|------|------|-------------|
| `projets` | `Projet[]` | Tous les projets (parents + enfants) |
| `columns` | `Column<Projet>[]` | Colonnes de la table |
| `onRowClick` | `(projet: Projet) => void` | Navigation vers le détail |
| `onEdit` | `(projet: Projet) => void` | Ouvrir modal édition |
| `onDelete` | `(projet: Projet) => void` | Demander suppression |
| `onAddChild` | `(parentId: string) => void` | Créer un WP enfant |
| `pageSize` | `number` | Lignes par page |

---

## Fonctionnalités

### 1. Arborescence multi-niveaux
- Projets racines (type=PROJECT, parentId=null) au premier niveau
- Work Packages (type=WORK_PACKAGE) indentés sous leur parent
- Indentation visuelle proportionnelle au niveau de profondeur
- Support de la récursion (WP peut avoir des sous-WP)

### 2. Expand/Collapse
- Icône chevron (▶/▼) sur les projets ayant des enfants
- Clic toggle l'affichage des enfants
- État d'expansion maintenu localement (useState)
- Par défaut : tous les niveaux fermés

### 3. Bouton "Ajouter enfant"
- Icône "+" sur chaque ligne projet/WP
- Déclenche `onAddChild(parentId)` pour créer un WP sous ce projet
- `e.stopPropagation()` pour ne pas déclencher la navigation

### 4. Actions par ligne
- Icône crayon → `onEdit(projet)`
- Icône corbeille → `onDelete(projet)`
- Les deux utilisent `e.stopPropagation()`

### 5. Construction de l'arbre
- Algorithme : séparer les racines (parentId=null), puis récursivement attacher les enfants
- Chaque nœud connaît son niveau de profondeur pour l'indentation
- Tri des enfants possible (par nom ou date)

### 6. Différenciation visuelle
- Projets racines : fond normal
- Work Packages : fond légèrement grisé ou indentation avec trait vertical
- Badge type (PROJECT / WORK_PACKAGE) optionnel

---

## Interaction avec la page `/projets`

```
Page projets
├── TableToolbar (recherche, export, paramètres)
├── ProjetTreeTable
│   ├── Ligne Projet A [▼] [+] [✎] [🗑]
│   │   ├── Ligne WP A.1 [+] [✎] [🗑]
│   │   └── Ligne WP A.2 [+] [✎] [🗑]
│   └── Ligne Projet B [▶] [+] [✎] [🗑]
├── ProjetFormModal (création/édition)
└── ConfirmDeleteModal
```
