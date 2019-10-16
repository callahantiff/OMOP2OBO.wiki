### Collaborators  
**Clinicians** 🏥    
  - [Jordan Wryra](https://github.com/jwyrwa)   

**Biocurators** 🖥️ 🔬    
  - [Tiffany J. Callahan](https://github.com/callahantiff) (Primary Annotator) 
  - [Adrianne Stefanski](https://github.com/StefanskiAL) 
______
### Documentation  
- [Annotation Spreadsheet](https://docs.google.com/spreadsheets/d/1AUDpPicBOJ8SZmKKfx1JPOlvy26HreLgmWYPDwj3K94/edit#gid=0)
- [Verification Instructions](https://paper.dropbox.com/doc/PEDSnet-OMOP-Condition-Annotation-Verification--AaZuVqmRzaaC0SQ0h6XuzqnAAg-XSgIZ3tUDYNo6vQ5cwqt5)
- [Query](https://gist.githubusercontent.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f/raw/3f70684b0c6ba586351643890a8d0fa5e5a33524/PEDSnet_OMOP_Conditions.sql)
______

### Table of Contents
  * [Background](#background)
  * [Concept Annotation](#concept-annotation)
  * [Annotation Verification](#annotation-verification)

______
### Background 
The goal of this project was to map condition codes drawn from the [Observational Medical Outcomes Partnership](https://www.ohdsi.org/data-standardization/the-common-data-model/) (OMOP) common data model to the [Open Biomedical Ontologies](http://www.obofoundry.org/) (OBO). Specifically, we annotated all unique [SNOMED CT](https://www.snomed.org/snomed-ct/why-snomed-ct) codes assigned to at least 1 patient (n=29,128 codes) to two OBO ontologies. 

  > “The Open Biological and Biomedical Ontology (OBO) Foundry is a collective of ontology developers that are committed to collaboration and adherence to shared principles. The mission of the OBO Foundry is to develop a family of interoperable ontologies that are both logically well-formed and scientifically accurate.” -OBO Foundry

Currently, there are very few annotations (i.e. mappings or connecting of similar concepts from different sources) that exist between clinical terminologies and the OBO ontologies. Creating these mappings enables transition into a reproducible research framework where clinical observations can be viewed within the context of their underlying molecular mechanism(s).

This task will use the Human Phenotype Ontology (HPO) and the Human Disease Ontology (DOID):

**[Human Phenotype Ontology (HPO)]()**
  > The Human Phenotype Ontology (HPO) provides a standardized vocabulary of phenotypic abnormalities encountered in human disease. Each term in the HPO describes a phenotypic abnormality, such as Atrial septal defect.  - HPO


**[Human Disease Ontology (DOID)]()**
  > The Disease Ontology has been developed as a standardized ontology for human disease with the purpose of providing the biomedical community with consistent, reusable and sustainable descriptions of human disease terms, phenotype characteristics and related medical vocabulary disease concepts through collaborative efforts of researchers at Northwestern University, Center for Genetic Medicine and the University of Maryland School of Medicine, Institute for Genome Sciences. - DOID

<br>

### Concept Annotation
Our goal, was to map all unique SNOMED CT codes, assigned to at least one pediatric patient, to HPO and DOID. For conditions, in the best case scenario, each SNOMED CT code can be mapped (exactly) to an ontology concept. Unfortunately, that does not work for all codes so there are times when other types of mapping are needed (examples included below):
- **Exact mapping**: clinical code maps exactly to an ontology term
- **Synonym mapping**: clinical code synonym maps exactly to an ontology term
- **Ancestor mapping**: a manual mapping is made to an ontology term that broadly represents a clinical code 
- **Constructor mapping**: a manually constructed mapping from a clinical code to more than 1 ontology concept (mappings can be made to more than just a single ontology)

<u>To give you a sense of what this process looks like, see the examples below</u>:

**Example 1 - Exact Mapping**
- SNOMED_CT_23024003: Macrogyria **which maps to:** 
   - DOID_0050453 (lissencephaly)  
   - HP_0007227 (macrogyria)

**Example 2 - Synonym Mapping**
- SNOMED_CT_230438007: Acquired epileptic aphasia **which maps to:**  
   - DOID_2538 (landau-kleffner syndrome) 
- SNOMED_CT_20607006: Gingivostomatitis **which maps to:**  
   - HP_0010280 (stomatitis)

**Example 3 - Ancestor Mapping**
- SNOMED_CT_23045005: Insulin dependent diabetes mellitus type 1A **which maps to:**   
  - DOID_9744 (type 1 diabetes mellitus) 
  - HP_0100651 (type 1 diabetes mellitus) 

**Example 4 - Constructor Mapping**
- SNOMED_CT_787001: Rheumatic mitral stenosis with regurgitation **which maps to:**  
  - HP_0001718: mitral stenosis
  - HP_0001653: mitral regurgitation

______

The table below provides an example of what a mapping looks like: 

| SNOMED                      | DOID          | HPO                                                |
| --------------------------- | ------------- | -------------------------------------------------- |
| Acute osteomyelitis of hand | Osteomyelitis | AND(Acute, Osteomyelitis, Abnormality of the hand) |

<u>Notes</u>: The pipe is used here to separate multiple HPO concepts. The Web Ontology Language (OWL) allows us to combine existing ontology concepts in specific ways through the use of class constructors. Here, the “AND” is one example which we used above to create a new concept, which represents the intersection of several ontology concepts.

The following tasks were performed to map our SNOMED CT codes to the HPO and DOID:

**Export SNOMED CT Concepts**  
- Export each SNOMED CT id and it’s most senior ancestors from a pediatric instance of the OMOP common data model. The SQL code that was used to retrieve these codes is stored as a GitHub Gist and can be found [here](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f). For convenience, the queries are also shown below:

```sql
-- CONDITIONS: this query queries two steps, where the results from the first query are saved as a temp table that's queried in the second step

----------------------------------------------------
-- QUERY 1
----------------------------------------------------
-- STEP 1: Create a temp table to store results
SELECT
co.condition_concept_id AS OMOP_ID,
c.concept_code AS SNOMED_ID,
c.concept_name AS SNOMED_Label,
c2.concept_code AS ICD,
c2.concept_name AS ICD_Label,
crc.concept_code AS Ancestor_ID,
crc.concept_name AS Ancestor_Label,
cr.relationship_id AS REL,
ca.min_levels_of_separation AS MIN,
ca.max_levels_of_separation AS MAX

FROM DB.condition_occurrence co
JOIN DB.concept c
ON c.concept_id = co.condition_concept_id
JOIN DB.concept sc
ON sc.concept_id = co.condition_source_concept_id
JOIN DB.concept_relationship cr
on co.condition_concept_id = cr.concept_id_1
JOIN DB.concept crc
on cr.concept_id_2 = crc.concept_id
INNER JOIN DB.concept_ancestor ca
ON cr.concept_id_2 = ca.descendant_concept_id
INNER JOIN DB.concept ac
ON ca.ancestor_concept_id = ac.concept_id
JOIN DB.concept c2
ON c2.concept_id = co.condition_source_concept_id

WHERE c.vocabulary_id = "SNOMED"
AND c.domain_id = "Condition"
AND crc.vocabulary_id = "SNOMED"
AND crc.domain_id = "Condition"
AND cr.relationship_id ='Is a'

GROUP BY  co.condition_concept_id, c.concept_code, c.concept_name, crc.concept_code, crc.concept_name, cr.relationship_id, ca.min_levels_of_separation,
ca.max_levels_of_separation, c2.concept_code, c2.concept_name;

----------------------------------------------------
-- QUERY 2
----------------------------------------------------
-- STEP 2:  Query temp table to return the results for the highest ancestor
SELECT DISTINCT t0.OMOP_ID, t0.SNOMED_ID, t0.SNOMED_LABEL, 
STRING_AGG(DISTINCT(t0.ICD), "|") AS ICD,
STRING_AGG(DISTINCT(t0.ICD_Label), "|") AS ICD_LABEL,
STRING_AGG(DISTINCT(t0.Ancestor_ID), "|") AS ANCESTOR_ID,
STRING_AGG(DISTINCT(t0.Ancestor_Label), "|") AS ANCESTOR_LABEL

FROM DB.Cond_ AS t0
WHERE MAX = (select MAX(MAX) from DB.Cond_ as t1 WHERE t1.OMOP_ID = t0.OMOP_ID)
GROUP BY t0.OMOP_ID, t0.SNOMED_ID, t0.SNOMED_LABEL, MAX;
```

**Get Automatic Mappings**
- **Prepare Condition Codes** 
  - Map all SNOMED CT codes (child and parent terms) to the [Unified Medical Language System](https://www.nlm.nih.gov/research/umls/)(UMLS)
  - For each mapped code, retrieve [UMLS Semantic Types](https://metamap.nlm.nih.gov/SemanticTypesAndGroups.shtml) using the [UMLS API](https://documentation.uts.nlm.nih.gov/rest/home.html).
    - The API takes a very long time to process all codes, so our initial mappings were created using the 2017AB UMLS [MRCONSO file](https://www.ncbi.nlm.nih.gov/books/NBK9684/#ch02.sec2.3).

- **Prepare Ontology Terms**
  - Query the HPO and DOID ontologies to retrieve:
    - Class names and definitions
    - DbXRefs to both SNOMED CT and the UMLS
    - Synonyms: _oboInOwl:hasExactSynonym_, _oboInOwl:hasBroadSynonym_, _oboInOwl:hasNarrowSynonym_, _oboInOwl:hasRelatedSynonym_

- **Find Exact Matches**
  - Use the DbXRefs from each ontology to identify exact matches between SNOMED CT and the UMLS to each ontology
  - Look for exact matches between the SNOMED CT labels and ontology term labels, definitions, and synonyms

- **Build a Bag-of-Words Model with TF-IDF Normalization**
  - SNOMED CT codes are represented by their labels and ontology terms are represented by their label, definitions, and synonyms
  - Calculate cosine similarity between all SNOMED CT codes and ontology terms

**Manual Mapping**
  - All terms not mapped at child or ancestor level by automatic methods were then manually mapped.
  - OWL constructors were utilized when a single ontology concept was unable to provide adequate coverage of the SNOMED CT codes (as shown in the table above).

<br>

### Annotation Verification
This [form](https://paper.dropbox.com/doc/PEDSnet-OMOP-Condition-Annotation-Verification--AaPe9f5gcWDRQGgLj1UP3L95Ag-XSgIZ3tUDYNo6vQ5cwqt5) will be used to document our efforts to verify a random subset (n=2,000) of the mappings between SNOMED CT codes and ontology terms from HPO and DOID.

#### Spreadsheet
The subset of randomly selected SNOMED CT codes that will be verified (n=2,000), can be found [here](). For the purposes of this document, a screenshot of the table is also shown below.

![](https://paper-attachments.dropbox.com/s_EA41505A959D446E458FEDB894A25FF3452F618A434B76A122CBEFDE42708CCC_1553900569637_Screen+Shot+2019-03-29+at+17.02.29.png)

If you select the column heading and then hover your mouse over the cell, the definition of column will appear.

#### Resources
To verify or search the ontologies for alternative terms, please use the following:
- DOID: http://disease-ontology.org/
- HPO: https://hpo.jax.org/app/

#### Verification Instructions
- To verify each of the mappings, please work row-by-row considering each SNOMED CT code within the context of the DOID and HPO mappings that have been provided.
- I recommend searching each SNOMED CT term in each of the ontology browsers (shown above) for all mappings you don’t agree with.
- The goal is to find the best mapping between a single or if needed, multiple ontology terms and a SNOMED CT code. The mappings I am asking you to review were randomly selected from a larger subset of the most difficult to match, so I will not be surprised if your expertise results in updated mappings that make much more sense than what I originally provided. 