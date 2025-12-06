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