# Composant Complexe : AssignmentModal

> Modal de gestion des affectations ressources sur un livrable, avec redistribution automatique des pourcentages.

---

## Localisation
- Composant : `src/components/ui/AssignmentModal.tsx`
- Hook : `src/hooks/useAssignment.ts`

---

## Props (AssignmentModal)

| Prop | Type | Description |
|------|------|-------------|
| `open` | `boolean` | Visibilité de la modal |
| `livrable` | `Livrable \| null` | Livrable cible |
| `entries` | `AssignmentEntry[]` | Liste des affectations en cours d'édition |
| `teamMembers` | `Ressource[]` | Ressources disponibles |
| `onAddResource` | `(ressourceId: string) => void` | Ajouter une ressource |
| `onRemoveResource` | `(index: number) => void` | Retirer une ressource |
| `onChangePercentage` | `(index: number, value: number) => void` | Modifier un pourcentage |
| `onSplitEvenly` | `() => void` | Redistribution égale |
| `onSave` | `() => void` | Sauvegarder |
| `onClose` | `() => void` | Fermer |

---

## Interface AssignmentEntry

```typescript
interface AssignmentEntry {
  id?: string          // UUID si existant
  ressourceId: string
  pourcentage: number  // 0-100
}
```

---

## Fonctionnalités

### 1. Liste des affectations
- Tableau des ressources affectées au livrable
- Chaque ligne : nom ressource, input pourcentage (%), bouton supprimer
- Total des pourcentages affiché en bas

### 2. Ajout de ressource
- Combobox pour sélectionner une ressource parmi les membres d'équipe
- Filtre : exclut les ressources déjà affectées
- À l'ajout : auto-redistribution des pourcentages

### 3. Suppression de ressource
- Bouton "×" sur chaque ligne
- À la suppression : auto-redistribution des pourcentages restants

### 4. Redistribution automatique (hook useAssignment)
- Algorithme : `base = floor(100/N)`, `remainder = 100 - base*N`
- Les `remainder` premières entrées reçoivent `base + 1`
- Les autres reçoivent `base`
- Résultat : total toujours = 100%
- Déclenchée automatiquement à l'ajout/suppression

### 5. Redistribution manuelle
- Bouton "Répartir également" → `splitEvenly()`
- Même algorithme que la redistribution auto

### 6. Modification manuelle des pourcentages
- Input numérique par ligne
- Saisie libre (pas de contrainte temps réel)
- Validation au save : total ≤ 100% (**RG-02**)

### 7. Sauvegarde
- Bouton "Sauvegarder" → appel API bulk
- Endpoint : PUT `.../assignments/bulk` avec le tableau complet
- Backend valide que le total = 100%
- Fermeture automatique après succès + `onRefresh()`

### 8. Validation
- Affichage du total actuel avec indicateur visuel :
  - Vert si total = 100%
  - Orange si total < 100%
  - Rouge si total > 100% (bloque le save)

---

## Contextes d'utilisation

| Contexte | Entité assignment | Équipe source |
|----------|------------------|---------------|
| Détail projet → LivrablesTab | ProjetLivrableAssignment | ProjetTeamMember |
| Détail produit → ReleasesTab | ProduitLivrableAssignment | ProduitTeamMember |
| Détail release | Affectation | Toutes ressources |
