# Composant Complexe : DataTable

> Table générique, triable et paginée, utilisée sur toutes les pages de l'application.

---

## Localisation
`src/components/ui/DataTable.tsx`

## Type générique
`DataTable<T>` — accepte n'importe quel type d'entité via le paramètre générique.

---

## Props

| Prop | Type | Requis | Description |
|------|------|--------|-------------|
| `data` | `T[]` | Oui | Tableau de données à afficher |
| `columns` | `Column<T>[]` | Oui | Définitions des colonnes |
| `onRowClick` | `(item: T) => void` | Non | Callback au clic sur une ligne |
| `pageSize` | `number` | Non | Lignes par page (active la pagination si défini) |
| `expandedRowRender` | `(item: T) => ReactNode` | Non | Rendu de la ligne expansible |
| `expandedRowIds` | `Set<string>` | Non | IDs des lignes actuellement expansées |
| `onToggleExpand` | `(id: string) => void` | Non | Toggle expansion d'une ligne |
| `emptyMessage` | `string` | Non | Message quand aucune donnée |

## Interface Column<T>

| Champ | Type | Requis | Description |
|-------|------|--------|-------------|
| `key` | `string` | Oui | Identifiant unique de la colonne |
| `label` | `string` | Oui | Libellé affiché dans le header |
| `sortable` | `boolean` | Non | Active le tri sur cette colonne |
| `sortValue` | `(item: T) => string \| number` | Non | Fonction d'extraction de la valeur de tri |
| `render` | `(item: T) => ReactNode` | Oui | Fonction de rendu de la cellule |

---

## Fonctionnalités

### 1. Tri multi-colonnes
- Clic sur un header triable → tri ascendant
- Deuxième clic → tri descendant
- Troisième clic → suppression du tri
- Indicateur visuel (flèche ↑/↓) sur la colonne triée
- Support du tiebreaker : si deux valeurs primaires sont égales, tri stable
- Utilise `sortValue` si fourni, sinon la valeur rendue

### 2. Pagination
- Activée uniquement si `pageSize` est défini
- Contrôles Previous / Next en bas de table
- Affichage "Page X sur Y"
- Reset à la page 1 quand les données changent

### 3. Lignes expansibles
- Activées si `expandedRowRender` + `expandedRowIds` + `onToggleExpand` sont fournis
- Icône chevron (▶/▼) en début de ligne
- Clic sur le chevron toggle l'expansion
- La ligne expansible s'affiche en dessous avec `colspan` complet
- Le clic sur le chevron ne déclenche pas `onRowClick`

### 4. Ligne vide
- Si `data` est vide, affiche `emptyMessage` ou un message par défaut
- Colspan complet, texte centré

### 5. Interaction lignes
- `onRowClick` déclenché au clic sur la ligne entière
- Les boutons d'action dans les cellules utilisent `e.stopPropagation()` pour éviter le déclenchement
- Survol : fond gris clair (hover:bg-gray-50)
- Curseur pointer si `onRowClick` est défini

---

## Intégration avec useTableSettings

Le composant reçoit les colonnes filtrées et ordonnées par le hook `useTableSettings` :

```
const { settings } = useTableSettings(defaultColumns, 25, 'produits')
const visibleColumns = settings.columns.filter(c => c.visible).map(c => allColumns.find(col => col.key === c.key))
<DataTable columns={visibleColumns} data={data} pageSize={settings.rowsPerPage} />
```

## Intégration avec TableToolbar

Utilisé conjointement avec `TableToolbar` qui fournit :
- Recherche textuelle (filtre les données en amont)
- Bouton export Excel
- Bouton paramètres (ouvre le popup de configuration colonnes)
