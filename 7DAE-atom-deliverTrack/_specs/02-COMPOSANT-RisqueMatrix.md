# Composant Complexe : Matrice de Risques (RisquesTab)

> Visualisation 3×3 des risques par probabilité et impact, intégrée dans l'onglet Risques du détail projet.

---

## Localisation
Intégré dans `src/app/projets/[id]/tabs/RisquesTab.tsx`

---

## Structure visuelle

```
           Impact →
           FAIBLE    MOYEN     ELEVE
         ┌─────────┬─────────┬─────────┐
ELEVEE   │  Moyen  │  Haut   │ Critique│  ↑
         │         │  ●R3    │  ●R1    │  Probabilité
         ├─────────┼─────────┼─────────┤
MOYENNE  │  Faible │  Moyen  │  Haut   │
         │         │         │  ●R2    │
         ├─────────┼─────────┼─────────┤
FAIBLE   │  Faible │  Faible │  Moyen  │
         │  ●R4    │         │         │
         └─────────┴─────────┴─────────┘
```

---

## Fonctionnalités

### 1. Grille 3×3
- Axe X : Impact (FAIBLE, MOYEN, ELEVE)
- Axe Y : Probabilité (FAIBLE, MOYENNE, ELEVEE)
- 9 cellules colorées par criticité

### 2. Calcul de criticité
- Score probabilité : FAIBLE=1, MOYENNE=2, ELEVEE=3
- Score impact : FAIBLE=1, MOYEN=2, ELEVE=3
- Criticité = probabilité × impact
- Maps de scoring dans `constants.ts` : `PROBABILITE_SCORE`, `IMPACT_SCORE`

### 3. Coloration des cellules
- Criticité 1 (Faible) → vert clair
- Criticité 2 (Faible) → vert
- Criticité 3 (Moyen) → jaune
- Criticité 4 (Moyen) → orange clair
- Criticité 6 (Haut) → orange
- Criticité 9 (Critique) → rouge
- Maps dans `constants.ts` : `RISQUE_STATUT_COLORS`

### 4. Positionnement des risques
- Chaque risque est un point/pastille dans sa cellule
- Position basée sur (probabilité, impact)
- Plusieurs risques dans la même cellule : empilés ou décalés
- Label ou tooltip avec le titre du risque

### 5. Interaction
- Clic sur un risque → scroll vers la table et highlight
- Tooltip au survol avec détails (titre, statut, plan mitigation)

---

## Table CRUD associée

Sous la matrice, une DataTable complète :
- Colonnes : Titre, Description, Probabilité (badge), Impact (badge), Statut (badge), Plan mitigation, Responsable, Actions
- CRUD complet (créer, éditer, supprimer)
- Validation Zod : titre requis, probabilité requise, impact requis
- Statuts : IDENTIFIE → EN_COURS_MITIGATION → RESOLU | ACCEPTE
- Barre d'outils : recherche, export, paramètres
