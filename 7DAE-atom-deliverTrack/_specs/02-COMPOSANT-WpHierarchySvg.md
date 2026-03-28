# Composant Complexe : WpHierarchySvg

> Visualisation SVG en organigramme de la hiérarchie projet → work packages.

---

## Localisation
`src/components/ui/WpHierarchySvg.tsx`

---

## Props

| Prop | Type | Description |
|------|------|-------------|
| `projet` | `Projet` | Projet racine |
| `workPackages` | `Projet[]` | Work packages enfants |
| `onNodeClick` | `(projet: Projet) => void` | Navigation vers le détail |

---

## Fonctionnalités

### 1. Layout en arbre (organigramme)
- Projet racine au sommet
- Work packages répartis horizontalement en dessous
- Support multi-niveaux (WP → sous-WP)
- Algorithme de layout : calcul de largeur par sous-arbre, centrage des nœuds

### 2. Nœuds SVG
- Chaque projet/WP représenté par un rectangle arrondi
- Contenu : nom du projet, statut (badge), type
- Couleur de bordure/fond selon le statut ou le type
- Dimensions fixes par nœud

### 3. Connecteurs SVG
- Lignes verticales et horizontales reliant parent → enfants
- Pattern : ligne verticale depuis le bas du parent, puis horizontale, puis verticales vers chaque enfant
- Style : trait fin, couleur neutre

### 4. Interactivité
- Clic sur un nœud → `onNodeClick(projet)` → navigation vers le détail
- Curseur pointer au survol
- Highlight léger au survol (changement d'opacité ou de fond)

### 5. Dimensionnement
- SVG responsive avec viewBox calculé dynamiquement
- Largeur totale = somme des largeurs de sous-arbres + marges
- Hauteur = nombre de niveaux × hauteur par niveau + marges

### 6. Cas limites
- Aucun WP → affiche uniquement le nœud racine
- Beaucoup de WP → scroll horizontal
- Noms longs → troncature avec ellipsis dans le rectangle

---

## Contexte d'utilisation

Utilisé dans :
- `SyntheseTab` du détail projet (visualisation lecture seule)
- `WorkpackagesTab` du détail projet (avec actions)
