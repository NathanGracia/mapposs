# Mapposs

Jeu de géographie : dessinez les frontières des pays de mémoire sur une carte vierge de l'Europe.

## Comment jouer

Un pays vous est annoncé. La carte est vierge — pas de frontières. Tracez son contour à main levée, puis validez. Le score mesure le recouvrement (IoU) entre votre tracé et la vraie frontière.

**Contrôles :**
- **Dessiner** : clic gauche glissé — chaque trait relâché devient une forme fermée. Faites plusieurs traits pour les grandes îles (Crète, Sicile, Corse…).
- **Annuler le dernier trait** : bouton « Annuler le trait »
- **Zoom** : molette, centré sur le curseur
- **Déplacer la carte** : clic droit glissé (ou clic gauche après validation)
- **Retour vue d'ensemble** : double-clic

## Système de score

Le score est l'**IoU** (Intersection over Union) entre votre tracé et le vrai polygone du pays, calculé par rasterisation pixel à pixel.

- Les petits îlots (< 1,5 % de la surface totale) sont exclus du calcul — les ignorer ne coûte rien.
- À la validation, trois zones s'affichent : **vert** = bien vu, **rouge** = dessiné en trop, **hachures** = territoire manqué.

## Calques disponibles (activables/désactivables)

| Calque | Description |
|--------|-------------|
| Relief | Ombrage calculé depuis les tuiles d'élévation AWS Open Data (terrarium z4) |
| Fleuves | Réseau hydrographique Natural Earth 50m — grands fleuves + cours secondaires |
| Lacs | Lacs Natural Earth 50m |
| Capitales | ~50 capitales d'État en fenêtre Europe. **Masquées pendant le tracé** pour ne pas trahir la position du pays cible, révélées à la validation. |

## Stack technique

Un seul fichier `index.html`, aucune dépendance locale, aucun serveur.

| Bibliothèque | Usage |
|---|---|
| [D3 v7](https://d3js.org) | Projection cartographique (conique conforme), chemins SVG/Canvas, transitions |
| [TopoJSON client v3](https://github.com/topojson/topojson-client) | Décodage des frontières Natural Earth |
| [world-atlas 2](https://github.com/topojson/world-atlas) | Données des pays (Natural Earth 50m, TopoJSON) |
| [Natural Earth vector](https://github.com/nvkelso/natural-earth-vector) | Fleuves, lacs, capitales (GeoJSON via jsDelivr) |
| [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) | Tuiles d'élévation terrarium (CORS ouvert, sans clé) |

Les calques raster (relief, fleuves, lacs) sont précalculés au chargement dans des canvas hors-écran, puis transformés géométriquement lors du zoom/déplacement pour rester fluides sans disparaître.

Les tracés sont stockés en coordonnées géographiques (lon/lat) pour rester collés à la carte quelle que soit la vue.

## Lancer le jeu

Ouvrir `index.html` dans un navigateur moderne (Chrome, Firefox, Edge). Une connexion internet est nécessaire au premier chargement pour récupérer les données cartographiques depuis les CDN.

## Pays jouables

20 pays européens : France, Espagne, Allemagne, Italie, Pologne, Royaume-Uni, Norvège, Suède, Finlande, Ukraine, Roumanie, Portugal, Grèce, Irlande, Islande, Autriche, Suisse, Hongrie, Bulgarie, Biélorussie.
