# Composant Complexe : MilestoneGantt

> Diagramme de Gantt pour visualiser les jalons et releases d'un projet sur une timeline.

---

## Localisation
`src/components/ui/MilestoneGantt/` (8 fichiers)

## Fichiers
| Fichier | Rôle |
|---------|------|
| `index.tsx` | Composant principal |
| `GanttControls.tsx` | Contrôles de navigation/zoom |
| `GanttTooltip.tsx` | Tooltip au survol |
| `LeftPanel.tsx` | Panneau gauche (labels) |
| `LegendPopover.tsx` | Légende des couleurs |
| `MilestonesTrack.tsx` | Piste des jalons (triangles/losanges) |
| `ReleaseBars.tsx` | Barres des releases en overlay |
| `useTooltip.ts` | Hook de gestion du tooltip |
| `types.ts` | Types spécifiques |

---

## Props principales

| Prop | Type | Description |
|------|------|-------------|
| `milestones` | `Milestone[]` | Jalons du projet |
| `releases` | `Release[]` | Releases associées (overlay) |
| `phases` | `ProjectPhase[]` | Phases du projet (optionnel) |

---

## Fonctionnalités

### 1. Piste des jalons (MilestonesTrack)
- Jalons représentés comme des triangles rouges ou losanges sur une ligne horizontale unique
- Position horizontale = datePrevue du jalon
- Taille et couleur selon le type de jalon (G2/G5/G7/G9/CUSTOM)
- Palette de 10 couleurs cycliques par index de jalon

### 2. Barres de releases en overlay
- Barres horizontales semi-transparentes en arrière-plan
- Couleur selon statut release
- Permettent de voir la relation temporelle milestone/release

### 3. Modes de vue
- Mois, Trimestre, Année (identique à ReleaseGantt)
- Navigation par flèches (décalage de la fenêtre)
- Plage fixe par mode

### 4. Tooltip au survol
- Sur les jalons : nom, type, dates prévue/réelle, statut, phases liées
- Sur les releases : nom, version, dates, statut
- Hook `useTooltip` gère l'affichage/masquage avec délai

### 5. Légende (LegendPopover)
- Popover affichant la correspondance couleur ↔ jalon
- Palette de couleurs par type/index de milestone
- Accessible via icône dans les contrôles

### 6. Panneau gauche (LeftPanel)
- Labels des pistes (jalons, releases)
- Alignement vertical synchronisé

### 7. Contrôles (GanttControls)
- Sélecteur de plage de dates (date début / date fin)
- Boutons de mode (Mois / Trimestre / Année)
- Flèches de navigation
- Bouton légende

---

## Différences avec ReleaseGantt

| Aspect | ReleaseGantt | MilestoneGantt |
|--------|-------------|----------------|
| Entité principale | Releases (barres) | Milestones (marqueurs) |
| Overlay | — | Releases en arrière-plan |
| Interaction drag | Oui (move + resize) | Non |
| Palette couleurs | Par statut release | Par index/type milestone |
| Légende | Non | Oui (LegendPopover) |
