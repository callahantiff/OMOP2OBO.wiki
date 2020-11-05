### Data Description 
This section provides an overview of the clinical data available for mapping. To create the mappings, clinical data was pulled in two waves from an OMOP (`v5.0`) PEDSNet (`v3.0`)-normalized instance of Children's Hospital of Colorado data ([`#15-0445`](https://www.dropbox.com/s/kn9n5lygo2fc5d6/Stamped_OMOP%20CDM%20COMIRB%20Protocol_v2_11.29.15.pdf?dl=1)). A total of `56,200` drug-ingredient concepts were eligible for mapping (`51,941` drugs; `11,807` ingredients). The first waved returned all drug concepts ids used at least 1 time in practice (`9,175` drugs; `1,697` ingredients). The second wave returned all standard drug concepts ids from RxNorm (`42,766` drugs; `10,110` ingredients).

**SQL Queries**  
- [x] Drug Exposure Ingredients Used in Practice ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_drugexposure-sql))  
- [x] Standard RxNorm Drug Ingredients Concepts ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_drugexposure_allstandardconcepts-sql))   

An example of the output data produced by these queries is shown below:

CONCEPT_ID | CONCEPT_SOURCE_CODE | CONCEPT_LABEL | CONCEPT_VOCAB | CONCEPT_VOCAB_VERSION | CONCEPT_SYNONYM | ANCESTOR_CONCEPT_ID | ANCESTOR_SOURCE_CODE | ANCESTOR_LABEL | ANCESTOR_VOCAB | ANCESTOR_VOCAB_VERSION | INGREDIENT_CONCEPT_ID | INGREDIENT_SOURCE_CODE | INGREDIENT_LABEL | INGREDIENT_VOCAB | INGREDIENT_VOCAB_VERSION | INGREDIENT_SYNONYM | INGRED_ANCESTOR_CONCEPT_ID | INGRED_ANCESTOR_SOURCE_CODE | INGRED_ANCESTOR_LABEL | INGRED_ANCESTOR_VOCAB | INGRED_ANCESTOR_VOCAB_VERSION
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm Full 20180507 | Vitamin B Complex | 19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm | 19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm Full 20180507 | Vitamin B Complex | 19010970 | rxnorm:11251 | Vitamin B Complex | RxNorm | RxNorm Full 20180507
19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm Full 20180507 | Bifidobacterium Infantis | 19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm | 19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm Full 20180507 | Bifidobacterium Infantis | 19136097 | rxnorm:100213 | Bifidobacterium Infantis | RxNorm | RxNorm Full 20180507
1401440 | rxnorm:198644 | Garlic preparation 100 MG Oral Tablet | RxNorm | RxNorm Full 20180507 | Garlic preparation 100 MG Oral Tablet | 40047801 \| 1401500 \| 36222902 \| 36217214 \| 1401440 \| 36222903 \| 1401437 \| 36217216 | rxnorm:198644 \| rxnorm:1163938 \| rxnorm:1163937 \| rxnorm:265647 \| rxnorm:375084 \| rxnorm:331973 \| rxnorm:1151133 \| rxnorm:1151131 | Garlic preparation 100 MG \| Pill \| Oral Product \| Garlic preparation 100 MG Oral Tablet \| Garlic preparation Oral Tablet \| Garlic preparation Pill \| Garlic preparation Oral Product \| Garlic preparation | RxNorm | RxNorm | 1401437 | rxnorm:265647 | Garlic preparation | RxNorm | RxNorm Full 20180507 | Garlic preparation | 40047801 \| 36222902 \| 1401500 \| 36217214 \| 1401440 \| 1401437 \| 36222903 \| 36217216 | rxnorm:1163937 \| rxnorm:198644 \| rxnorm:265647 \| rxnorm:1163938 \| rxnorm:375084 \| rxnorm:331973 \| rxnorm:1151131 \| rxnorm:1151133 | Garlic preparation 100 MG \| Oral Product \| Pill \| Garlic preparation Oral Tablet \| Garlic preparation Oral Product \| Garlic preparation 100 MG Oral Tablet \| Garlic preparation \| Garlic preparation Pill | RxNorm | RxNorm Full 20180507

<br>

### Ontology Data 
`OMOP` Drug Exposure ingredient concept ids were mapped to:  
- Chemicals, hormones, and enzymes ([Chemical Entities of Biological Interest (CHEBI)](https://www.ebi.ac.uk/chebi/)) 
- Organisms ([NCBI Organism Taxonomy (NCBITaxon)](https://www.ncbi.nlm.nih.gov/taxonomy))  
- Proteins ([Protein Ontology (PR)](https://proconsortium.org/))  
- Vaccines/Immunizations ([Vaccine Ontology (VO)](http://www.violinet.org/vaccineontology/))

<br> 

### Mapping Examples

Example | Drug | Ingredient | Ontology Mapping  
:--:|:--:|:--:|:--:  
Exact Mapping | RxNorm ID_10502:Thioridazine 25 MG Oral Tablet | thioridazine | thioridazine ([`CHEBI_9566`](https://www.ebi.ac.uk/ols/ontologies/chebi/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_9566))  
Synonym Mapping | RxNorm_7652598:Typhoid Vaccine Live Ty21a 2000000000 UNT Delayed Release Oral Capsule | Vivotif | Vivotif (USA) ([`VO_0000120`](https://www.ebi.ac.uk/ols/ontologies/vo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FVO_0000120))  
Ancestor Mapping | RxNorm_1232150:Aflibercept | Aflibercept | vascular endothelial growth factor receptor antagonist ([`CHEBI_65207`](https://www.ebi.ac.uk/ols/ontologies/chebi/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_65207))
Constructor Mapping | RxNorm_763096:Poliovirus Vaccine Inactivated, Type 1 (Mahoney) | Poliovirus Vaccine Inactivated, Type 1 | Human poliovirus 1 Mahoney ([`NCBITaxon_12081`](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FNCBITaxon_12081)) <br><br> Poliovirus vaccine ([`VO_0000664`](https://www.ebi.ac.uk/ols/ontologies/vo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FVO_0000664)) <br><br> Inactivated viral vaccine ([`VO_0000712`](https://www.ebi.ac.uk/ols/ontologies/vo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FVO_0000712)) 
