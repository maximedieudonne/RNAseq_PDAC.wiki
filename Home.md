# Contexte scientifique

Dans le cancer du pancréas (PDAC), même après une chirurgie réussie, le risque de récidive et la survie globale varient énormément d’un patient à l’autre. A travers cette étude nous cherchons à mettre en évidence comment l'intégration multi-omique de données permet de prédire le risque de récidive ou de rechute. Nos données multi-omiques sont les suivantes :  (a) des données tranciptomiques (bulk RNA-seq) couplé à (b) des donnée clinique , et (c) des données single cell.

Les données transcriptomiques (bulk RNA-seq) capturent à la fois l’activité biologique de la tumeur et la composition de son microenvironnement, mais leur interprétation reste complexe car elles reflètent un mélange de multiples types cellulaires (cellules tumorales, stromales, immunitaires…).
C'est pourquoi nous cherchons à les enrichir avec des données single cell afin de répondre à La question centrale de ce projet :

**Peut-on utiliser le transcriptome tumoral enrichi par des signatures dérivées du single-cell pour prédire le pronostic des patients PDAC et mieux comprendre les mécanismes biologiques associés aux tumeurs à haut risque ?**

Autrement dit :
* Quels programmes géniques distinguent les patients à mauvais versus bon pronostic ?
* Quels types cellulaires (CAF, lymphocytes T, macrophages…) influencent le plus la survie ?
* Peut-on combiner ces informations pour construire un score transcriptomique robuste capable d’expliquer ou prédire le risque clinique ?


# Les données d'analyse

Pour ce projet nous allons utilisé les données suivantes

| Source                     | Contenu                             | Niveau               | Rôle dans le pipeline                                      |
| -------------------------- | ----------------------------------- | -------------------- | ---------------------------------------------------------- |
| **TCGA (expression bulk)** | matrice counts (183 tumeurs PAAD)   | échantillon (sample) | Comparer expression high vs low, PCA, DESeq2               |
| **TCGA (clinique)**        | survie, statut vital, âge, stade... | patient              | Définir high/low, modéliser la survie                      |
| **GEO (single-cell)**      | données cellule par cellule         | cellule unique       | Identifier signatures de type cellulaire, interpréter TCGA |


# Méthodes

## Pipeline 
Le pipeline se compose de trois étapes principales : (1) Une analyse différentielle à partir des données Bulk et clinique. 


### 1. Analyse différentielle sur les données Bulk TCGA et clinique.

Premierement nous cherchons à répondre à la question :“Quels gènes / programmes sont associés à un meilleur ou un mauvais pronostic ?”
Pour répondre à cette question nous souhaitons obtenir :
* une table de gènes différentiellement exprimés
* des volcano plots
* un classement de gènes associés au mauvais pronostic

Pour cela, nous allons :
* utiliser les données TCGA-PAAD counts + clinique
* construire os_time, os_event, risk_group (low / high survie)
* créer un objet DESeq2 (dds)
* et executer DESeq2 pour comparer : high-risk vs low-risk

### 2. Estimation de signature par type cellulaire à partir de données Single-cell GEO (GSE212966)
Deuxièment nous chercherons à répondre à la question Quels "gènes caractérisent chaque type cellulaire dans le PDAC ?"
Pour ce faire, nous utiliserons les données  GEO (GSE212966).
* Nous analyserons GSE212966 avec Seurat :QC, normalisation, PCA, UMAP et clustering
* Puis nous identifierons les clusters ( cluster 0 = T cells, cluster 1 = CAF, cluster 2 = tumor cells par exemple)
* Nous utiliserons FindAllMarkers() pour chaque cluster afin d'obtenir des listes de gènes “marqueurs” par type cellulaire.

| cluster | cell_type     | marker_genes                           |
|---------|---------------|-----------------------------------------|
| 0       | Tcell_CD8     | CD8A, CD8B, GZMB, PRF1, LST1…           |
| 1       | CAF           | COL1A1, ACTA2, TAGLN, COL3A1…           |
| 2       | Tumor_cells   | EPCAM, KRT8, KRT18, MSLN…               |


### 3. Déconvolution des données bulk à partir des signature génique par type cellulaire. 

À partir des marqueurs single-cell, on définit des signatures géniques par type cellulaire (cell-type signatures).
Puis on applique ces signatures sur TCGA (bulk) pour estimer, chez chaque patient, un score CAF, score T cell, score Tumor, etc.
Pour cela on utilse GSVA.


## Méthodes d'analyses

### L'analyse différentielle (avec DESeq2)

Cette étape permet de répondre à la question : Quels gènes sont plus exprimés dans le groupe A (ex : high-risk) que dans le groupe B (ex : low-risk) ?.

Pour cette étape nous utilisons le package DESeq2. DESeq2 va : 

* Normaliser : Les tumeurs n’ont pas toutes été séquencées avec la même profondeur. Cela introduit des biais si on compare les patients à partir de 
données brutes. DESes2 calcules des size factor pour rendre les échantillons comparables. 

* Modéliser la variance  :Les gènes très faiblement exprimés ont un bruit énorme. Les gènes très exprimés ont une variance différente.DESeq2 modélise ce comportement avec un modèle de comptage basé sur la loi négative binomiale.

* Tester les différences d'expression. Pour chaque gène : Groupe A vs Groupe B → log2FC + p-value
Exemple : 

| Gène   | mean_A | mean_B | log2FC | pvalue |
|--------|--------|--------|--------|--------|
| TP53   | 150    | 80     | +0.9   | 0.001  |
| COL1A1 | 600    | 200    | +1.6   | 10⁻⁶   |
| CD8A   | 20     | 45     | -1.1   | 0.005  |

ici COL1A1 fortement augmenté dans high-risk, CD8A diminué dans high-risk (moins de T cells)
* Corretion pour tests multiples : On teste ~20 000 gènes → risque de faux positifs.
DESeq2 fournit un p-adj (FDR) pour éviter d’annoncer des résultats faux.

### La déconvolution (avec GSVA)

Pour comprendre la “Déconvolution”, on peut voir TCGA bulk comme un smoothie de plein de types cellulaires mélangés.
La déconvolution, c’est essayer de dire : “Dans ce smoothie (bulk), il y a environ X% de T cells, Y% de CAF, Z% de cellules tumorales.”
Les outils typiques telles que CIBERSORTx (web), MuSiC (R package), EPIC, quanTIseq estiment de vraies proportions (ex : 20% T cells, 40% CAF…) à l'aide d'une matrice de référence (souvent single-cell). Ces outils ont performants mais demande de plus de mise en place.
Dans le cadre de cette étude démonstrative, nous ne cherchons pas forcément des pourcentages précis, mais des scores d’activité de signatures.
C'est pourquoi on utilse GSVA.
A l'aide de la matrice bulk (TCGA) et un ensemble de signatures (listes de gènes : CAF, Tcell, EMT…) GSVA renvoie :

| sample  | CAF_score | Tcell_score | Tumor_score |
|---------|-----------|-------------|-------------|
| TCGA-01 | 0.85      | 0.10        | 0.70        |
| TCGA-02 | 0.20      | 0.65        | 0.75        |

Ce que disent ces scores (exemple) :

* 0.85 CAF_score → profil très stromal
* 0.65 Tcell_score → fort signal immunitaire T
* 0.10 Tcell_score → peu de T cells

Ce n’est pas “20% de CAF”, mais c’est un indice d’enrichissement, ce qui est souvent suffisant pour corréler aux résultats DESeq2, faire des analyses de survie et faire du machine learning






