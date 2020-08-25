## Collaborators  
- [Jordan Wyrwa](https://github.com/jwyrwa) - Clinician 🏥   
______
## Documentation  
- [Annotation Spreadsheet](https://docs.google.com/spreadsheets/d/1Hk38dlqiTA5KYj5TroakIjSKRybnef_KoqyiFGRYdUs/edit#gid=1748416551)
- [Annotation Verification Instructions](https://paper.dropbox.com/doc/PEDSnet-OMOP-Condition-Annotation-Verification--AaZuVqmRzaaC0SQ0h6XuzqnAAg-XSgIZ3tUDYNo6vQ5cwqt5)
- [SQL Query](https://gist.githubusercontent.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f/raw/3f70684b0c6ba586351643890a8d0fa5e5a33524/PEDSnet_OMOP_Conditions.sql)
______

## Table of Contents
  * [Background](#background)
  * [Concept Annotation](#concept-annotation)
  * [Annotation Verification](#annotation-verification)  
  * [Annotation Results](#annotation-results)  

______
## Background 

**All DOID annotations are being updated and replaced with MONDO annotations. Updated numbers will be available soon!**

Our objective was to map condition codes drawn from the [Observational Medical Outcomes Partnership](https://www.ohdsi.org/data-standardization/the-common-data-model/) (OMOP) common data model to the [Open Biomedical Ontologies](http://www.obofoundry.org/) (OBO). Specifically, we aimed to annotate all unique [SNOMED CT](https://www.snomed.org/snomed-ct/why-snomed-ct) codes assigned to at least 1 patient (n=29,128 codes) to two OBO ontologies. 

  > “The Open Biological and Biomedical Ontology (OBO) Foundry is a collective of ontology developers that are committed to collaboration and adherence to shared principles. The mission of the OBO Foundry is to develop a family of interoperable ontologies that are both logically well-formed and scientifically accurate.” -OBO Foundry

Currently, there are very few annotations (i.e. mappings or connecting of similar concepts from different sources) that exist between clinical terminologies and the OBO ontologies. Creating these mappings enables transition into a reproducible research framework where clinical observations can be viewed within the context of their underlying molecular mechanism(s).

This task will use the Human Phenotype Ontology and the Human Disease Ontology:

### Human Phenotype Ontology
  > The [Human Phenotype Ontology (HPO)](https://hpo.jax.org/) provides a standardized vocabulary of phenotypic abnormalities encountered in human disease. Each term in the HPO describes a phenotypic abnormality, such as Atrial septal defect.  - HPO


### Disease Ontology
  > The [Disease Ontology (DOID)](http://disease-ontology.org/) has been developed as a standardized ontology for human disease with the purpose of providing the biomedical community with consistent, reusable and sustainable descriptions of human disease terms, phenotype characteristics and related medical vocabulary disease concepts through collaborative efforts of researchers at Northwestern University, Center for Genetic Medicine and the University of Maryland School of Medicine, Institute for Genome Sciences. - DOID  

### Mondo Disease Ontology  
  > The [Mondo Disease Ontology (MONDO)](https://mondo.monarchinitiative.org/) is a semi-automatically constructed ontology that merges in multiple disease resources to yield a coherent merged ontology. See sources here. Original versions of Mondo were constructed entirely automatically and used the IDs of source databases and ontologies. Later, additional manually curated cross-ontology axioms were added, and a native Mondo ID system was used to avoid confusion with source databases. One feature of Mondo is that it goes beyond loose xrefs. It curated precise 1:1 equivalence axioms connecting to other resources, validated by OWL reasoning. This means it is safe to propagate across these from OMIM, Orphanet, EFO, DOID (soon NCIT). - MONDO  

<br>

***  

## Concept Annotation
In the best case scenario, each SNOMED CT code can be mapped (exactly) to an ontology concept. Unfortunately, that does not work for all codes so there are times when other types of mappings are needed (examples included below):
- **Exact mapping**: clinical code maps exactly to an ontology term
- **Synonym mapping**: clinical code synonym maps exactly to an ontology term
- **Ancestor mapping**: a manual mapping is made to an ontology term that broadly represents a clinical code 
- **Constructor mapping**: a manually constructed mapping from a clinical code to more than 1 ontology concept (mappings can be made to more than just a single ontology)  
- **UnMapped**: there are several types of ways a codes can qualify as being unmapped: 
  - `INJURY`: codes traumatic injuries, including non-organic fractures, and codes with a semantic type of `Injury or Poisoning` (not including adverse reactions).     
  - `ADVERSE REACTION`: codes about adverse medication or drug reactions.      
  - `FINDING/SIGN OR SYMPTOM`: codes about or with a semantic type of `finding` (not mapped to DOID).       
  - `COMPLICATION`: codes which resulted as a complication of a surgical procedure, prosthesis, implant or other non-organically caused injury or outcome.      
  - `CARRIER STATUS`: codes which describe a patient or family member as being a carrier of a disease.  
  - `NONE`: any "at risk" codes, codes about sexual orientation, physical abuse, accidents caused by patient (e.g. vehicle accidents or accidental harm caused to another person), and any other code that cannot be reasonably mapped to an existing ontology concept.       

### Examples
To give you a sense of what this process looks like, see examples below:

Example | Clinical Code | Ontology Mapping
:--:|--|--  
Exact Mapping | SNOMED_CT_23024003:Macrogyria | lissencephaly ([`DOID_0050453`](http://www.disease-ontology.org/?id=DOID:0050453))<br>Macrogyria([`HP_0007227`](https://hpo.jax.org/app/browse/term/HP:0007227))
Synonym Mapping | SNOMED_CT_230438007:Acquired epileptic aphasia | Landau-Kleffner syndrome ([`DOID_2538`](http://www.disease-ontology.org/?id=DOID:2538))
Synonym Mapping | SNOMED_CT_20607006:Gingivostomatitis | Stomatitis ([`HP_0010280`](https://hpo.jax.org/app/browse/term/HP:0010280))
Ancestor Mapping | SNOMED_CT_23045005:Iinsulin dependent diabetes mellitus type 1A | Type 1 diabetes mellitus ([`DOID_9744`](http://www.disease-ontology.org/?id=DOID:9744))<br>Type 1 diabetes mellitus ([`HP_010065`](https://hpo.jax.org/app/browse/term/HP:010065))
Constructor Mapping | SNOMED_CT_787001:Rheumatic mitral stenosis with regurgitation | Mitral stenosis ([`HP_0001718`](https://hpo.jax.org/app/browse/term/HP:0001718))<br>Mitral regurgitation ([`HP_0001653`](https://hpo.jax.org/app/browse/term/HP:0001653))

<br>

**The following tasks were performed to map SNOMED CT conditions to the HPO and DOID:**

### Export SNOMED CT Concepts  
- Export each SNOMED CT id and it’s ancestor concepts from a pediatric (CHCO) instance of the OMOP common data model (data exported October, 2018). The SQL code that was used to retrieve these codes is stored as a GitHub Gist and can be found [here](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f). For convenience, the queries are also shown below:

```sql
WITH 
  condition_concepts
  AS (SELECT
        c.condition_concept_id AS CONCEPT_ID,
        c1.concept_name AS CONCEPT_LABEL,
        STRING_AGG(DISTINCT(CONCAT(LOWER(v.vocabulary_id), ":", c2.concept_code)), " | ") AS CONCEPT_SOURCE_CODE,
        STRING_AGG(DISTINCT(c2.concept_name), " | ") AS CONCEPT_SOURCE_LABEL,
        STRING_AGG(DISTINCT(v.vocabulary_id), " | ") AS CONCEPT_VOCAB,
        STRING_AGG(DISTINCT(v.vocabulary_version), " | ") AS CONCEPT_VOCAB_VERSION
      FROM 
        CHCO_DeID_Oct2018.condition_occurrence c 
        JOIN CHCO_DeID_Oct2018.concept c1 ON c.condition_concept_id = c1.concept_id
        JOIN CHCO_DeID_Oct2018.concept_relationship r ON r.concept_id_1 = c1.concept_id
        JOIN CHCO_DeID_Oct2018.concept c2 ON r.concept_id_2 = c2.concept_id
        JOIN CHCO_DeID_Oct2018.vocabulary v ON v.vocabulary_id = c2.vocabulary_id
      WHERE 
        c1.concept_name != "No matching concept" 
        AND c1.domain_id = "Condition"
        AND r.relationship_id IN ("Maps to", "Mapped from", "Concept poss_eq from", "Concept same_as from")
        AND c2.domain_id = "Condition"
      GROUP BY CONCEPT_ID, CONCEPT_LABEL),
  
  condition_ancestors
  AS (SELECT
        ca.descendant_concept_id AS CONCEPT_ID,
        STRING_AGG(DISTINCT(CAST(c1.concept_id as STRING)), " | ") AS ANCESTOR_CONCEPT_ID,
        STRING_AGG(DISTINCT(CONCAT(LOWER(c1.vocabulary_id), ":", c1.concept_code)), " | ") AS ANCESTOR_SOURCE_CODE, 
        STRING_AGG(DISTINCT(c1.concept_name), " | ") AS ANCESTOR_LABEL,
        STRING_AGG(DISTINCT(c1.vocabulary_id), " | ") AS ANCESTOR_VOCAB,
        STRING_AGG(DISTINCT(v.vocabulary_version), " | ") AS ANCESTOR_VOCAB_VERSION
      FROM 
        CHCO_DeID_Oct2018.concept_ancestor ca
        JOIN CHCO_DeID_Oct2018.concept c1 ON ca.ancestor_concept_id = c1.concept_id
        JOIN CHCO_DeID_Oct2018.vocabulary v ON c1.vocabulary_id = v.vocabulary_id
      WHERE 
        ca.descendant_concept_id IN (SELECT CONCEPT_ID FROM condition_concepts)
        AND c1.concept_name != "No matching concept"
        AND c1.concept_id IS NOT NULL
        AND c1.domain_id = "Condition"
      GROUP BY CONCEPT_ID),
  
  condition_synonyms
  AS (SELECT 
        s.concept_id AS CONCEPT_ID,
        STRING_AGG(DISTINCT(s.concept_synonym_name), " | ") AS CONCEPT_SYNONYM
        FROM CHCO_DeID_Oct2018.concept_synonym s 
        WHERE s.concept_id in (SELECT CONCEPT_ID FROM condition_concepts)
        GROUP BY CONCEPT_ID)

SELECT
  c.CONCEPT_ID,
  c.CONCEPT_LABEL,
  c.CONCEPT_SOURCE_CODE,
  c.CONCEPT_SOURCE_LABEL,
  c.CONCEPT_VOCAB,
  c.CONCEPT_VOCAB_VERSION,
  s.CONCEPT_SYNONYM,
  a.ANCESTOR_CONCEPT_ID,
  a.ANCESTOR_SOURCE_CODE, 
  a.ANCESTOR_LABEL,
  a.ANCESTOR_VOCAB,
  a.ANCESTOR_VOCAB_VERSION
  
FROM condition_concepts c
  FULL JOIN condition_ancestors a ON c.CONCEPT_ID = a.CONCEPT_ID
  FULL JOIN condition_synonyms s ON c.CONCEPT_ID = s.CONCEPT_ID;
```

### Get Automatic Mappings
- **Prepare Condition Codes** 
  - Map all SNOMED CT codes (child and parent terms) to the [Unified Medical Language System](https://www.nlm.nih.gov/research/umls/)(UMLS)
  - For each mapped code, retrieve [UMLS Semantic Types](https://metamap.nlm.nih.gov/SemanticTypesAndGroups.shtml) using the [UMLS API](https://documentation.uts.nlm.nih.gov/rest/home.html).
    - The API takes a very long time to process all codes, so our initial mappings were created using the 2017AB UMLS [MRCONSO file](https://www.ncbi.nlm.nih.gov/books/NBK9684/#ch02.sec2.3).

- **Prepare Ontology Terms**
  - Query the HPO and DOID ontologies to retrieve:
    - Class names and definitions
    - DbXRefs to both SNOMED CT and the UMLS
    - Synonyms: `oboInOwl:hasExactSynonym`, `oboInOwl:hasBroadSynonym`, `oboInOwl:hasNarrowSynonym`, `oboInOwl:hasRelatedSynonym`

- **Find Exact Matches**
  - Use the DbXRefs from each ontology to identify exact matches between SNOMED CT and the UMLS to each ontology
  - Look for exact matches between the SNOMED CT labels and ontology term labels, definitions, and synonyms

- **Build a Bag-of-Words Model with TF-IDF Normalization**
  - SNOMED CT codes are represented by their labels and ontology terms are represented by their label, definitions, and synonyms
  - Calculate cosine similarity between all SNOMED CT codes and ontology terms

### Perform Manual Mapping
All terms not mapped at child or ancestor level by automatic methods were then manually mapped.  
- OWL constructors were utilized when a single ontology concept was unable to provide adequate coverage of the SNOMED CT codes.

<br>

***  

## Annotation Verification
This [form](https://paper.dropbox.com/doc/PEDSnet-OMOP-Condition-Annotation-Verification--AaPe9f5gcWDRQGgLj1UP3L95Ag-XSgIZ3tUDYNo6vQ5cwqt5) was used to document our efforts to verify a random subset (n=2,000) of the mappings between SNOMED CT codes and ontology terms from HPO and DOID.

### Spreadsheet
A subset of the most difficult to map `Manually Mapped` and `Manually Mapped - Constructor` mappings were randomly selected (n=2,000) for verification by a medical resident. A screenshot of the table is shown below.

![](https://paper-attachments.dropbox.com/s_EA41505A959D446E458FEDB894A25FF3452F618A434B76A122CBEFDE42708CCC_1553900569637_Screen+Shot+2019-03-29+at+17.02.29.png)

### Resources
To verify or search the ontologies for alternative terms, the clinician was asked to use the following ontologies:
- DOID: http://disease-ontology.org/
- HPO: https://hpo.jax.org/app/

### Verification Instructions
- Find the best mapping between a SNOMED CT clinical code and an HPO and DOID code.
- Verify each of the mappings, row-by-row, considering each SNOMED CT code within the context of the DOID and HPO mappings that have been provided.
- Search each SNOMED CT term in each of the ontology browsers (shown above) for all mappings you don’t agree with.

<br>

***  

## Annotation Results

### Time line
Mapping (10/2018-11/2019); Clinician verification (04/2019-06/2019); Mapping finalized (11/20/19)  

### Mapping Categories  
We completed the mapping of 29,128 unique conditions.

Mapping Type | HPO Count | DOID Count
:--: | :--: | :--:
Automatically Mapped | 2,923 | 3,360
Automatically Mapped - Ancestor | 1,961 | 2,932
Manually Mapped | 4,916 | 4,907
Manually Mapped - Synonym | 2,054 | 1,557
Manually Mapped - Constructor | 9,996 | 4,084
UnMapped - Finding or Sign/Symptom | 347 | 5443     
UnMapped - Carrier Status | 23 | 23     
UnMapped - Complication (Non-Organic) | 943 | 943     
UnMapped - Adverse Reaction | 957 | 957     
UnMapped - Injury | 5279 | 347     
UnMapped - No Applicable Ontology Concept | 145 | 59     
