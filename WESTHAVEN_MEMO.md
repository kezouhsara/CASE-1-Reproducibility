# Westhaven Centre for Scientific Reproducibility
## Note de réanalyse — ASTER | CASE 1

Nous avons analysé le lot d’images simulées du CCR. Les valeurs ci-dessous sont les estimations obtenues avant l’export du tableau partagé ; Westhaven a réanalysé les mêmes images sans refaire d’expérience.

### Immunohistochimie (EpCAM)
Méthode : DAB après déconvolution H-DAB, intervalle 0–150 pour tous les champs. Mesure sur l’image entière, en pourcentage de surface sélectionnée.

| Condition | Moyenne des 3 champs (%) |
|---|---:|
| Négatif | 0.00 |
| Positif non traité | 55.51 |
| Traité | 30.68 |

Variation relative (positif vers traité) : diminution de 44.72 % (une valeur négative indique une augmentation).

### Immunofluorescence
Méthode : intensité moyenne des pixels du canal rouge, sans binarisation. Mesures sur l’image entière, unité de gris 0–255. Négatif : 1.58 ; positif : 64.05 ; traité : 28.81.

### Comptage vivant/mort
Séparation des canaux, seuil 80–255, taille minimale 1000 px², pas de maximum, circularité 0–1, objets de bordure exclus, sans Watershed.

| Champ | Objets verts | Objets rouges | Viabilité apparente (%) |
|---|---:|---:|---:|
| Avant | 52 | 1 | 98.11 |
| Après | 24 | 22 | 52.17 |

### Interprétation de notre équipe
Le signal IHC résiduel est important. Notre filtre de taille élimine les éléments non cellulaires ; nous considérons notre comptage comme définitif.

Les valeurs individuelles figurent dans l’export commun `measurements_raw.csv`. Les paramètres indiqués sont ceux déclarés par notre équipe ; le contrôle de la qualité de l’export et des mesures reste à effectuer.
