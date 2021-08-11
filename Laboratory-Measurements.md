***  
### Data Description 
***  
To create the mappings, clinical data was pulled in two waves from an OMOP (`v5.0`) PEDSNet (`v3.0`)-normalized instance of Children's Hospital of Colorado data ([`#15-0445`](https://www.dropbox.com/s/kn9n5lygo2fc5d6/Stamped_OMOP%20CDM%20COMIRB%20Protocol_v2_11.29.15.pdf?dl=1)). Two types of data were combined prior to performing mapping on this domain:  
- The first wave of data was pulled from `CHCO` contained only those concepts that were used at least once in clinical practice. This set contained a total of `1,606` LOINC concepts or `4,425` lab test results (more information on how lab test results were identified below).  
- The initial set of `CHCO` data were supplemented by adding the latest `LOINC2HPO` annotations. The current annotation set ([annotations.tsv](https://github.com/TheJacksonLaboratory/loinc2hpoAnnotation/blob/develop/Data/TSVSingleFile/annotations.tsv); last updated `06/07/2020`) was downloaded from the develop branch of the [LOINC2HPO GitHub repository](https://github.com/TheJacksonLaboratory/loinc2hpoAnnotation) on `08/12/2020`). Of the `3,119` unique codes obtained from `LOINC2HPO` (`7,421` unique results), `631` overlapped with the `OMOP` measurement terms retrieved from `CHCO` and were excluded. An additional `11` concepts were excluded due to being deprecated. The final set of processed terms included `2,477` unique LOINC concepts or `6,844` lab test results. 

*Identifying LOINC Scale and Result Type*  
- All lab test scale types (i.e. ordinal, nominal, quantitative, qualitative, narrative, doc, and panel) were initially eligible to be mapped. The scale type of each lab test was identified by parsing the free-text text in the concept synonym field for the presence of any of the scale types listed above.  
- Result type was identified using a two-step approach. First, we analyzed the reference ranges available in the patient data. If at least one numeric result was reported, the result type was recorded as `Normal/Low/High` and if a `positive` or `negative` result was reported it was recorded as `Positive/Negative`. Then, for all lab tests without a reference range in the data, the result type was obtained by parsing the free-text in the concept synonym field. For all tests with an ordinal scale type, if the keywords `presence` or `screen` were identified, the result type was reported as `Positive/Negative`. All tests with a quantitative scale type were given the result type `Normal/Low/High`. All other scale types were annotated with `Unknown Result Type`. 

**SQL Queries**  
- [x] CHCO Measurements Used in Practice ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_measurements-sql))  
- [x] Standard LOINC2HPO Concepts Not Used In Practice ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_measurements_loinc2hpo-sql))    

An example of the output data produced by these queries is shown below (_click on image to enlarge it_):

<a target="_blank" href="https://user-images.githubusercontent.com/8030363/129101012-91453c1f-8cf0-4218-aff9-73cf4bd266c3.png"> <img src="https://user-images.githubusercontent.com/8030363/129101012-91453c1f-8cf0-4218-aff9-73cf4bd266c3.png"></a> 

<!--
CONCEPT_ID | CONCEPT_SOURCE_CODE | CONCEPT_LABEL | CONCEPT_VOCAB | CONCEPT_VOCAB_VERSION | CONCEPT_SYNONYM | ANCESTOR_CONCEPT_ID | ANCESTOR_SOURCE_CODE | ANCESTOR_LABEL | ANCESTOR_VOCAB | ANCESTOR_VOCAB_VERSION | SCALE | RESULT_TYPE
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
40771573 | loinc:69052-9 | Flow cytometry specialist review of results | LOINC | LOINC 2.64 | Flow cytometry specialist review of results \| Flow cytometry specialist review \| Dynamic; Impression; Impression/interpretation of study; Impressions; Interp; Interpretation; Misc; Miscellaneous; Narrative; Other; Point in time; Random; Report; To be specified in another part of the message; Unspecified | 36208195 \| 36206173 \| 40771573 \| 45876017 | loinc:LP248770-2 \| loinc:69052-9 \| loinc:LP29693-6 \| MISC | Laboratory Categories \| Miscellaneous \| Lab terms not yet categorized \| Flow cytometry specialist review of results | LOINC | LOINC 2.64 | NAR | Normal/Low/High
3050001 | loinc:46252-3 | Acylcarnitine pattern [Interpretation] in Serum or Plasma | LOINC | LOINC 2.64 | Acylcarnitine pattern SerPl-Imp \| Acyl carnitine; Acylcarni; Chemistry; Impression; Impression/interpretation of study; Impressions; Interp; Interpretation; Nominal; Pl; Plasma; Plsm; Point in time; Random; SerP; SerPl; SerPlas; Serum; Serum or plasma; SR \| Acylcarnitine pattern [Interpretation] in Serum or Plasma | 3047123 \| 40785853 \| 40789215 \| 21496441 \| 40792372 \| 36206173 \| 36208195 \| 45876002 \| 40772935 \| 3050001 \| 45876249 \| 40783186 \| 45876033 \| 40794997 \| 40785803 \| 40796128 | loinc:43433-2 \| loinc:LP15318-6 \| loinc:CHEM \| loinc:LP31388-9 \| loinc:LP29693-6 \| loinc:PANEL.CHEM \| loinc:LP71614-9 \| loinc:LP248770-2 \| loinc:LP14482-1 \| loinc:LP32744-2 \| loinc:LP15705-4 \| loinc:46252-3 \| loinc:LP30844-2 \| loinc:PANEL \| loinc:LP14483-9 \| loinc:LP40271-6 | Acylcarnitine panel - Serum or Plasma \| Chemistry \| Order set \| Chemistry, challenge \| Acylcarnitine pattern \| Bld-Ser-Plas \| Carnitine \| Urinalysis \| Acylcarnitine \| Lipids \| Acylcarnitine pattern [Interpretation] in Serum or Plasma \| Acylcarnitine pattern \| Carnitine esters \| Laboratory Categories \| Chemistry order set \| Lab terms not yet categorized | LOINC | LOINC 2.64 | NOM | Normal/Low/High
--->

<br>

***  
### Ontology Data 
***  
`OMOP` Measurement concept ids were mapped to:  
- Phenotypes ([Human Phenotype Ontology (HPO)](https://hpo.jax.org/)) 
- Anatomical entities ([Uber-Anatomy Ontology (UBERON)](http://uberon.org/))   
- Organisms ([NCBI Organism Taxonomy (NCBITaxon)](https://www.ncbi.nlm.nih.gov/taxonomy))  
- Proteins ([Protein Ontology (PRO)](https://proconsortium.org/))  
- Chemicals, hormones, and enzymes ([Chemical Entities of Biological Interest (CHEBI)](https://www.ebi.ac.uk/chebi/))
- Cells ([Cell Ontology (CL)](https://github.com/obophenotype/cell-ontology))  

<br> 

***  
### Mapping Examples
***  

An example of the mappings generated for the concepts in the table above shown below (_click on image to enlarge it_):

<a target="_blank" href="https://user-images.githubusercontent.com/8030363/129103022-f4d9140d-6b03-43b7-94f4-b0e895d88cae.png"> <img src="https://user-images.githubusercontent.com/8030363/129103022-f4d9140d-6b03-43b7-94f4-b0e895d88cae.png"></a> 

<!--
CONCEPT_ID | STANDARD | CONCEPT_LABEL | UMLS_CUI | UMLS_SEMANTIC_TYPE | SCALE | RESULT_TYPE | NEGATION | HP_LOGIC | HP_URI | HP_LABEL | HP_MAPPING | HP_EVIDENCE | CHEBI_LOGIC | CHEBI_URI | CHEBI_LABEL | CHEBI_MAPPING | CHEBI_EVIDENCE | CL_LOGIC | CL_URI | CL_LABEL | CL_MAPPING | CL_EVIDENCE | UBERON_LOGIC | UBERON_URI | UBERON_LABEL | UBERON_MAPPING | UBERON_EVIDENCE | NCBITAXON_LOGIC | NCBITAXON_URI | NCBITAXON_LABEL | NCBITAXON_MAPPING | NCBITAXON_EVIDENCE | PR_LOGIC | PR_URI | PR_LABEL | PR_MAPPING | PR_EVIDENCE
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
3000003 | S | Asparagus   IgE Ab [Units/volume] in Serum | C0483670 | Clinical   Attribute | QUANT | Normal | TRUE | NOT | HP_0410228 | increased   anti-plant based food allergen ige antibody level | Manual | LOINC2HPO   Validated Mapping | N/A | CHEBI_50904 | allergen | Manual | Hand   Mapping | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | N/A | UBERON_0001977 | blood   serum | Automatic   Exact - Concept | OBO_hasExactSynonym-OMOP_CONCEPT_SYNONYM:serum   \| Hand Mapping | N/A | NCBITaxon_4686 | asparagus   officinalis | Manual | Hand   Mapping | N/A | PR_000050032 | immunoglobulin   complex (human) | Manual | Hand Mapping
3000003 | S | Asparagus   IgE Ab [Units/volume] in Serum | C0483670 | Clinical   Attribute | QUANT | Low | FALSE | N/A | HP_0010701 | abnormal   immunoglobulin level | Manual | Hand   Mapping - adding annotation to the original LOINC2HPO mapping in order to   represent lab tests results below the reference range | N/A | CHEBI_50904 | allergen | Manual | Hand   Mapping | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | N/A | UBERON_0001977 | blood   serum | Automatic   Exact - Concept | OBO_hasExactSynonym-OMOP_CONCEPT_SYNONYM:serum   \| Hand Mapping | N/A | NCBITaxon_4686 | asparagus   officinalis | Manual | Hand   Mapping | N/A | PR_000050032 | immunoglobulin   complex (human) | Manual | Hand Mapping
3000003 | S | Asparagus   IgE Ab [Units/volume] in Serum | C0483670 | Clinical   Attribute | QUANT | High | FALSE | N/A | HP_0410228 | increased   anti-plant based food allergen ige antibody level | Manual | LOINC2HPO   Validated Mapping | N/A | CHEBI_50904 | allergen | Manual | Hand   Mapping | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | N/A | UBERON_0001977 | blood   serum | Automatic   Exact - Concept | OBO_hasExactSynonym-OMOP_CONCEPT_SYNONYM:serum   \| Hand Mapping | N/A | NCBITaxon_4686 | asparagus   officinalis | Manual | Hand   Mapping | N/A | PR_000050032 | immunoglobulin   complex (human) | Manual | Hand Mapping
3000034 | S | Microalbumin   urine | C0798130 | Clinical   Attribute | QUANT | Normal | TRUE | NOT | HP_0012594 | microalbuminuria | Manual | LOINC2HPO   Validated Mapping | N/A | CHEBI_36080 | protein | Automatic   Exact - Ancestor | OBO_LABEL-OMOP_ANCESTOR_LABEL:protein   \| OBO_hasRelatedSynonym-OMOP_ANCESTOR_LABEL:protein | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | N/A | UBERON_0001088 | urine | Automatic   Exact - Ancestor | OBO_LABEL-OMOP_ANCESTOR_LABEL:urine   \| CONCEPT_SIMILARITY:UBERON_0001088_0.393 | N/A | NCBITaxon_9606 | homo   sapiens | Manual | Hand   Mapping | N/A | PR_000029067 | homo   sapiens protein | Manual | Hand Mapping
3000034 | S | Microalbumin   urine | C0798130 | Clinical   Attribute | QUANT | Low | FALSE | N/A | HP_0020129 | abnormal   urine protein level | Manual | Hand   Mapping - adding annotation to the original LOINC2HPO mapping in order to   represent lab tests results below the reference range | N/A | CHEBI_36080 | protein | Automatic   Exact - Ancestor | OBO_LABEL-OMOP_ANCESTOR_LABEL:protein   \| OBO_hasRelatedSynonym-OMOP_ANCESTOR_LABEL:protein | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | N/A | UBERON_0001088 | urine | Automatic   Exact - Ancestor | OBO_LABEL-OMOP_ANCESTOR_LABEL:urine   \| CONCEPT_SIMILARITY:UBERON_0001088_0.393 | N/A | NCBITaxon_9606 | homo   sapiens | Manual | Hand   Mapping | N/A | PR_000029067 | homo   sapiens protein | Manual | Hand Mapping
3000034 | S | Microalbumin   urine | C0798130 | Clinical   Attribute | QUANT | High | FALSE | N/A | HP_0012594 | microalbuminuria | Manual | LOINC2HPO   Validated Mapping | N/A | CHEBI_36080 | protein | Automatic   Exact - Ancestor | OBO_LABEL-OMOP_ANCESTOR_LABEL:protein   \| OBO_hasRelatedSynonym-OMOP_ANCESTOR_LABEL:protein | NONE | NONE | NONE | Unmapped | No   applicable ontology term in current release | N/A | UBERON_0001088 | urine | Automatic   Exact - Ancestor | OBO_LABEL-OMOP_ANCESTOR_LABEL:urine   \| CONCEPT_SIMILARITY:UBERON_0001088_0.393 | N/A | NCBITaxon_9606 | homo   sapiens | Manual | Hand   Mapping | N/A | PR_000029067 | homo   sapiens protein | Manual | Hand Mapping
--->
