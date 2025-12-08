# Principaux Résultats

## Principale observations sur le micro-environnement

* Les tumeurs PDAC ont beaucoup plus de stroma (fibroblastes, matrice) que les tissus pancréatiques adjacents, ce qui confirme un micro‑environnement très fibrotique.

* Les tumeurs présentent moins de lymphocytes T CD8+ et de CD8+PD1+ que les tissus adjacents, alors que les macrophages CD68+ et les cellules PD1+ totales ne changent pas beaucoup

## PD‑1 / PD‑L1 et échec de l’immunothérapie
* L’expression de PD‑L1 (CD274) est globalement faible au niveau protéique (mIHC) et ARN (scRNA‑seq) dans le PDAC, bien que légèrement plus élevée sur les cellules tumorales que dans le tissu adjacent.

* PD‑1 (PDCD1) n’est pas limité à un sous‑type de lymphocyte T : les cellules PD1+ sont réparties sur plusieurs sous‑populations (naïves, mémoire, régulatrices, etc.), ce qui signifie qu’un anti‑PD1 peut affecter globalement tout le compartiment T

## Modèle pronostique basé sur des “features” immunes

* Les auteurs dérivent de la mIHC un ensemble de “features” quantitatifs (densités de CD8, PD1, CD68, PD‑L1, distances aux tumeurs, proportion de stroma, etc.) et utilisent des modèles de Cox uni‑ puis multivariés pour construire deux scores de risque.

* Ces scores séparent bien les patients en groupes haut/bas risque avec des différences nettes de survie, et les courbes ROC montrent de bonnes performances pour prédire la survie à 1,5, 2 et 3 ans; le score reste un facteur pronostique indépendant après ajustement sur le stade TNM, le grade et CA19‑9.

## Apports du single‑cell RNA‑seq

* L’analyse single‑cell identifie de nombreuses populations cellulaires (fibroblastes, T, B, macrophages, cellules ductales tumorales et normales, etc.) et confirme un stroma plus abondant et une proportion réduite de T CD8+ dans les tumeurs par rapport aux tissus adjacents.

* L’inférence de copy‑number variations distingue les cellules ductales malignes des normales et montre que quelques sous‑clusters de macrophages et de cellules ductales tumorales concentrent l’expression de PD‑L1

## Nouvelles pistes de combinaisons thérapeutiques

* En analysant les paires ligand‑récepteur entre T PD1+ et cellules PD‑L1+ (tumorales et macrophages), l’étude retrouve bien l’axe PD1–PD‑L1 mais met aussi en évidence des interactions comme CCL5–SDC1/4 et SPP1–ITGB1/CD44

* Les auteurs suggèrent que cibler simultanément PD‑L1 et des axes comme CCL5 pourrait améliorer l’efficacité des anti‑PD1/PD‑L1 dans le PDAC, en s’appuyant aussi sur des données précliniques publiées


# Les grands types de cellules identifiés

Les auteurs obtiennent environ 58 000 cellules (≈33 000 tumeur, ≈25 000 tissu adjacent). En comparant les profils d’expression avec des signatures de référence, ils identifient notamment :​

* Cellules ductales (KRT19, EPCAM) : cellules épithéliales des canaux pancréatiques, incluant les cellules tumorales malignes et les ductales normales.
* Fibroblastes / stellate cells (LUM, COL1A1, RGS5) : cellules du stroma qui produisent la matrice extracellulaire.
* Macrophages (CD68) : cellules immunes phagocytaires.
* Lymphocytes T (CD3D, CD4, CD8A) : T CD4, T CD8, sous‑populations PD1+.
* B, plasmocytes, NK, neutrophiles, mastocytes, cellules endothéliales, acinaires, endocrines, Schwann (gènes marqueurs spécifiques comme MS4A1, MZB1, FGFBP2, S100A8, TPASB1, CDH5, PRSS1, CHGA, S100B).

Chaque “type” est donc défini par un petit groupe de gènes typiques fortement exprimés dans ce cluster.