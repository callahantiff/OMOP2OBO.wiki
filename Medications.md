## Collaborators  
- Jessica Sinclair - Pharmacist 💊   
______
## Documentation  
- [Annotation Spreadsheet](https://docs.google.com/spreadsheets/d/1AUDpPicBOJ8SZmKKfx1JPOlvy26HreLgmWYPDwj3K94/edit#gid=541988406)
- [Verification Instructions](https://paper.dropbox.com/doc/PEDSnet-OMOP-Medication-Annotation-Verification--AaZ1p5D1bu8Yfc29uV9Kw4lYAg-zMHhOtnOYlUMY56H9YUZn)
- [SQL Query](https://gist.githubusercontent.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f/raw/3f70684b0c6ba586351643890a8d0fa5e5a33524/PEDSnet_OMOP_Medications.sql)
______

## Table of Contents
  * [Background](#background)
  * [Concept Annotation](#concept-annotation)
  * [Annotation Verification](#annotation-verification)  
  * [Annotation Results](#annotation-results)  
______

<br>

***  

## Background 
The goal of this project was to map medication codes drawn from the [Observational Medical Outcomes Partnership](https://www.ohdsi.org/data-standardization/the-common-data-model/) (OMOP) common data model to the [Open Biomedical Ontologies](http://www.obofoundry.org/) (OBO). Specifically, we aimed to annotate all unique RxNorm medication-ingredient combinations assigned to at least 1 patient (n=9175 drugs; 1963 ingredients; 11937 medication-ingredient combinations) to four [Open Biomedical Ontologies (OBO)](https://proconsortium.org/pro/pro.shtml). 

  > “The Open Biological and Biomedical Ontology (OBO) Foundry is a collective of ontology developers that are committed to collaboration and adherence to shared principles. The mission of the OBO Foundry is to develop a family of interoperable ontologies that are both logically well-formed and scientifically accurate.” -OBO Foundry

Currently, there are very few annotations (i.e. mappings or connecting of similar concepts from different sources) that exist between clinical terminologies and the OBO ontologies. Creating these mappings enables transition into a reproducible research framework where clinical observations can be viewed within the context of their underlying molecular mechanism(s). This task will use the following ontologies:

### Chemical Entities of Biological Interest
  > [Chemical Entities of Biological Interest (ChEBI)](https://www.ebi.ac.uk/chebi/) is a freely available dictionary of molecular entities focused on ‘small’ chemical compounds. The term ‘molecular entity’ refers to any constitutionally or isotopically distinct atom, molecule, ion, ion pair, radical, radical ion, complex, conformer, etc., identifiable as a separately distinguishable entity. The molecular entities in question are either products of nature or synthetic products used to intervene in the processes of living organisms.  - ChEBI


### Vaccine Ontology  
  >  To ensure consistent representation of vaccine knowledge and to support automated reasoning, a community-based effort to develop the [Vaccine Ontology (VO)](http://www.violinet.org/vaccineontology/index.php) has been initiated. This international collaborative VO development effort has been joined by many institutes and disciplines around the world. The Vaccine Ontology is also being used in a variety of applications by many user groups in academia and industry. - VO


### National Center for Biotechnology Information Taxonomy
  > The [National Center for Biotechnology Information Taxonomy (NCBITaxon)](https://github.com/obophenotype/ncbitaxon) ontology is an automatic translation of the NCBI taxonomy database into obo/owl. - NCBITaxon


### Protein Ontology  
  > The [Protein Ontology (PRO)](https://proconsortium.org/pro/pro.shtml) provides an ontological representation of protein-related entities by explicitly defining them and showing the relationships between them. Each PRO term represents a distinct class of entities (including specific modified forms, orthologous isoforms, and protein complexes) ranging from the taxon-neutral to the taxon-specific (e.g. the entity representing all protein products of the human SMAD2 gene is described in PR:Q15796; one particular human SMAD2 protein form, phosphorylated on the last two serines of a conserved C-terminal SSxS motif is defined by PR:000025934). - PRO

<br>

***  

## Concept Annotation
In the best case scenario, each medication ingredient can be mapped (exactly) to an ontology concept. Unfortunately, that does not work for all ingredients so there are times when other types of mapping are needed (examples included below):
- **Exact mapping**: clinical code maps exactly to an ontology term
- **Synonym mapping**: clinical code synonym maps exactly to an ontology term
- **Ancestor mapping**: a manual mapping is made to an ontology term that broadly represents a clinical code 
- **Constructor mapping**: a manually constructed mapping from a clinical code to more than 1 ontology concept (mappings can be made to more than just a single ontology)  

### Examples  
To give you a sense of what this process looks like, see examples below:

Example | Drug | Ingredient | Ontology Mapping  
:--:|:--:|:--:|:--:  
Exact Mapping | RxNorm ID_10502:Thioridazine 25 MG Oral Tablet | thioridazine | thioridazine ([`CHEBI_9566`](https://www.ebi.ac.uk/ols/ontologies/chebi/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_9566))  
Synonym Mapping | RxNorm_7652598:Typhoid Vaccine Live Ty21a 2000000000 UNT Delayed Release Oral Capsule | Vivotif | Vivotif (USA) ([`VO_0000120`](https://www.ebi.ac.uk/ols/ontologies/vo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FVO_0000120))  
Ancestor Mapping | RxNorm_1232150:Aflibercept | Aflibercept | vascular endothelial growth factor receptor antagonist ([`CHEBI_65207`](https://www.ebi.ac.uk/ols/ontologies/chebi/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_65207))
Constructor Mapping | RxNorm_763096:Poliovirus Vaccine Inactivated, Type 1 (Mahoney) | Poliovirus Vaccine Inactivated, Type 1 | Human poliovirus 1 Mahoney ([`NCBITaxon_12081`](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FNCBITaxon_12081)) <br> Poliovirus vaccine ([`VO_0000664`](https://www.ebi.ac.uk/ols/ontologies/vo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FVO_0000664)) <br> Inactivated viral vaccine ([`VO_0000712`](https://www.ebi.ac.uk/ols/ontologies/vo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FVO_0000712)) 

<br>

**The following tasks were performed to map RxNorm ingredients to one or more of the applicable ontologies:**

### Export RxNorm Ingredient Concepts  
- Export each RxNorm ingredient code from a pediatric (CHCO) instance of the OMOP common data model (data exported October, 2018). The SQL code that was used to retrieve these codes is stored as a GitHub Gist and can be found [here](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f). For convenience, the queries are also shown below:

```sql
SELECT 
  de.drug_concept_id AS CONCEPT_ID, 
  c.concept_code AS CONCEPT_SOURCE_CODE, 
  c.concept_name AS CONCEPT_LABEL, 
  STRING_AGG(DISTINCT(s.concept_synonym_name), "|") AS CONCEPT_SYNONYM, 
  ingc.concept_id AS INGREDIENT_CONCEPT_ID, 
  ingc.concept_code AS INGREDIENT_SOURCE_CODE, 
  ingc.concept_name AS INGREDIENT_CONCEPT_Label, 
  STRING_AGG(DISTINCT(s2.concept_synonym_name), "|") AS INGREDIENT_SYNONYM 
FROM 
  CHCO_DeID_Oct2018.drug_exposure de 
  JOIN CHCO_DeID_Oct2018.concept c ON c.concept_id = de.drug_concept_id 
  JOIN CHCO_DeID_Oct2018.concept_synonym s ON c.concept_id = s.concept_id 
  JOIN CHCO_DeID_Oct2018.concept_ancestor ing ON de.drug_concept_id = ing.descendant_concept_id 
  JOIN CHCO_DeID_Oct2018.concept ingc ON ing.ancestor_concept_id = ingc.concept_id 
  JOIN CHCO_DeID_Oct2018.concept_synonym s2 ON ingc.concept_id = s2.concept_id 
WHERE 
  c.vocabulary_id = "RxNorm" 
  AND c.domain_id = "Drug" 
  AND ingc.vocabulary_id = "RxNorm"
  AND ingc.domain_id = "Drug" 
  AND ingc.concept_class_id = "Ingredient" 
  AND c.concept_name != "No matching concept" 
GROUP BY 
  de.drug_concept_id, 
  c.concept_code, 
  c.concept_name, 
  ingc.concept_id, 
  ingc.concept_code,
  ingc.concept_name
ORDER BY 
  de.drug_concept_id, 
  c.concept_code, 
  ingc.concept_id;
```

### Get Automatic Mappings
- **Prepare Ontology Terms**
  - Query the HPO and DOID ontologies to retrieve:
    - Class names and definitions
    - DbXRefs to RxNorm
    - Synonyms: `_oboInOwl:hasExactSynonym_`, `_oboInOwl:hasBroadSynonym_`, `_oboInOwl:hasNarrowSynonym_`, `_oboInOwl:hasRelatedSynonym_`

- **Find Exact Matches**
  - Use the DbXRefs from each ontology to identify exact matches between RxNorm ingredients and each ontology
  - Look for exact matches between the RxNorm ingredient labels and ontology term labels, definitions, and synonyms

- **Build a Bag-of-Words Model with TF-IDF Normalization**
  - RxNorm ingredient codes are represented by their labels and ontology terms are represented by their label, definitions, and synonyms
  - Calculate cosine similarity between all RxNorm ingredient codes and ontology terms

### Perform Manual Mappings
  - All terms not mapped at child or ancestor level by automatic methods were then manually mapped.
  - [DrugBank](https://www.drugbank.ca/)(January 2019) and [Zooma](https://www.ebi.ac.uk/spot/zooma/) (January 2019) were used to search for additional mappings
  - OWL constructors were utilized when a single ontology concept was unable to provide adequate coverage of the RxNorm ingredient codes.

<br>

***  

## Annotation Verification
This [form](https://paper.dropbox.com/doc/PEDSnet-OMOP-Medication-Annotation-Verification--AaZ1p5D1bu8Yfc29uV9Kw4lYAg-zMHhOtnOYlUMY56H9YUZn) will be used to document our efforts to verify a random subset (n=111; 58 of the constructor mappings, 45 of the manual mappings, and 8 unmapped terms) of the mappings between RxNorm ingredient codes and ontology terms from each of the ontologies. A total of 117 terms were verified.

### Spreadsheet
The subset of randomly selected RxNorm ingredient codes (n=117) were verified , can be found [here](https://docs.google.com/spreadsheets/d/1AUDpPicBOJ8SZmKKfx1JPOlvy26HreLgmWYPwj3K94/edit#gid=0) by a professional pharmacist.

![](https://paper-attachments.dropbox.com/s_EA41505A959D446E458FEDB894A25FF3452F618A434B76A122CBEFDE42708CCC_1553900569637_Screen+Shot+2019-03-29+at+17.02.29.png)

### Resources
To verify or search the ontologies for alternative terms, the pharmacist was asked to use the following ontologies:
- VO: http://www.violinet.org/vaccineontology/index.php
- ChEBI: https://www.ebi.ac.uk/chebi/
- PRO: https://proconsortium.org/pro/pro.shtml
- NCBITaxon: https://github.com/obophenotype/ncbitaxon

<br>

### Verification Instructions
- Verify each of the mappings, row-by-row, considering each RxNorm ingredient code within the context of the ontology mappings that have been provided.
- Search each RxNorm ingredient code in each of the ontology browsers (shown above) for all mappings you don’t agree with.
- The goal is to find the best mapping between a single or if needed, multiple ontology terms and a RxNorm ingredient code.


<br>

***  

## Annotation Results

### Time line
Mapping (01/2019-10/2019); Pharmacist verification (02/2019-04/2019); Mapping finalized (10/10/19)  

### Mapping Categories 
We completed the mapping of 11,937 medication-ingredient combinations (9,175 unique medications and 1,963 unique ingredients).

Ontology | Automatically Mapped | Manually Mapped | Manually Mapped - Exact | Manually Mapped - Synonym | Manually Mapped - Constructor | UnMapped
:--: | :--: | :--: | :--: | :--: | :--: | :--:
CHEBI | 1083 | 269 | 25 | 135 | 62 | 0
PRO | 0 | 79 | 0 | 0 | 6 | 0
NCBITaxon | 0 | 154 | 0 | 0 | 10 | 0
VO | 9 | 69 | 4 | 3 | 36 | 0

