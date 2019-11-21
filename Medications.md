### Collaborators  
**Pharmacist** 💊    
  - Jessica Sinclair   

**Biocurator** 🖥️ 🔬    
  - [Tiffany J. Callahan](https://github.com/callahantiff)
______
### Documentation  
- [Annotation Spreadsheet](https://docs.google.com/spreadsheets/d/1AUDpPicBOJ8SZmKKfx1JPOlvy26HreLgmWYPDwj3K94/edit#gid=0)
- [Verification Instructions](https://paper.dropbox.com/doc/PEDSnet-OMOP-Medication-Annotation-Verification--AaZ1p5D1bu8Yfc29uV9Kw4lYAg-zMHhOtnOYlUMY56H9YUZn)
- [Query](https://gist.githubusercontent.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f/raw/3f70684b0c6ba586351643890a8d0fa5e5a33524/PEDSnet_OMOP_Medications.sql)
______

### Table of Contents
  * [Background](#background)
  * [Concept Annotation](#concept-annotation)
  * [Annotation Verification](#annotation-verification)

______
### Background 
The goal of this project was to map condition codes drawn from the [Observational Medical Outcomes Partnership](https://www.ohdsi.org/data-standardization/the-common-data-model/) (OMOP) common data model to the [Open Biomedical Ontologies](http://www.obofoundry.org/) (OBO). Specifically, we annotated all unique RxNorm ingredients codes assigned to at least 1 patient (n=8,647 codes) to four [Open Biomedical Ontologies (OBO)](https://proconsortium.org/pro/pro.shtml). 

  > “The Open Biological and Biomedical Ontology (OBO) Foundry is a collective of ontology developers that are committed to collaboration and adherence to shared principles. The mission of the OBO Foundry is to develop a family of interoperable ontologies that are both logically well-formed and scientifically accurate.” -OBO Foundry

Currently, there are very few annotations (i.e. mappings or connecting of similar concepts from different sources) that exist between clinical terminologies and the OBO ontologies. Creating these mappings enables transition into a reproducible research framework where clinical observations can be viewed within the context of their underlying molecular mechanism(s). This task will use the following ontologies:


- **[Chemical Entities of Biological Interest (ChEBI)](https://www.ebi.ac.uk/chebi/)**
  > Chemical Entities of Biological Interest (ChEBI) is a freely available dictionary of molecular entities focused on ‘small’ chemical compounds. The term ‘molecular entity’ refers to any constitutionally or isotopically distinct atom, molecule, ion, ion pair, radical, radical ion, complex, conformer, etc., identifiable as a separately distinguishable entity. The molecular entities in question are either products of nature or synthetic products used to intervene in the processes of living organisms.  - ChEBI


- **[Vaccine Ontology (VO)](http://www.violinet.org/vaccineontology/index.php)**
  >  To ensure consistent representation of vaccine knowledge and to support automated reasoning, a community-based effort to develop the Vaccine Ontology (VO) has been initiated. This international collaborative VO development effort has been joined by many institutes and disciplines around the world. The Vaccine Ontology is also being used in a variety of applications by many user groups in academia and industry. - VO


- **[National Center for Biotechnology Information Taxonomy (NCBITaxon)](https://github.com/obophenotype/ncbitaxon)**
  > The NCBITaxon ontology is an automatic translation of the NCBI taxonomy database into obo/owl. - NCBITaxon


- **[Protein Ontology (PRO)](https://proconsortium.org/pro/pro.shtml)**
  > PRO provides an ontological representation of protein-related entities by explicitly defining them and showing the relationships between them. Each PRO term represents a distinct class of entities (including specific modified forms, orthologous isoforms, and protein complexes) ranging from the taxon-neutral to the taxon-specific (e.g. the entity representing all protein products of the human SMAD2 gene is described in PR:Q15796; one particular human SMAD2 protein form, phosphorylated on the last two serines of a conserved C-terminal SSxS motif is defined by PR:000025934). - PRO

<br>

### Concept Annotation
Our goal, is to map all unique concepts assigned to at least one pediatric patient, across four clinical domains (i.e. conditions or diagnoses, medications, laboratory measurements, and procedures). For medications, in the best case scenario, each ingredient can be mapped (exactly) to an ontology concept. Unfortunately, that does not work for all ingredients so there are times when other types of mapping are needed (examples included below):
- **Exact mapping**: ingredient term maps exactly to an ontology term
- **Synonym mapping**: ingredient synonym maps exactly to an ontology term
- **Ancestor mapping**: a manual mapping is made to an ontology term that broadly represents an ingredient
- **Constructor mapping**: a manually constructed mapping from an ingredient (or each part of an ingredient) to more than 1 ontology concept (mappings can be made to more than just a single ontology)

<u>To give you a sense of what this process looks like, see the examples below</u>:
- Each medication is mapped to its ingredients, for example (RxNorm ID:541363) - Adderall 30 MG Oral Tablet (Amphetamine aspartate 7.5 MG / Amphetamine Sulfate 7.5 MG / Dextroamphetamine saccharate 7.5 MG / Dextroamphetamine Sulfate 7.5 MG Oral Tablet)
  - Ingredients:
    - RxNorm_3287: Dextroamphetamine Sulfate
    - RxNorm_81952: Amphetamine Sulfate
    - RxNorm_221057: Amphetamine Aspartate
    - RxNorm_221088: Dextroamphetamine Saccharate

Then, each ingredient is mapped to ontologies (_using different medication ingredients in this example_):  

**Example 1 - Exact Mapping**
- RxNorm ID_10502: Thioridazine 25 MG Oral Tablet —> has ingredient thioridazine, **which maps to** CHEBI_9566 (thioridazine)

**Example 2 - Synonym Mapping**
- RxNorm_7652598: Typhoid Vaccine Live Ty21a 2000000000 UNT Delayed Release Oral Capsule —> has brand name Vivotif, **which maps to** (VO_0000120) (Vivotif (USA)

**Example 3 - Ancestor Mapping**
- RxNorm_1232150: Aflibercept —> has no exact mappings to any ontology, the best option is to map it to CHEBI_65207: vascular endothelial growth factor receptor antagonist

**Example 4 - Constructor Mapping**
- RxNorm_763096: Poliovirus Vaccine Inactivated, Type 1 (Mahoney)
- NCBITaxon_1208: Human poliovirus 1 Mahoney
- VO_0000664: Poliovirus vaccine
- VO_0000712: Inactivated viral vaccine

______

This form will be used to document our efforts to verify a random subset (n=111 codes) of the mappings between RxNorm codes and ontology terms from VO, ChEBI, NCBITaxon, and PRO. See an example of a mapping to each ontology below.

| RxNorm                                   | Ontology         | Mapping                                                                     |
| ---------------------------------------- | ---------------- | --------------------------------------------------------------------------- |
| Ibandronic Acid                          | ChEBI            | 1,1-bis(phosphonic acid)                                                    |
| Acellular Pertussis Vaccine, Inactivated | VO               | AND(acellular vaccine, bordetella, pertussis vaccine, inactivated vaccine) |
| Agkistrodon Piscivorus Antivenin         | NCBITaxon, ChEBI | AND(Agkistrodon piscivorus, antidote)                                     |
| Abatacept                                | PRO, ChEBI       | AND(Inhibitor, T-lymphocyte activation antigen CD80 (human))              |

<!-- <u>Notes</u>: The "," is used here to separate multiple ontology concepts. The Web Ontology Language (OWL) allows us to combine existing ontology concepts in specific ways through the use of class constructors. Here, the “AND” is one example which we used above to create a new concept, which represents the intersection of several ontology concepts.--->

The following tasks were performed to map our RxNorm ingredient codes to the ontologies mentioned above:  

**Export RxNorm Ingredient Concepts**  
- Export each RxNorm ingredient code and it’s VA classification from a pediatric instance of the OMOP common data model. The SQL code that was used to retrieve these codes is stored as a GitHub Gist and can be found [here](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f). For convenience, the queries are also shown below:

```sql
----------------------------------------------------
-- QUERY 1
----------------------------------------------------
-- MEDICATIONS: get all rxnorm concepts and their ingredients
SELECT
de.drug_concept_id AS OMOP,
c.concept_code AS RXNORM,
c.concept_name AS RXNORM_Label,
ac.concept_code AS INGREDIENT,
ac.concept_name AS INGREDIENT_Label

FROM DB.drug_exposure de
JOIN DB.concept c
ON c.concept_id = de.drug_concept_id
JOIN DB.concept_relationship cr
on de.drug_concept_id = cr.concept_id_1
JOIN DB.concept crc
on cr.concept_id_2 = crc.concept_id
INNER JOIN DB.concept_ancestor ca
ON cr.concept_id_2 = ca.descendant_concept_id
INNER JOIN DB.concept ac
ON ca.ancestor_concept_id = ac.concept_id

WHERE
c.vocabulary_id = 'RxNorm'
AND c.domain_id = 'Drug'
AND ac.vocabulary_id IN ("RxNorm")
AND ac.domain_id = 'Drug'
AND cr.relationship_id IN ("RxNorm is a", "Consists of")
AND ca.min_levels_of_separation = 1
AND ca.min_levels_of_separation = 1
AND LOWER(ac.concept_name) NOT LIKE "%pill%"
AND LOWER(ac.concept_name) NOT LIKE "%product%"
AND LOWER(ac.concept_name) NOT LIKE "%/%"
AND LOWER(ac.concept_name) NOT LIKE "% mg%"
AND LOWER(ac.concept_name) NOT LIKE "% unt%"
AND LOWER(ac.concept_name) NOT LIKE "% oral%"
AND LOWER(ac.concept_name) NOT LIKE "% injectable%"

GROUP BY de.drug_concept_id, c.concept_code, c.concept_name, ac.concept_code, ac.concept_name
ORDER BY OMOP, RXNORM, INGREDIENT;

----------------------------------------------------
-- QUERY 2
----------------------------------------------------
-- MEDICATIONS: get each rxnorm ingredient concept's VA classification
SELECT
de.drug_concept_id AS OMOP,
c.concept_code AS RXNORM,
c.concept_name AS RXNORM_Label,
ac.concept_code AS INGREDIENT,
ac.concept_name AS INGREDIENT_Label,
STRING_AGG(DISTINCT(ac2.concept_code), "|") AS ANCESTOR,
STRING_AGG(DISTINCT(ac2.concept_name), "|") AS ANCESTOR_Label

FROM DB.drug_exposure de
JOIN DB.concept c
ON c.concept_id = de.drug_concept_id
JOIN DB.concept_relationship cr
on de.drug_concept_id = cr.concept_id_1
JOIN DB.concept crc
on cr.concept_id_2 = crc.concept_id
INNER JOIN DB.concept_ancestor ca
ON cr.concept_id_2 = ca.descendant_concept_id
INNER JOIN DB.concept ac
ON ca.ancestor_concept_id = ac.concept_id
JOIN DB.concept_relationship cr2
on de.drug_concept_id = cr2.concept_id_1
JOIN DB.concept crc2
on cr2.concept_id_2 = crc2.concept_id
INNER JOIN DB.concept_ancestor ca2
ON cr2.concept_id_2 = ca2.descendant_concept_id
INNER JOIN DB.concept ac2
ON ca2.ancestor_concept_id = ac2.concept_id

WHERE c.vocabulary_id = 'RxNorm'
AND c.domain_id = 'Drug'
AND ac.vocabulary_id IN ("RxNorm")
AND ac.domain_id = 'Drug'
AND cr.relationship_id IN ("Consists of", "RxNorm is a")
AND ac2.domain_id = 'Drug'
AND ac2.vocabulary_id IN ("VA Class")
AND cr2.relationship_id IN ("Maps to")
AND ca.min_levels_of_separation = 1
AND ca.min_levels_of_separation = 1
AND LOWER(ac.concept_name) NOT LIKE "%pill%"
AND LOWER(ac.concept_name) NOT LIKE "%product%"
AND LOWER(ac.concept_name) NOT LIKE "%/%"
AND LOWER(ac.concept_name) NOT LIKE "% mg%"
AND LOWER(ac.concept_name) NOT LIKE "% unt%"
AND LOWER(ac.concept_name) NOT LIKE "% oral%"
AND LOWER(ac.concept_name) NOT LIKE "% injectable%"
AND c.invalid_reason = ""

GROUP BY OMOP, RXNORM, RXNORM_Label, INGREDIENT, INGREDIENT_Label
ORDER BY OMOP, RXNORM, INGREDIENT, ANCESTOR;
```

**Get Automatic Mappings**
- **Prepare Ontology Terms**
  - Query the HPO and DOID ontologies to retrieve:
    - Class names and definitions
    - DbXRefs to RxNorm
    - Synonyms: _oboInOwl:hasExactSynonym_, _oboInOwl:hasBroadSynonym_, _oboInOwl:hasNarrowSynonym_, _oboInOwl:hasRelatedSynonym_

- **Find Exact Matches**
  - Use the DbXRefs from each ontology to identify exact matches between RxNorm ingredients and each ontology
  - Look for exact matches between the RxNorm ingredient labels and ontology term labels, definitions, and synonyms

- **Build a Bag-of-Words Model with TF-IDF Normalization**
  - RxNorm ingredient codes are represented by their labels and ontology terms are represented by their label, definitions, and synonyms
  - Calculate cosine similarity between all RxNorm ingredient codes and ontology terms

**Manual Mapping**
  - All terms not mapped at child or ancestor level by automatic methods were then manually mapped.
  - [DrugBank]()(January 2019) and [Zooma]()(January 2019) were used to search for additional mappings
  - OWL constructors were utilized when a single ontology concept was unable to provide adequate coverage of the RxNorm ingredient codes (as shown in the table above).

<br>

### Annotation Verification
This [form](https://paper.dropbox.com/doc/PEDSnet-OMOP-Medication-Annotation-Verification--AaZ1p5D1bu8Yfc29uV9Kw4lYAg-zMHhOtnOYlUMY56H9YUZn) will be used to document our efforts to verify a random subset (n=111; 40% (n=58) of the constructor mappings, 20% of the manual mappings (n=45), and 8 unmapped terms) of the mappings between RxNorm ingredient codes and ontology terms from each of the ontologies. A total of 117 terms were verified.

#### Spreadsheet
The subset of randomly selected RxNorm ingredient codes that will be verified (n=111), can be found [here](https://docs.google.com/spreadsheets/d/1AUDpPicBOJ8SZmKKfx1JPOlvy26HreLgmWYPDwj3K94/edit#gid=0). For the purposes of this document, a screenshot of the table is also shown below (click on image to enlarge).

![](https://paper-attachments.dropbox.com/s_EA41505A959D446E458FEDB894A25FF3452F618A434B76A122CBEFDE42708CCC_1553900569637_Screen+Shot+2019-03-29+at+17.02.29.png)

If you select the column heading and then hover your mouse over the cell, the definition of column will appear.

#### Resources
To verify or search the ontologies for alternative terms, please use the following:
- VO: http://www.violinet.org/vaccineontology/index.php
- ChEBI: https://www.ebi.ac.uk/chebi/
- PRO: https://proconsortium.org/pro/pro.shtml
- NCBITaxon: https://github.com/obophenotype/ncbitaxon

#### Verification Instructions
- To verify each of the mappings, please work row-by-row considering each RxNorm ingredient code within the context of the ontology mappings that have been provided.
- I recommend searching each RxNorm ingredient code in each of the ontology browsers (shown above) for all mappings you don’t agree with.
- The goal is to find the best mapping between a single or if needed, multiple ontology terms and a RxNorm ingredient code. The mappings I am asking you to review were randomly selected from a larger subset of the most difficult to match, so I will not be surprised if your expertise results in updated mappings that make much more sense than what I originally provided.
