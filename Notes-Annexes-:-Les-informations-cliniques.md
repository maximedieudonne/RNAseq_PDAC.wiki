# Les informations cliniques

## ICD-10

L’ICD-10 = *International Classification of Diseases, 10ᵉ version*  
→ Une nomenclature médicale utilisée **dans le monde entier** pour coder :

- les maladies  
- les cancers  
- les causes de décès  
- les procédures médicales (dans certaines versions)

Dans les cancers, un code ICD-10 identifie **où se situe la tumeur**, par exemple :

| Code ICD-10 | Signification |
|-------------|---------------|
| C25.0 | Tête du pancréas |
| C25.1 | Corps du pancréas |
| C25.2 | Queue du pancréas |
| C25.9 | Pancréas, site non précisé |
| C24.x | Ampulla (région péri-ampullaire) |

L’ICD-10 ne décrit **PAS** le type cellulaire du cancer.  
Il identifie **où la tumeur se trouve**, mais **pas ce qu’elle est**.

Donc un code **C25.x** peut inclure :

- un vrai adénocarcinome du pancréas (PDAC)
- un cancer de l’ampoule (ampullaire) qui envahit localement le pancréas
- un cholangiocarcinome
- une autre tumeur voisine

## La morphologie

Dans les données cancer, la **morphologie** correspond au code **ICD-O-3 morphology** (International Classification of Diseases for Oncology).

Elle décrit **le type histologique** : le type de cellules qui composent la tumeur.

Un code de morphologie ressemble à :

- **8500/3** = Ductal adenocarcinoma (PDAC)
- **8140/3** = Adenocarcinoma NOS
- **8246/3** = Neuroendocrine carcinoma
- **8480/3** = Mucinous adenocarcinoma
- **8020/3** = Undifferentiated carcinoma

### Structure du code

- Les **4 premiers chiffres** = type cellulaire  
- Le **/3** signifie *malin*  
- Le **/2** signifie *in situ*, etc.

**La morphologie renseigne le *type* de cancer, alors que l’ICD-10 renseigne l’organe d’origine.**

## Que signifie **NOS** ?

**NOS = "Not Otherwise Specified"**  
= “non spécifié autrement” / “sans précision supplémentaire”.

Cela signifie que le pathologiste **n’a pas suffisamment d’informations** pour classer la tumeur plus précisément.

### Exemples

| Diagnostic | Signification |
|-----------|---------------|
| **Adenocarcinoma, NOS** | Adénocarcinome, mais impossible de dire s’il est pancréatique, ampullaire, duodénal, cholangiocarcinome, etc. |
| **Infiltrating duct carcinoma, NOS** | Ce n’est pas clairement spécifié comme PDAC classique, mais cela y ressemble. |

**Les cas NOS sont souvent exclus dans les analyses propres**,  
car ils génèrent de la pollution dans les cohortes.

