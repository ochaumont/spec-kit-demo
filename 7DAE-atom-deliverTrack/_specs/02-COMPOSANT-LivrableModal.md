# Composant Complexe : LivrableModal

> Modal partagée de création/édition de livrables, utilisée dans les détails produit et release.

---

## Localisation
`src/components/ui/LivrableModal.tsx`

---

## Props

| Prop | Type | Description |
|------|------|-------------|
| `open` | `boolean` | Visibilité |
| `onClose` | `() => void` | Fermeture |
| `onSave` | `(form: LivrableForm) => void` | Sauvegarde |
| `editItem` | `Livrable \| null` | Livrable à éditer (null = création) |
| `defaultForm` | `LivrableForm` | Valeurs par défaut du formulaire |

---

## Champs du formulaire

| Champ | Type | Requis | Description |
|-------|------|--------|-------------|
| `nom` | string | Oui | Nom du livrable |
| `description` | string | Non | Description |
| `typeLivrable` | TypeLivrable | Oui | EVENT ou ACTIVITY |
| `statut` | StatutLivrable | Oui | A_FAIRE, EN_COURS, TERMINE, ANNULE |
| `priorite` | Priorite | Oui | HAUTE, MOYENNE, BASSE |
| `dateDebut` | string | Conditionnel | Date de début (ACTIVITY uniquement) |
| `dateLivraison` | string | Oui | Date de livraison |
| `estimationCharge` | number | Non | Estimation en jours |
| `progress` | number | Non | Progression 0-100% |

---

## Fonctionnalités

### 1. Champs conditionnels par type
- Si `typeLivrable = EVENT` : pas de dateDebut (événement ponctuel)
- Si `typeLivrable = ACTIVITY` : dateDebut visible et requis

### 2. Validation
- Nom requis (non vide)
- Type requis
- DateLivraison requise
- DateDebut requise si ACTIVITY
- Validation via `useFormValidation` avec schéma Zod

### 3. Mode création vs édition
- Titre dynamique : "Créer un livrable" / "Modifier le livrable"
- Bouton : "Créer" / "Enregistrer"
- En édition : formulaire pré-rempli avec les données existantes

### 4. Réutilisation
Utilisé dans :
- Détail produit → ReleasesTab (via ReleaseHierarchicalTable)
- Détail release → table des livrables
- Détail projet → OwnedLivrablesSection (livrables projet)

La modal est identique dans tous les contextes, seul le callback `onSave` diffère (API release vs API projet).
