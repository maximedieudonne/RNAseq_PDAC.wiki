# Résultats

## Listes des gènes principalement down- et up- régulés chez les low OS.

Top 10 gènes up-régulés

| Rang | gène        | log2FC   | padj           |
|------|-------------|----------|----------------|
| 1    | GAST        | 4.459240 | 2.359120e-15   |
| 2    | C6orf58     | 4.347818 | 1.980074e-29   |
| 3    | DEFA5       | 4.308929 | 1.617033e-05   |
| 4    | SCGB2A2     | 3.565797 | 4.310902e-03   |
| 5    | DEFA6       | 2.923569 | 1.427851e-03   |
| 6    | CLCA1       | 2.750060 | 1.078615e-05   |
| 7    | LINC01602   | 2.729544 | 1.943057e-08   |
| 8    | SRRM4       | 2.657534 | 9.959209e-12   |
| 9    | AC025756.1  | 2.564300 | 1.353265e-04   |
| 10   | ITLN1       | 2.555829 | 1.155080e-06   |


Top 10 gènes down-régulés

| Rang | gène        | log2FC    | padj           |
|------|-------------|-----------|----------------|
| 1    | AC244102.3  | -3.957591 | 1.079951e-03   |
| 2    | PAX7        | -3.436281 | 1.330578e-05   |
| 3    | KLK2        | -2.810126 | 3.614676e-07   |
| 4    | STYXL2      | -2.442248 | 2.630478e-07   |
| 5    | KRT16P6     | -2.355196 | 4.225059e-06   |
| 6    | KRT17P3     | -2.262996 | 1.155080e-06   |
| 7    | SMYD1       | -2.160487 | 3.077936e-03   |
| 8    | KRT14       | -2.057262 | 3.406234e-06   |
| 9    | LY6D        | -2.041160 | 6.849963e-05   |
| 10   | GKN1        | -2.007578 | 1.209569e-02   |



## 1. Vue d’ensemble des résultats

L’analyse différentielle (DESeq2) comparant les patients High OS vs Low OS révèle un ensemble cohérent de gènes dont l’expression distingue fortement les deux groupes de survie. 

En particulier :

* Les patients Low OS (mauvais pronostic) présentent une sur-expression importante de gènes liés à la différenciation intestinale / paneth-like / mucosal immunity.
* Les patients High OS montrent une sur-expression de gènes kératiniques, épithéliaux basaux et développementaux, possiblement associés à un état tumoral moins agressif ou à une moindre plasticité cellulaire.

Cette signature globale suggère des phénotypes tumoraux distincts pouvant refléter des différences dans : 
* la composition cellulaire tumorale,
* le degré de dédifférenciation,
* la plasticité épithéliale,
* les interactions immunitaires locales.


## 2. Gènes up-régulés dans Low OS : vers un phénotype mucosal / sécrétoire / paneth-like

* GAST (Gastrin) : Hormone gastro-intestinale impliquée dans la prolifération des cellules épithéliales.
Sur-exprimée dans certaines tumeurs digestives.
En PDAC, une expression augmentée peut être associée à une signalisation pro-proliférative.

* DEFA5 / DEFA6 (Defensins α) : Marqueurs typiques des cellules de Paneth de l'intestin.
Dans le PDAC, leur expression ectopique signale :
    * une plasticité épithéliale accrue,
    * un programme de différenciation intestinale anormale,
    * potentiellement lié à un état agressif.

La présence de gènes paneth-like dans des tumeurs pancréatiques est un phénomène rapporté dans certaines formes hautement agressives adoptant des programmes d'identité intestinale.

* SCGB2A2 (Secretoglobin)
    * Généralement associée aux épithéliums sécrétoires.
    * Peut indiquer une composante sécrétoire exacerbée dans les tumeurs à mauvais pronostic.

* CLCA1
    * Lié à la fonction mucosale intestinale et au remodelage épithélial.
    * Souvent co-exprimé avec des gènes de type goblet cell.

* LINC01602, AC025756.1
    * lncRNAs associés dans plusieurs études à la régulation du cancer GI.
    * Possiblement impliqués dans la survie tumorale et l'échappement immunitaire.

* ITLN1 (Intelectin-1)
    * Glycoprotéine impliquée dans l'immunité innée de la muqueuse.
    * Sur-exprimée dans plusieurs cancers agressifs et liée à l’inflammation tumorale.
