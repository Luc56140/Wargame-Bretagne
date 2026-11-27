# Wargame-Bretagne

Carte de wargame zonée de la Bretagne pendant la guerre de Succession de Bretagne (1352-1355), construite à partir de la carte historique fournie.

**Règle fondamentale : 51 zones, chaque zone contient une seule ville** — pas de zone sans ville, pas de ville partagée entre deux zones.

## Fichiers

- `carte_wargame_bretagne.png` — carte 3200×2400 : zones colorées par camp, villes numérotées, noms, légende, échelle
- `carte_wargame_bretagne.svg` — version vectorielle (modifiable, zoom sans perte)
- `zones_wargame.json` — données de jeu pour chaque zone :
  - `id` : numéro affiché sur la carte
  - `ville` : unique ville de la zone
  - `camp` : `Français/Blésois` ou `Anglais/Montfortistes`
  - `centre_px` : centre de la zone en pixels (repère de la carte PNG)
  - `superficie_km2` : superficie approximative
  - `voisines` : liste des zones adjacentes (pour les déplacements/combat)

## Camps

Style « carte ancienne » : fond parchemin vieilli (grain, taches, vignettage), encres sépia, lavis aquarellés, hachures de côtes, lignes de rhumb, rose des vents, cartouche de titre et cadre décoratif.

- Lavis **bleutés** : zones tenues par les Français et les Blésois (29 zones)
- Lavis **rosés** : zones tenues par les Anglais et les Montfortistes (22 zones)

## Géographie

Côtes réelles (Natural Earth 10m) et coordonnées réelles des villes ; les zones sont des cellules de Voronoï autour de chaque ville, nettoyées pour rester contiguës (seules 4 micro-enclaves géographiques subsistent : île de Cézembre, presqu'île de Rhuys, pointe Saint-Mathieu, rive sud de la Loire).
