# La matrice d'expression

Pour rappel, quand on fait du RNA-seq : on séquence de l’ARN,on aligne les reads sur le génome et on compte combien de reads tombent sur chaque gène
On produit une matrice d'expression qui se structure en : 
* des gènes en lignes
* des échantillons en colonnes
* des valeurs = niveau d’expression du gène dans l’échantillon

Exemple simplifié :
| gène | patient1 | patient2 | patient3 |
|------|----------|----------|----------|
| TP53 | 123      | 95       | 182      |
| KRAS | 81       | 54       | 66       |
| MYC  | 12       | 8        | 20       |


Ces valeurs peuvent être de différents types selon les normalisations qui ont été opérées ou non :  raw counts, TPM et FPKK, et selon si on différencie le brin `+` et le brin `-` de l'ADN

| nom                     | type                | but                             | utilisé pour             |
| ----------------------- | ------------------- | ------------------------------- | ------------------------ |
| **unstranded**          | raw counts (bruts)  | données directes du séquençage  | **DESeq2**, edgeR        |
| stranded_first / second | raw counts orientés | analyses du sens du transcrit   | cas spécifiques          |
| **TPM**                 | normalisés          | comparaisons entre échantillons | clustering, ML, heatmaps |
| **FPKM**                | normalisés          | comme TPM mais moins robuste    | analyses anciennes       |
| **FPKM-UQ**             | normalisés          | normalisation robuste (TCGA)    | visualisation, portails  |


### Données non normalisées : 
**unstranded raw** est la matrice utilisée pour les analyses d’expression différentielle (avec mes package comme DESeq2, edgeR et limma-voom) parce que :
DESeq2 a besoin de counts bruts. Il calcule lui-même les normalisations statistiques (facteurs d’échelle, dispersion, modèles négatifs binomiaux…).

**stranded_first et stranded_second** : Ce sont les mêmes raw counts, mais permet de différencier deux gènes superposés mais sur des brins opposés
( le génome  à deux sens : le brin “+” et parcouru deans un sens et le brin “−” dans l’autre sens). Certaines librairies RNA-seq conservent cette orientation. Cela permet de mieux quantifier certains gènes antisens Cependant, À moins de faire une analyse très fine d’ARN antisens, ça ne change pas grand-chose. DESeq2 fonctionne très bien avec unstranded.

### Données normalisées : 
**TMP** : TPM = Transcripts Per Million. C’est une normalisation des counts, permet de répondre à la uestion :  "Si on avait un million de transcripts, combien seraient issus de ce gène ?". La normalisatin TPM corrige deux biais : (a) profondeur de séquençage (plus ou moins de reads selon le patient)
et (b) la longueur du gène (Un gène très long va naturellement avoir plus de raw counts.TPM corrige ça pour rendre les échantillons comparables.
ON utilise TPM principalement pour :  le clustering, les heatmaps, le machine learning et visualisation.


**FPKM** Fragments Per Kilobase Per Million mapped reads. C’est une normalisation plus ancienne que TPM.Cette normalisation corrige :la longueur du gène et la profondeur de séquençage. TPM normalise d’abord par longueur, puis par total (plus interprétable) , FPKM normalise dans l’autre ordre (moins stable). TPM est préféré aujourd’hui.


**FPKM Upper Quartile** : C’est une variante de FPKM : au lieu de diviser par le total des reads, on divise par le 75ᵉ percentile des counts (le quartile supérieur). Cela réduit l’impact des gènes très exprimés et rend les échantillons plus comparables dans le cadre de grosses cohortes (comme TCGA)
Beaucoup de portails (comme cBioPortal) utilisent FPKM-UQ pour présenter les données.