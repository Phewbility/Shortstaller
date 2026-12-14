# Direction artistique — Shortstaller

## Palette

| Nom | Hex | Usage |
|---|---|---|
| Crème atelier | `#FFF8E7` | fond clair, papier d'atelier |
| Encre chantier | `#1C1917` | texte, caisse à outils, bandeau d'avertissement |
| Orange chantier | `#F97316` | accent, rayures diagonales, couvercle |
| Sarcelle | `#0F766E` | poignée, ligne de capacités |
| Jaune éclair | `#FACC15` | éclair, texte d'avertissement |

Fond clair assumé, à rebours des DA sombres des outils d'analyse : Shortstaller est un script d'installation, pas un scanner — registre « chantier / caisse à outils », pas « terminal offensif ».

## Motif

Caisse à outils stylisée (icône originale, aucun logo de marque) frappée d'un éclair pour le « short » du nom — installation express — et coches de checklist pour les étapes enchaînées. Rayures diagonales orange en filigrane, comme un marquage de chantier. Le bandeau noir/jaune porte le statut honnête plutôt qu'un slogan : root requis, non idempotent, relire avant d'exécuter.

## Typographie

Sans système (Segoe UI / Helvetica / Arial) pour le titre, monospace (Consolas / Menlo) pour la liste d'outils. Aucune police externe, fond explicite lisible en thème clair comme sombre de GitHub.

## Déclinaisons

- `assets/banner.svg` : 1280×640, tagline courte descriptive (« Bootstrap pentest Linux en un script Bash » — le dépôt n'avait ni README ni tagline), avertissement intégré à l'image.
- `assets/architecture.svg` : 1280×720, flux garde root → nala → téléchargements → config locale → Docker, avec l'absence de `set -e` et la non-idempotence écrites dans le schéma.
