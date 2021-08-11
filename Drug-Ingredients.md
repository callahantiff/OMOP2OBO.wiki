***  
### Data Description 
***  
To create the mappings, clinical data was pulled in two waves from an OMOP (`v5.0`) PEDSNet (`v3.0`)-normalized instance of Children's Hospital of Colorado data ([`#15-0445`](https://www.dropbox.com/s/kn9n5lygo2fc5d6/Stamped_OMOP%20CDM%20COMIRB%20Protocol_v2_11.29.15.pdf?dl=1)). A total of `56,200` drug-ingredient concepts were eligible for mapping (`51,941` drugs; `11,807` ingredients). The first waved returned all drug concepts used at least 1 time in practice (`9,175` drugs; `1,697` ingredients). The second wave returned all RxNorm concepts (`42,766` drugs; `10,110` ingredients).

**SQL Queries**  
- [x] Drug Exposure Ingredients Used in Practice ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_drugexposure-sql))  
- [x] Standard RxNorm Drug Ingredients Concepts ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_drugexposure_allstandardconcepts-sql))   

An example of the output data produced by these queries is shown below (_click on image to enlarge it_):

<a target="_blank" href="https://user-images.githubusercontent.com/8030363/129101044-15cc88fc-0d85-4de4-9ccb-bce4146ad84f.png"> <img src="https://user-images.githubusercontent.com/8030363/129101044-15cc88fc-0d85-4de4-9ccb-bce4146ad84f.png"></a> 

<!--
CONCEPT_ID | CONCEPT_SOURCE_CODE | CONCEPT_LABEL | CONCEPT_VOCAB | CONCEPT_VOCAB_VERSION | CONCEPT_SYNONYM | ANCESTOR_CONCEPT_ID | ANCESTOR_SOURCE_CODE | ANCESTOR_LABEL | ANCESTOR_VOCAB | ANCESTOR_VOCAB_VERSION | INGREDIENT_CONCEPT_ID | INGREDIENT_SOURCE_CODE | INGREDIENT_LABEL | INGREDIENT_VOCAB | INGREDIENT_VOCAB_VERSION | INGREDIENT_SYNONYM | INGRED_ANCESTOR_CONCEPT_ID | INGRED_ANCESTOR_SOURCE_CODE | INGRED_ANCESTOR_LABEL | INGRED_ANCESTOR_VOCAB | INGRED_ANCESTOR_VOCAB_VERSION
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm Full 20180507 | Vitamin B Complex | 19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm | 19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm Full 20180507 | Vitamin B Complex | 19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm Full 20180507
19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm Full 20180507 | Bifidobacterium Infantis | 19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm | 19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm Full 20180507 | Bifidobacterium Infantis | 19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm Full 20180507
1401440 | rxnorm:198644 | Garlic preparation 100 MG Oral Tablet | RxNorm | RxNorm Full 20180507 | Garlic preparation 100 MG Oral Tablet | 40047801 \| 1401500 \| 36222902 \| 36217214 \| 1401440 \| 36222903 \| 1401437 \| 36217216 | rxnorm:198644 \| rxnorm:1163938 \| rxnorm:1163937 \| rxnorm:265647 \| rxnorm:375084 \| rxnorm:331973 \| rxnorm:1151133 \| rxnorm:1151131 | Garlic preparation 100 MG \| Pill \| Oral Product \| Garlic preparation 100 MG Oral Tablet \| Garlic preparation Oral Tablet \| Garlic preparation Pill \| Garlic preparation Oral Product \| Garlic preparation | RxNorm | RxNorm | 1401437 | rxnorm:265647 | Garlic preparation | RxNorm | RxNorm Full 20180507 | Garlic preparation | 40047801 \| 36222902 \| 1401500 \| 36217214 \| 1401440 \| 1401437 \| 36222903 \| 36217216 | rxnorm:1163937 \| rxnorm:198644 \| rxnorm:265647 \| rxnorm:1163938 \| rxnorm:375084 \| rxnorm:331973 \| rxnorm:1151131 \| rxnorm:1151133 | Garlic preparation 100 MG \| Oral Product \| Pill \| Garlic preparation Oral Tablet \| Garlic preparation Oral Product \| Garlic preparation 100 MG Oral Tablet \| Garlic preparation \| Garlic preparation Pill | RxNorm | RxNorm Full 20180507
--->

<br>

***  
### Ontology Data 
***  
`OMOP` Drug Exposure ingredient concept ids were mapped to:  
- Chemicals, hormones, and enzymes ([Chemical Entities of Biological Interest (CHEBI)](https://www.ebi.ac.uk/chebi/)) 
- Organisms ([NCBI Organism Taxonomy (NCBITaxon)](https://www.ncbi.nlm.nih.gov/taxonomy))  
- Proteins ([Protein Ontology (PR)](https://proconsortium.org/))  
- Vaccines/Immunizations ([Vaccine Ontology (VO)](http://www.violinet.org/vaccineontology/))

<br> 

***  
### Mapping Examples
***  

An example of the mappings generated for the concepts in the table above shown below (_click on image to enlarge it_):

<a target="_blank" href="https://user-images.githubusercontent.com/8030363/129101027-29a69371-d425-40eb-b09d-2e520d81a61b.png"> <img src="https://user-images.githubusercontent.com/8030363/129101027-29a69371-d425-40eb-b09d-2e520d81a61b.png"></a> 

<!--
CONCEPT_ID | STANDARD_CONCEPT | CONCEPT_LABEL | UMLS_CUI | UMLS_SEM_TYPE | CHEBI_LOGIC | CHEBI_URI | CHEBI_LABEL | CHEBI_MAPPING | CHEBI_EVIDENCE | NCBITAXON_LOGIC | NCBITAXON_URI | NCBITAXON_LABEL | NCBITAXON_MAPPING | NCBITAXON_EVIDENCE | PR_LOGIC | PR_URI | PR_LABEL | PR_MAPPING | PR_EVIDENCE | VO_LOGIC | VO_URI | VO_LABEL | VO_MAPPING | VO_EVIDENCE
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
507832 | S | Human   herpesvirus 3 | C0042338 | Virus | N/A | CHEBI_60816 | immunogen | Manual | Hand   Mapping | N/A | NCBITaxon_10335 | human   alphaherpesvirus 3 | Automatic   Exact - Concept | OBO_hasExactSynonym-OMOP_ANCESTOR_LABEL:human_herpesvirus_3   \| OBO_hasExactSynonym-OMOP_CONCEPT_LABEL:human_herpesvirus_3 \|   OBO_hasExactSynonym-OMOP_CONCEPT_SYNONYM:human_herpesvirus_3 \|   CONCEPT_SIMILARITY:NCBITaxon_10335_1.0 | N/A | PR_000036197 | viral   protein | Manual | Hand   Mapping | N/A | VO_0000729 | herpes   simplex virus vaccine | Manual | Hand   Mapping
537647 | S | palivizumab | C0672596 | Amino   Acid, Peptide, or Protein \| Pharmacologic Substance \| Immunologic Factor | AND | CHEBI_17089   \| CHEBI_35441 | glycoprotein   \| antiinfective agent | Manual   Constructor | Expert   Reviewed Mapping \| Hand Mapping | N/A | NCBITaxon_11250 | Human   orthopneumovirus | Manual | Expert   Reviewed Mapping \| Hand Mapping | N/A | PR_000036197 | viral   protein | Manual | Expert   Reviewed Mapping \| Hand Mapping | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release
700253 | S | Thiopental | C0039925 | Organic   Chemical \| Pharmacologic Substance | N/A | CHEBI_102166 | thiopental | Automatic   Exact - Concept | OBO_DbXref-OMOP_ANCESTOR_SOURCE_CODE:drugbank_db00599   \| OBO_LABEL-OMOP_CONCEPT_LABEL:thiopental \|   OBO_hasExactSynonym-OMOP_CONCEPT_LABEL:thiopental \|   OBO_LABEL-OMOP_ANCESTOR_LABEL:thiopental \|   OBO_hasExactSynonym-OMOP_ANCESTOR_LABEL:thiopental \| OBO_LABEL-OMOP_CONCEPT_SYNONYM:thiopental   \| OBO_hasExactSynonym-OMOP_CONCEPT_SYNONYM:thiopental \|   CONCEPT_SIMILARITY:CHEBI_102166_1.0 | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release
700299 | S | Thioridazine | C0039943 | Organic   Chemical \| Pharmacologic Substance | OR | CHEBI_48566   \| CHEBI_9566 | thioridazine   hydrochloride \| thioridazine | Automatic   Constructor - Concept | OBO_DbXref-OMOP_ANCESTOR_SOURCE_CODE:drugbank_db00679   \| OBO_LABEL-OMOP_ANCESTOR_LABEL:thioridazine \|   OBO_hasRelatedSynonym-OMOP_ANCESTOR_LABEL:thioridazine \|   OBO_LABEL-OMOP_CONCEPT_LABEL:thioridazine \|   OBO_hasRelatedSynonym-OMOP_CONCEPT_LABEL:thioridazine \|   OBO_LABEL-OMOP_CONCEPT_SYNONYM:thioridazine \|   OBO_hasRelatedSynonym-OMOP_CONCEPT_SYNONYM:thioridazine \|   CONCEPT_SIMILARITY:CHEBI_48566_0.614 \| CONCEPT_SIMILARITY:CHEBI_9566_1.0 | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release
--->
