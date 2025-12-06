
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






