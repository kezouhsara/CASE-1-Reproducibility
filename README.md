# Independent Reproducibility Analysis – CASE 1
## 1. Introduction
### 2.1 Immunohistochimie (IHC)
#### 2.1.1 La méthode et les paramètres :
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
| Analysis |  | Threshold | DAB% area |
| --- | --- | --- |
| Our study | 0–90 | 15.618% |
| NORTHBRIDGE REANALYSIS | 0-75 | 11.651% |
| NORTHBRIDGE | 0-75 | 11.8809% |
Avec notre seuil initial (0–90), la surface positive était de 15,618 %, contre 11,651 % avec le seuil de 0–75. 
Cette diminution montre que le choix du seuil influence directement la quantification du marquage DAB : le seuil plus élvé permet de détecter une surface positive plus important et le seuil faible reduit la surface mesurée 
### 2.2 Immunofluorescence : 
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
On a séparé les canaux de fluorescence (vert = vivant, rouge = mort) et on a enlevé le bleu.
Ensuite on a fait un seuil sur chaque canal. Comme le fond était blanc, on a inverser l’image binaire, sinon Fiji comptait le fond au lieu des cellules. Puis on a utilisé Analyze Particles pour compter.
### 2.3.1Limites de la méthode :
les trop petits bouts de cellules sont parfois comptés comme des objets à part, les cellules qui se touchent sont comptées comme une seule.


### 2.4 Python analysis
## 3. FAIR evaluation and data quality
## 4. Results and comparison
### 4.1 IHC
### 4.2 Immunofluorescence
### 4.3 Viability
### 4.4 Scientific verdict
## 5. Limitations
## 6. Reproducibility information
## 7. File links
