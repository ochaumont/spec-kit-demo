# Composant Complexe : TableToolbar

> Barre d'outils partagée pour toutes les tables : recherche, export, paramètres colonnes.

---

## Localisation
`src/components/ui/TableToolbar.tsx`

---

## Props

| Prop | Type | Requis | Description |
|------|------|--------|-------------|
| `searchValue` | `string` | Oui | Valeur du champ de recherche |
| `onSearchChange` | `(value: string) => void` | Oui | Callback recherche |
| `onExport` | `() => void` | Non | Callback export Excel |
| `settingsOpen` | `boolean` | Non | État du popup paramètres |
| `onToggleSettings` | `() => void` | Non | Toggle popup paramètres |
| `settingsContent` | `ReactNode` | Non | Contenu du popup paramètres |
| `actions` | `ReactNode` | Non | Boutons d'action supplémentaires (Créer, Importer) |

---

## Fonctionnalités

### 1. Recherche textuelle
- Input avec icône loupe
- Recherche en temps réel (controlled input)
- Le filtrage est fait côté parent (la toolbar ne filtre rien elle-même)
- Placeholder traduit (i18n)

### 2. Bouton Export Excel
- Icône téléchargement
- Visible si `onExport` est fourni
- Appelle `exportToExcel(data, columns, filename)` du parent
- Utilise la bibliothèque `xlsx`

### 3. Popup Paramètres
- Icône engrenage
- Ouvre un popup absolu positionné sous l'icône
- Contenu injecté via `settingsContent` (pattern de composition)
- Pattern draft/apply/cancel géré par `useTableSettings`

### 4. Contenu du popup paramètres (typique)
- **Lignes par page** : sélecteur (10, 25, 50, 100)
- **Colonnes visibles** : liste de checkboxes toggle
- **Ordre des colonnes** : drag-and-drop (via @dnd-kit)
- Boutons "Appliquer" et "Annuler"

### 5. Actions supplémentaires
- Slot `actions` pour injecter des boutons contextuels
- Typiquement : "Créer", "Importer", filtres spécifiques
- Alignés à droite de la barre

---

## Layout

```
┌────────────────────────────────────────────────────────┐
│ 🔍 [Recherche...]          [Actions] [📥] [⚙️]       │
│                                        ┌──────────────┐│
│                                        │ Paramètres   ││
│                                        │ □ Col A      ││
│                                        │ ☑ Col B      ││
│                                        │ ☑ Col C      ││
│                                        │ [Appliquer]  ││
│                                        └──────────────┘│
└────────────────────────────────────────────────────────┘
```

---

## Interaction avec useTableSettings

```typescript
const tableSettings = useTableSettings(defaultColumns, 25, 'projets')

<TableToolbar
  searchValue={search}
  onSearchChange={setSearch}
  onExport={() => exportToExcel(data, columns, 'projets')}
  settingsOpen={tableSettings.settingsOpen}
  onToggleSettings={tableSettings.openSettings}
  settingsContent={
    <SettingsPopupContent
      draft={tableSettings.draft}
      onToggleColumn={tableSettings.toggleDraftColumn}
      onMoveColumn={tableSettings.moveDraftColumn}
      onApply={tableSettings.applySettings}
      onCancel={tableSettings.cancelSettings}
    />
  }
/>
```
