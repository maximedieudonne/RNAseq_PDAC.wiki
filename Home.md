# Contexte scientifique

Dans le cancer du pancréas (PDAC), même après une chirurgie réussie, le risque de récidive et la survie globale varient énormément d’un patient à l’autre. Or, les données transcriptomiques (bulk RNA-seq) capturent à la fois l’activité biologique de la tumeur et la composition de son microenvironnement, mais leur interprétation reste complexe car elles reflètent un mélange de multiples types cellulaires (cellules tumorales, stromales, immunitaires…).

La question scientifique/clinique centrale de ce projet est donc :

**Peut-on utiliser le transcriptome tumoral enrichi par des signatures dérivées du single-cell pour prédire le pronostic des patients PDAC et mieux comprendre les mécanismes biologiques associés aux tumeurs à haut risque ?**

Autrement dit :
* Quels programmes géniques distinguent les patients à mauvais versus bon pronostic ?
* Quels types cellulaires (CAF, lymphocytes T, macrophages…) influencent le plus la survie ?
* Peut-on combiner ces informations pour construire un score transcriptomique robuste capable d’expliquer ou prédire le risque clinique ?

Cette question s’inscrit dans une problématique actuelle en oncologie :
réduire l’hétérogénéité clinique du PDAC et mieux stratifier les patients grâce à l’intégration multi-omique.

# Le pipeline Globale. 

Pour ce projet nous allons utilisé les données suivantes

| Source                     | Contenu                             | Niveau               | Rôle dans le pipeline                                      |
| -------------------------- | ----------------------------------- | -------------------- | ---------------------------------------------------------- |
| **TCGA (expression bulk)** | matrice counts (183 tumeurs PAAD)   | échantillon (sample) | Comparer expression high vs low, PCA, DESeq2               |
| **TCGA (clinique)**        | survie, statut vital, âge, stade... | patient              | Définir high/low, modéliser la survie                      |
| **GEO (single-cell)**      | données cellule par cellule         | cellule unique       | Identifier signatures de type cellulaire, interpréter TCGA |

