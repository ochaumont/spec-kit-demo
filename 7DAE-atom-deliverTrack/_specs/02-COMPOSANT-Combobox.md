# Composant Complexe : Combobox

> Dropdown générique avec recherche textuelle, utilisé pour toutes les sélections d'entités dans l'application.

---

## Localisation
`src/components/ui/Combobox.tsx`

## Type générique
`Combobox<T>` — accepte n'importe quel type d'entité.

---

## Props

| Prop | Type | Requis | Description |
|------|------|--------|-------------|
| `items` | `T[]` | Oui | Éléments à afficher |
| `value` | `string \| null` | Oui | Valeur sélectionnée (ID) |
| `onChange` | `(value: string \| null) => void` | Oui | Callback de sélection |
| `getKey` | `(item: T) => string` | Oui | Extraction de l'identifiant |
| `getLabel` | `(item: T) => string` | Oui | Extraction du libellé affiché |
| `placeholder` | `string` | Non | Texte placeholder |
| `clearable` | `boolean` | Non | Affiche un bouton "×" pour effacer |
| `error` | `boolean` | Non | Style erreur (bordure rouge) |
| `disabled` | `boolean` | Non | Désactive le composant |

---

## Fonctionnalités

### 1. Recherche textuelle
- Input de texte filtrant les items en temps réel
- Filtre : `getLabel(item).toLowerCase().includes(search.toLowerCase())`
- Pas de debounce (filtrage synchrone, performant pour les listes courtes)

### 2. Liste déroulante
- Affichée en dessous de l'input au focus
- Maximum height avec scroll
- Position absolue (z-index élevé)
- Items affichés avec `getLabel(item)`

### 3. Sélection
- Clic sur un item → `onChange(getKey(item))`
- L'input affiche le label de l'item sélectionné
- La liste se ferme après sélection

### 4. Bouton clear
- Si `clearable` et qu'une valeur est sélectionnée
- Icône "×" à droite de l'input
- Clic → `onChange(null)` → vide la sélection

### 5. Click-outside
- Ferme la liste déroulante au clic en dehors du composant
- Géré via event listener `mousedown` sur le document
- Ref sur le conteneur pour détecter les clics internes

### 6. État d'erreur
- Si `error={true}` : bordure rouge sur l'input
- Utilisé conjointement avec `useFormValidation` et `fieldError()`

### 7. Accessibilité
- `role="listbox"` sur la liste
- `role="option"` sur chaque item
- Navigation clavier non implémentée (click-only)

---

## Cas d'utilisation

| Contexte | Items | Valeur |
|----------|-------|--------|
| Chef de projet (sélection) | Ressources | ressourceId |
| Membre d'équipe (ajout) | Ressources disponibles | ressourceId |
| Release (sélection dans modal) | Releases du produit | releaseId |
| Responsable risque | Ressources du projet | ressourceId |
| Parent WP (sélection) | Projets de type PROJECT | projetId |
