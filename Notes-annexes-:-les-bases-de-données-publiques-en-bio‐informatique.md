
# Base de données publiques en Bio-informatique

Dans cette étude nous nous basons sur des données publiques disponibles sur le TCGA : The Cancer Genome Atlas
C’est le plus grand projet public de génomique du cancer jamais réalisé, lancé par le NCI (National Cancer Institute) et le NHGRI (National Human Genome Research Institute). Entre 2005 et 2020, TCGA a collecté et analysé plus de 11 000 tumeurs provenant de 33 types de cancer.
Il s'agit d'une plateforme multi-omiques complètes.

| Type de données        | Description                           |
|------------------------|----------------------------------------|
| RNA-seq                | expression génique                     |
| miRNA-seq             | expression des microARN                |
| WES/WGS                | mutations somatiques, variants germinaux |
| CNV                    | variations du nombre de copies         |
| Methylation            | profils épigénétiques                  |
| Proteomics (RPPA)      | niveaux protéiques                     |
| Histologie (WSI)       | images microscopiques H&E              |
| Cliniques              | survie, âge, sexe, stade, traitements  |


Grace à ces données nous pouvons par exemple : 
* créer des signatures transcriptomiques
* comparer groupes tumoraux / sous-types
* faire de la survie (Kaplan-Meier, Cox, ML)
* prédire une réponse au traitement
* faire du clustering, PCA, t-SNE
* tester des pipelines complets (DESeq2, limma, scikit-learn)

Il existe d'autre base de données : 

* GTEx (Genotype-Tissue Expression) : https://www.gtexportal.org/home/
    * équivalent “normal” de TCGA
    * plus de 17 000 échantillons non tumoraux
    * expression génique dans 52 tissus sains
    * souvent utilisé pour comparer : Cancer vs Normal
    * On combine souvent TCGA + GTEx.

* TARGET (pédiatrie) : https://www.cancer.gov/ccg/research/genome-sequencing/target
    * équivalent TCGA pour les cancers pédiatriques
    * leucémies, neuroblastomes, etc.

* CPTAC (proteomics) https://dctd.cancer.gov/data-tools-biospecimens/data
    * données protéomiques (mass spectrometry) pour plusieurs cancers
    * complément parfait à TCGA (intégration transcriptome + protéome)

* ICGC (International Cancer Genome Consortium) : https://www.icgc-argo.org/
    * version internationale de TCGA
    * couvre beaucoup plus de pays et de projets
    * souvent des données plus profondes, mais parfois non publiques

* PCAWG (Pan-Cancer Analysis of Whole Genomes) : https://www.nature.com/articles/s41586-020-1969-6
    * 2 600 cancers analysés entièrement en WGS
    * projet de découverte de mutations non codantes, SV, CNV…

* DepMap (Cancer Dependency Map) : https://depmap.org/portal/
    * pas des patients, mais des lignées cellulaires tumorales
    * CRISPR, RNAi, expression, mutations
    * utilisé pour trouver des gènes essentiels dans les cancers

* GEO (Gene Expression Omnibus) : https://www.ncbi.nlm.nih.gov/geo/
    * très généraliste
    * plein de datasets de RNA-seq et scRNA-seq
    * souvent utilisé pour valider des résultats obtenus dans TCGA

* ArrayExpress / EGA : https://www.ebi.ac.uk/
    * reposent plus sur consentement restreint
    * complémentaires à GEO
