# Composant Complexe : ReleaseGantt

> Diagramme de Gantt interactif pour visualiser les releases d'un produit sur une timeline.

---

## Localisation
`src/components/ui/ReleaseGantt/` (7 fichiers)

## Fichiers
| Fichier | Rôle |
|---------|------|
| `index.tsx` | Composant principal, orchestration |
| `GanttControls.tsx` | Contrôles de navigation et zoom |
| `GanttTooltip.tsx` | Tooltip au survol des barres |
| `LeftPanel.tsx` | Panneau gauche avec noms des releases |
| `ReleaseBars.tsx` | Rendu des barres horizontales |
| `SettingsPopup.tsx` | Popup de paramètres d'affichage |
| `useDragBar.ts` | Hook pour le drag-to-resize |
| `types.ts` | Types TypeScript spécifiques |

---

## Props principales

| Prop | Type | Description |
|------|------|-------------|
| `releases` | `Release[]` | Releases à afficher |
| `livrables` | `Map<string, Livrable[]>` | Livrables par releaseId |
| `onReleaseUpdate` | `(release: Release) => void` | Callback après modification |
| `columnOrder` | `string[]` | Ordre des colonnes (optionnel) |

---

## Fonctionnalités

### 1. Barres horizontales par release
- Position horizontale = dateDebut → dateLivraisonPrevue
- Couleur selon statut release (RELEASE_STATUT_COLORS de constants.ts)
- Hauteur fixe, espacement vertical constant
- Date de livraison réelle affichée si disponible (marqueur distinct)

### 2. Modes de vue temporelle
- **Mois** : chaque colonne = 1 mois, granularité fine
- **Trimestre** : chaque colonne = 1 trimestre
- **Année** : chaque colonne = 1 année, vue macro
- Changement de mode via boutons dans GanttControls

### 3. Navigation temporelle
- Flèches gauche/droite pour décaler la fenêtre de temps
- La plage affichée est fixe (nombre de colonnes constant par mode)
- Grille verticale avec séparations par période

### 4. Drag-to-move
- Clic + glisser sur le corps de la barre → déplace la release entière
- Conserve la durée, décale dateDebut et dateLivraisonPrevue
- Feedback visuel pendant le drag (opacité réduite)
- Au relâchement → appel `onReleaseUpdate` avec les nouvelles dates

### 5. Drag-to-resize
- Poignées aux extrémités gauche et droite de la barre
- Glisser la poignée droite → modifie dateLivraisonPrevue
- Glisser la poignée gauche → modifie dateDebut
- Hook `useDragBar` gère l'état et les calculs de dates

### 6. Click-to-edit
- Clic simple sur une barre → ouvre une modal d'édition
- Modal avec formulaire de dates (dateDebut, dateLivraisonPrevue)
- Validation et sauvegarde via API

### 7. Tooltip au survol
- Apparaît après un délai court
- Affiche : nom release, version, dates, statut, nombre de livrables
- Position dynamique (suit le curseur, évite les bords)
- Se masque au mouseLeave

### 8. Panneau gauche (LeftPanel)
- Liste des noms de releases
- Aligné verticalement avec les barres correspondantes
- Scroll synchronisé avec le panneau principal

### 9. Popup de paramètres (SettingsPopup)
- Icône engrenage en haut à droite
- Toggle affichage de la charge (workload overlay)
- Toggle affichage du statut (couleur des barres)
- Pattern draft/apply/cancel (état brouillon → Apply pour valider)

### 10. Marqueurs temporels
- Ligne verticale "aujourd'hui" (trait rouge pointillé)
- Mois/trimestre courant surligné légèrement

---

## Calculs de positionnement

- Conversion date → position pixel : interpolation linéaire dans la plage visible
- Snap à la grille optionnel (jours/semaines selon le zoom)
- Gestion des releases hors plage visible (clipping)
