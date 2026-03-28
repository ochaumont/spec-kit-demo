# Composant Complexe : Milestone Progress SVG (SyntheseTab)

> Diagramme SVG de progression des jalons avec timeline, phases et barres de progression. Affiché dans l'onglet Synthèse du détail projet.

---

## Localisation
Intégré dans `src/app/projets/[id]/tabs/SyntheseTab.tsx`

## Dépendances
- `src/lib/constants.ts` → `SYNTHESE_SVG` (constantes de layout)
- `src/components/ui/DiagramExporter.tsx` → Export image

---

## Structure visuelle

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  ●──────●──────●──────●──────●──────●     Timeline      │
│  G2    BRD   Bench    G5    Proto   G9    (cercles)     │
│                                                         │
│  ┌─────┐   ┌─────┐   ┌─────┐                           │
│  │Phase│   │Phase│   │Phase│     Phases (cadres)        │
│  │ 1   │   │ 2   │   │ 3   │     alternance haut/bas   │
│  │ ███ │   │ ██  │   │ █   │     barres de progression  │
│  └─────┘   └─────┘   └─────┘                           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Fonctionnalités

### 1. Timeline horizontale
- Ligne SVG reliant tous les jalons
- Cercles positionnés sur la ligne à intervalles réguliers ou proportionnels aux dates
- Couleur de chaque cercle selon la palette cyclique (10 couleurs, index du jalon)
- Label du jalon sous/au-dessus du cercle

### 2. Cadres de détail par jalon
- Rectangles SVG contenant :
  - Nom du jalon
  - Date prévue
  - Statut (badge texte)
  - Phases liées (via MilestonePhase)
- Bordure colorée selon la palette du jalon
- Alternance haut/bas pour éviter le chevauchement

### 3. Phases avec barres de progression
- Chaque phase liée affichée dans le cadre du jalon
- Barre de progression = pourcentage moyen des livrables liés à la phase
- Calcul : `progression = moyenne(livrable.progress)` pour les livrables de la phase

### 4. Connecteurs SVG
- Lignes/courbes reliant les cercles de la timeline aux cadres de détail
- Lignes droites ou en "L" selon la position (haut/bas)

### 5. Espacement configurable
- 3 niveaux : S (compact), M (standard), L (espacé)
- Modifie l'espacement horizontal entre jalons
- Boutons de sélection dans l'UI

### 6. Palette de couleurs
- 10 couleurs définies dans `constants.ts`
- Cyclique : jalon[i] utilise couleur[i % 10]
- Appliquée sur : cercle, bordure cadre, nom du jalon

### 7. Export image
- Bouton "Exporter" au-dessus du diagramme
- Composant `DiagramExporter` :
  - Formats : PNG, JPG, SVG
  - Options de qualité (1x, 2x, 3x pour PNG/JPG)
  - Capture du contenu SVG et conversion en image

---

## Constantes de layout (SYNTHESE_SVG)

Définies dans `src/lib/constants.ts`, objet `SYNTHESE_SVG` :
- Dimensions du SVG (width, height)
- Marges (top, bottom, left, right)
- Rayon des cercles jalons
- Hauteur des cadres de détail
- Espacement vertical entre timeline et cadres
- Largeur des barres de progression

---

## Données d'entrée (props via SyntheseTab)

| Donnée | Source |
|--------|--------|
| Milestones | `milestones[]` du projet |
| Phases | `phases[]` du projet |
| MilestonePhases | Liaisons milestone ↔ phase |
| PhaseLivrables | Liaisons phase ↔ livrable |
| Livrables | Livrables du projet (pour progression) |
