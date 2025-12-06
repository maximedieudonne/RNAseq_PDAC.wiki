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


