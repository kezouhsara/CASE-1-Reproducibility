# Northbridge Institute for Experimental Pharmacology
## Rapport initial — ASTER | CASE 1

Nous avons analysé le lot d’images simulées du CCR. Les valeurs ci-dessous sont les estimations obtenues avant l’export du tableau partagé ; Westhaven a réanalysé les mêmes images sans refaire d’expérience.

### Immunohistochimie (EpCAM)
Méthode : DAB après déconvolution H-DAB, intervalle 0–75 pour tous les champs. Mesure sur l’image entière, en pourcentage de surface sélectionnée.

| Condition | Moyenne des 3 champs (%) |
|---|---:|
| Négatif | 0.00 |
| Positif non traité | 40.82 |
| Traité | 9.77 |

Variation relative (positif vers traité) : diminution de 76.06 % (une valeur négative indique une augmentation).

### Immunofluorescence
Méthode : intensité moyenne du canal rouge après binarisation (pixels ≥ 50 = 255, autres = 0). Mesures sur l’image entière, unité de gris 0–255. Négatif : 0.00 ; positif : 135.57 ; traité : 42.19.

### Comptage vivant/mort
Séparation des canaux, seuil 80–255, taille minimale 200 px², pas de maximum, circularité 0–1, objets de bordure exclus, sans Watershed.

| Champ | Objets verts | Objets rouges | Viabilité apparente (%) |
|---|---:|---:|---:|
| Avant | 52 | 5 | 91.23 |
| Après | 28 | 27 | 50.91 |

### Interprétation de notre équipe
La forte baisse de surface positive suggère une disparition presque complète du signal ; la fluorescence binarisée nous paraît confirmer une baisse d’intensité.

Les valeurs individuelles figurent dans l’export commun `measurements_raw.csv`. Les paramètres indiqués sont ceux déclarés par notre équipe ; le contrôle de la qualité de l’export et des mesures reste à effectuer.
