# GDC

## Les différents types de données disponibles
Voici la liste des types de données disponibles sur GDC : 

* Les données relatives aux mutations et aux variations
    * **Raw Simple Somatic Mutation** : Fichiers bruts listant toutes les mutations somatiques détectées (avant filtrage/masquage), souvent contrôlés (accès restreint). Utilisés pour re‑calculer ou vérifier les appels de mutations.​
    * **Simple Germline Variation** : Variations présentes dans l’ADN “normal” (germinal) du patient, par exemple dans le sang. Sert à distinguer ce qui est propre à la tumeur (somatique) de ce qui est hérité.​
    * **Aggregated Somatic Mutation** : Fichiers récapitulatifs où les mutations somatiques sont déjà agrégées et annotées (par gène, type de mutation, etc.). Pratiques pour analyser “quels gènes sont mutés, à quelle fréquence” sans tout retraiter soi‑même.​
    * **Annotated Somatic Mutation** : Mutations somatiques avec annotations fonctionnelles (type de conséquence sur le gène, effet probable, etc.).
Idéal pour des analyses type “quels gènes drivers sont altérés dans PAAD”.​
    * **Masked Somatic Mutation** : Version des mutations où certaines entrées ont été “masquées” (retirées) pour des raisons de confidentialité/qualité (par exemple variants douteux ou information trop sensible). C’est souvent la version à utiliser en accès ouvert.​
    * **Raw CGI Variant** : Variants issus d’une plateforme spécifique (Complete Genomics ou similaire), au format brut. Utile surtout pour des analyses méthodologiques très techniques

* **Copy number (CNV, gains/pertes de copies)**
    * **Raw Intensities / Masked Intensities** Signal brut des puces SNP ou de méthylation (intensité par sonde), avant transformation en “copy number” ou “beta values”. Utilisés si tu veux refaire toute l’analyse CNV/méthylation à partir du signal.​
    * **Copy Number Segment** Régions continues du génome où le nombre de copies est estimé (gain, perte, neutre) à partir des puces ou du séquençage. Sert à repérer des amplifications ou délétions dans la tumeur.​
    * **Masked Copy Number Segment** Version filtrée/masquée des segments de copy number (certaines régions retirées pour confidentialité ou artefacts). C’est souvent la version à utiliser en pratique.​
    * **Gene Level Copy Number** Copy number résumée par gène (ex. gène X = amplification, gène Y = délétion). Directement exploitable pour lier copy number et expression ou pronostic.​
    * **Allele-specific Copy Number Segment**Segments où l’on distingue les deux allèles (maternel/paternel) séparément.Permet d’étudier perte d’hétérozygotie, déséquilibres d’allèle, etc.​

* **Expression ARN / protéine**
    * **Gene Expression Quantification** Quantification de l’expression des gènes (souvent à partir de RNA‑seq), sous forme de counts ou TPM/FPKM. C’est la donnée que tu utilises pour GSVA, signatures transcriptomiques, clustering, etc.​
    * **Isoform Expression Quantification** Expression par isoforme de transcript (différentes versions d’un même gène). Utile si tu t’intéresses à l’épissage ou aux variants d’ARN spécifiques.​
    * **Splice Junction Quantification** Comptage des jonctions d’épissage (où l’ARN saute d’un exon à l’autre). Sert à analyser l’épissage alternatif.​
    * **Differential Gene Expression** Résultats déjà calculés de comparaison d’expression (par ex. tumeur vs normal) pour certains projets. Souvent on préfère recalculer le differential expression soi‑même avec ses propres critères.​
    * **miRNA Expression Quantification** Expression des microARN (petits ARN régulateurs). Utilisée pour étudier la régulation post‑transcriptionnelle et construire des signatures basées sur les miRNA.​
    * **Protein Expression Quantification** Mesure de l’abondance de certaines protéines, généralement via RPPA (reverse‑phase protein array). Permet de lier expression ARN ↔ niveaux protéiques et d’étudier les voies de signalisation au niveau protéine.​

* **Methylation et épigénétique**
    * **Methylation Beta Value** Valeurs bêta de méthylation pour chaque sonde (entre 0 et 1, non méthylé → méthylé). Sert à étudier l’épigénétique (silencing de gènes par méthylation de promoteurs, etc.).​

* **Données cliniques et biospecimens**
    * **Clinical Supplement**