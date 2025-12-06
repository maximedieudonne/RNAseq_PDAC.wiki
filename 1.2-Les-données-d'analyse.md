
# Les données d'analyse

Pour ce projet nous allons utilisé les données suivantes

| Source                     | Contenu                             | Niveau               | Rôle dans le pipeline                                      |
| -------------------------- | ----------------------------------- | -------------------- | ---------------------------------------------------------- |
| **TCGA (expression bulk)** | matrice counts (183 tumeurs PAAD)   | échantillon (sample) | Comparer expression high vs low, PCA, DESeq2               |
| **TCGA (clinique)**        | survie, statut vital, âge, stade... | patient              | Définir high/low, modéliser la survie                      |
| **GEO (single-cell)**      | données cellule par cellule         | cellule unique       | Identifier signatures de type cellulaire, interpréter TCGA |

