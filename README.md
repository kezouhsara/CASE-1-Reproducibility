[Results NORTHBRIDGE THRESHOLD IHC_TRT_03.csv](https://github.com/user-attachments/files/36818397/Results.NORTHBRIDGE.THRESHOLD.IHC_TRT_03.csv)# Independent Reproducibility Analysis – CASE 1
## 1. Introduction : 
Le Groupe 2 s'occupe du CASE 1 : « La crise de la reproductibilité » 
Ce cas porte sur la reproductibilité des résultats scientifiques dans une étude sur le cancer colorectal (CCR). 
L'étude se concentre sur le marqueur EpCAM et utilise des images d'immunohistochimie (IHC), d'immunofluorescence (IF)et des tests de viabilité cellulaire.

## Objectif :
Faire une expertise indépendante des résultats présentés par deux laboratoires, Northbridge et Westhaven. Ils ont analysé les mêmes images mais sont arrivés à des conclusions différentes. On doit donc refaire nos propres mesures, évaluer la qualité des données et identifier les causes possibles des diferences méthodologiques entre leurs résultats

Tout ce travail se fait dans une démarche de science ouverte : appliquer les principes FAIR et garantir la transparence, la traçabilité et la reproductibilité de nos analyses

### 2.1 Immunohistochimie (IHC)
#### 2.1.1 La méthode et les paramètres :
<img width="277" height="304" alt="Threshold settings" src="https://github.com/user-attachments/assets/d27f286a-c2ee-4a1b-b592-e15928719828" />

Après déconvolution de couleur (vecteur H-DAB), on a gardé uniquement le canal 2 (le DAB marron). On a ensuite appliqué un seuil de 0 à 90, puis mesuré la fraction de surface (Area Fraction avec Limit to Threshold).
Le seuil 0-90 a été choisi sur l’image IHC_POS_01 parce que le marquage marron était le plus clair avec ce seuim et on l’a appliqué exactement pareil sur les 9 images pour que les conditions restent comparables.
#### 2.1.2 Rôle des contrôles :
Les IHC_NEG (sans anticorps primaire/ sans traitement) servent à vérifier qu’il n’y a pas de bruit de fond ou de signal non spécifique.
Les IHC_POS (non traités) permettent de confirmer que le marquage anti-EpCAM fonctionne bien et de voir le niveau normal d’expression avant traitement.
#### 2.1.3 Signification des mesures :
La valeur dab_area_pct indique le pourcentage de la surface de l’image qui est positive pour EpCAM.
Pour pouvoir comparer correctement les conditions, il faut utiliser les mêmes paramètres et type de mesure, même déconvolution, même seuil 0-90.
#### 2.1.4 Comparaison avec Northbridge (seuil 0-75) :
Notre résultat de fiji avec le seuil de Northbridge (11.651%) est proche de leur valeur (11,8809 %)
[Uploading Result ,%Area,MinThr,MaxThr
1,11.651,0,75
s NORTHBRIDGE THRESHOLD IHC_TRT_03.csv…]()

| Analysis | Threshold | DAB% area |
| --- | --- | --- |
| Our study | 0–90 | 15.618% |
| NORTHBRIDGE REANALYSIS | 0-75 | 11.651% |
| NORTHBRIDGE | 0-75 | 11.8809% |

Avec notre seuil initial (0–90), la surface positive était de 15,618 %, contre 11,651 % avec le seuil de 0–75. 
Cette diminution montre que le choix du seuil influence directement la quantification du marquage DAB : le seuil plus élvé permet de détecter une surface positive plus important et le seuil faible reduit la surface mesurée 
### 2.2 Immunofluorescence : 
<img width="288" height="453" alt="Set Measurements MEAN_RED" src="https://github.com/user-attachments/assets/8b50970d-25fc-43ff-9b3f-1690c0632db7" />

On a séparé les canaux et mesuré la moyenne d’intensité (Mean gray value) uniquement sur le canal rouge (signal EpCAM) sur l’image entière.
#### 2.2.1 Comparaison avec les laboratoires
| Condition | nos mesure | Westhaven | Northbridge |
| --- | --- | --- | --- |
| IF_NEG | 1.578 | 1.5784 | 0.0000 |
| IF_POS | 64.045 | 64.0450 | 135.5730 |
| IF_TRT | 28.813 | 28.8132 | 42.1931 |

Notre laboratoire et Westhaven : Les résultats sont identiques, puisque les deux laboratoires utilisent la même méthode, sans binarisation. Les mesures sont donc comparables.
Northbridge : Les résultats sont différents par ce que la binarisation appliquée avec un seuil de 50. Cette méthode elle transforme les pixels en deux valeurs (0 ou 255), ce qui modifie la quantification du signal.
La méthode sans binarisation permet de conserver les intensités originales du signal EpCAM, tandis que la binarisation permet de sélectionner uniquement les pixels dépassant un certain seuil. Les deux méthodes ne mesurent donc pas exactement la même chose, ce qui explique les différences entre les résultats.
### 2.3 Comptage vivant/mort
<img width="254" height="306" alt="Analyze particles" src="https://github.com/user-attachments/assets/75e5f530-a039-4811-becf-ac2732aecdd9" />

On a séparé les canaux de fluorescence (vert = vivant, rouge = mort) et on a enlevé le bleu.
Ensuite on a fait un seuil sur chaque canal. Comme le fond était blanc, on a inverser l’image binaire, sinon Fiji comptait le fond au lieu des cellules. Puis on a utilisé Analyze Particles pour compter.
### 2.3.1Limites de la méthode :
les trop petits bouts de cellules sont parfois comptés comme des objets à part, les cellules qui se touchent sont comptées comme une seule.

### 2.4 Analyse des données avec Python : 
Le notebook analysis_starter.ipynb countien 
contrôle et nettoyage des données des mesures des laboratoires (`measurements_raw.csv`, 34 lignes)
Nos mesures indépendantes (`fiji_results.csv`, 16 lignes) ont été examinées avec Python (pandas), les synthèses IHC et viabilité, le tableau d’immunofluorescence et deux figures
## 3. FAIR evaluation and data quality
Findable (facile à trouver) : les fichiers et images ont des noms explicites. Aucun identifiant pérenne (DOI) n’a été relevé
Accessible : les données sont fournies dans le dossier et déposées dans notre dépôt Git
Interopérable : le format CSV est ouvert et les colonnes sont structurées
Refusable (réutilisable) : toutes les fichiers d’étude son de forme réutilisation nécessite seulement la préciser la source et les conditions de mesure

### 3.1 Problèmes identifiés dans measurements_raw.csv

| Problème | Ligne concernée | Décision |
|---|---|---|
| Doublon exact | IHC_NEG_01 (Northbridge) | supprimé |
| Doublon exact | IHC_NEG_02 (Westhaven) | supprimé |
| Valeur manquante | IHC_NEG_02 (Northbridge) | supprimée |
| Valeur impossible (140 %) | IHC_TRT_03 (Westhaven) | supprimée |

Après nettoyage 30 lignes des laboratoires et nos 16 mesures sont conservées soit 46 lignes, les différences entre laboratoires ont été conservées
Fichiers : [données nettoyées](results/measurements_clean.csv), [données comparées](results/comparison_all.csv)

### 3.2 Les conséquences de cette étape 
La valeur de 140 % modifié la conclusion : la moyenne « Treated » de Westhaven serait de 65,87 % supérieure au contrôle positif (55,51 %). Après le nettoyage elle est de 28,80 %, mais repose sur deux images seulement

## 4. Results and comparison
### 4.1 IHC
| Équipe | Positive | Treated | Variation |
|---|---|---|---|
| Independent | 44,06 % (n=3) | 13,17 % (n=3) | −70 % |
| Northbridge | 40,82 % (n=3) | 9,77 % (n=3) | −76 % |
| Westhaven | 55,51 % (n=3) | 28,80 % (n=2) | −48 % |

Le marquage diminue après traitement dans les trois séries mais le pourcentage de la diminution varie entre les groupes

### 4.2 Immunofluorescence
| Équipe | Negative | Positive | Treated | Variation |
|---|---|---|---|---|
| Independent | 1,58 | 64,05 | 28,81 | −55 % |
| Northbridge | 0,00 | 135,57 | 42,19 | −69 % |
| Westhaven | 1,58 | 64,05 | 28,81 | −55 % |

La tendance est la même dans les trois séries par ailleurs les intensités de Northbridge sont plus élevées donc on ne peut pas comparer les valeurs directement 

### 4.3 Viability
Viabilité (%) = vivantes / (vivantes + mortes) × 100
| Équipe | Before | After |
|---|---|---|
| Independent | 59,5 % (119/200) | 64,3 % (81/126) |
| Northbridge | 91,2 % (52/57) | 50,9 % (28/55) |
| Westhaven | 98,1 % (52/53) | 52,2 % (24/46) |

Les laboratoires observent une forte diminution ce qui contredit nos résultats
Nos comptages portent sur des objets détectés : des fragments peuvent être comptés séparément et des cellules accolées comme une seule

### 4.4 Origine des divergences
Seuil IHC : 0–75 (Northbridge), 0–90 (nous), 0–150 (Westhaven) : la surface positive moyenne augmente avec la borne supérieure : 40,82 %, 44,06 % puis 55,51 %

Fluorescence : binarisation chez Northbridge seulement

Comptage : taille minimale de 200 px² (Northbridge) contre 1000 px² (Westhaven) avec 1000 px², Westhaven exclut des objets que Northbridge compte avec 200 px²

Qualité de l’export : Westhaven rapporte 30,68 % pour les images traitées (−44,72 %), alors que l’export contient la valeur 140 % pour IHC_TRT_03

Les valeurs de Northbridge ne sont pas comparables aux autres car le canal rouge a été binarisé (seuil ≥ 50) avant la mesure

## 5. Limitations
## 6. Reproducibility information
## 7. File links
