# Composant Complexe : SettingsModal

> Modal de paramètres de l'application : rôles applicatifs, rôles utilisateur, filtres UI.

---

## Localisation
`src/components/ui/SettingsModal.tsx`

---

## Props

| Prop | Type | Description |
|------|------|-------------|
| `open` | `boolean` | Visibilité |
| `onClose` | `() => void` | Fermeture |

---

## Structure en 3 sections

### Section 1 — Rôles applicatifs (lecture seule)
- Affiche les 4 rôles système : ADMIN, PRODUCT_OWNER, CHEF_DE_PROJET, MANAGER
- Chaque rôle avec son libellé traduit
- Non modifiable (défini dans l'enum backend)

### Section 2 — Rôles utilisateur (CRUD)
- Liste des rôles dynamiques (UserRole)
- Source : endpoint GET `/api/settings/user-roles`
- **Créer** : input texte + bouton "Ajouter" → POST `/api/settings/user-roles`
- **Supprimer** : icône corbeille → DELETE `/api/settings/user-roles/{id}`
- Pas de modification (supprimer + recréer)
- Stockage backend : `userRoles.json`
- Ces rôles sont utilisés dans les équipes projet/produit (roleIds[])

### Section 3 — Filtres UI
- Configuration des filtres d'affichage :
  - Ressources : Internal / External / Both
  - Produits : Internal / External / Both
- Sélecteurs radio ou dropdown
- Persistance : localStorage (`atom_settings`)
- Appliqué sur les pages de liste pour filtrer par origine

---

## Chargement des données

À l'ouverture :
1. Fetch GET `/api/settings/user-roles` → liste des rôles
2. Lecture localStorage `atom_settings` → filtres UI courants

---

## Accès

- Icône engrenage dans la Navbar
- Disponible sur toutes les pages (composant dans le layout global)
