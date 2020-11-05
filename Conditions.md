### Data Description 
This section provides an overview of the clinical data available for mapping. To create the mappings, clinical data was pulled in two waves from an OMOP (`v5.0`) PEDSNet (`v3.0`)-normalized instance of Children's Hospital of Colorado data ([`#15-0445`](https://www.dropbox.com/s/kn9n5lygo2fc5d6/Stamped_OMOP%20CDM%20COMIRB%20Protocol_v2_11.29.15.pdf?dl=1)). The first waved returned all condition concepts ids used at least 1 time in practice (`n=29,129`). The second wave returned all standard SNOMED-CT concept ids not used in practice (`n=109,719`). Once the `29,129` concepts used in practice were removed, there `80,590` were standard SNOMED-CT concepts that had not been used in practice.

**SQL Queries**  
- [x] Condition Concepts Used in Practice ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_conditionoccurrence-sql))  
- [x] Standard SNOMED-CT Condition Concepts ([`GitHub Gist`](https://gist.github.com/callahantiff/7b84c1bc063ad162bf5bdf5e578d402f#file-omopconcepts_conditionoccurrence_allstandardconcepts-sql))  

An example of the output data produced by these queries is shown below:

CONCEPT_ID | CONCEPT_SOURCE_CODE | CONCEPT_LABEL | CONCEPT_SOURCE_LABEL | CONCEPT_VOCAB | CONCEPT_VOCAB_VERSION | CONCEPT_SYNONYM | ANCESTOR_CONCEPT_ID | ANCESTOR_SOURCE_CODE | ANCESTOR_LABEL | ANCESTOR_VOCAB | ANCESTOR_VOCAB_VERSION
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
4331309 | snomed:419381000000107 \| read:Gyu5K00 \| snomed:22653005 \| icd10:I40.0 \| icd10:I41.0 \| ciel:115426 \| snomed:194959002 \| read:G52y600 \| icd10cm:I40.0 \| ciel:115427 | Myocarditis due to infectious agent | [X]Myocarditis in other infectious and parasitic diseases classified elsewhere \| Infective myocarditis \| Infective Myocarditis \| Myocarditis due to Infectious Agent \| Myocarditis due to infectious agent \| Septic myocarditis NOS \| Myocarditis in bacterial diseases classified elsewhere | Read \| ICD10 \| CIEL \| SNOMED \| ICD10CM | NHS READV2 21.0.0 20160401000001 + DATAMIGRATION_25.0.0_20180403000001 \| 2016 Release \| ICD10CM FY2018 code descriptions \| Openmrs 1.11.0 20150227 \| SnomedCT Release 20180131 | Myocarditis due to infectious agent \| Infective myocarditis \| Myocarditis due to infectious agent (disorder) | 4027384 \| 4027255 \| 4178818 | snomed:128139000 \| snomed:128599005 \| snomed:251052000 | Arthropod-borne disease \| Inflammatory disorder of mediastinum \| Finding by site | MedDRA \| SNOMED | MedDRA version 19.1 \| SnomedCT Release 20180131
37018594 | snomed:80251000119104 | Complement level below reference range | Complement level below reference range | SNOMED | SnomedCT Release 20180131 | Complement level below reference range \| Complement level below reference range (finding) | 36402192 \| 36313966 \| 36303153 | meddra:10061253 \| snomed:404684003 \| meddra:10027428 | Evaluation finding \| Metabolic disorders NEC \| Measurement finding below reference range | MedDRA \| SNOMED | MedDRA version 19.1 \| SnomedCT Release 20180131
442264 | icd10cm:M67.843 \| read:N22yz12 \| snomed:68172002 \| icd10cm:M67.854 \| icd10cm:M67.853 \| icd10cm:M67.834 \| snomed:307980004 \| snomed:202982002 \| read:N22..00 \| icd10cm:M67.844 \| icd10cm:M67.824 \| icd10cm:M67.873 \| icd10cm:M67.823 \| icd10cm:M67.863 \| icd10cm:M67.874 \| ciel:141984 \| icd10cm:M67.833 \| icd10cm:M67.864 \| snomed:202899002 \| snomed:308181003 | Disorder of tendon | Other specified disorders of tendon, right hand \| Other specified disorders of tendon, right elbow \| Other specified disorders of tendon, left hip \| Other specified disorders of tendon, right hip \| Other specified disorders of tendon, left ankle and foot \| Other disorders of the synovium, tendon and bursa \| Other specified disorders of tendon, right wrist \| Other tendon disorder NOS \| Other specified disorders of tendon, left elbow \| Other specified disorders of tendon, right ankle and foot \| Disorder of tendon \| Other specified disorders of tendon, right knee \| Other specified disorders of tendon, left wrist \| Tendon disorder \| Calcification of tendon NOS \| Disorder of Tendon \| Other specified disorders of tendon, left knee \| Other specified disorders of tendon, left hand | ICD10CM \| Read \| SNOMED \| CIEL | ICD10CM FY2018 code descriptions \| NHS READV2 21.0.0 20160401000001 + DATAMIGRATION_25.0.0_20180403000001 \| Openmrs 1.11.0 20150227 \| SnomedCT Release 20180131 | Disorder of tendon (disorder) \| Disorder of tendon \| Tendon disorder | 36503288 \| 36516772 \| 36303153 | meddra:10022891 \| meddra:10061253 \| snomed:123946008 | Connective tissue disorder \| Musculoskeletal finding \| Disorder of body system | MedDRA \| SNOMED | MedDRA version 19.1 \| SnomedCT Release 20180131

<br>

### Ontology Data 
`OMOP` Condition concept ids were mapped to:
- Phenotypes ([Human Phenotype Ontology (HP)](https://hpo.jax.org/))  
- Diseases ([MonDO Disease Ontology (MONDO)](http://mondo.monarchinitiative.org/))  

<br> 

### Mapping Examples

Example | Clinical Code | Ontology Mapping
:--:|--|--  
Exact Mapping | SNOMED_CT_23024003:Macrogyria | lissencephaly ([`DOID_0050453`](http://www.disease-ontology.org/?id=DOID:0050453))<br>Macrogyria([`HP_0007227`](https://hpo.jax.org/app/browse/term/HP:0007227))
Synonym Mapping | SNOMED_CT_230438007:Acquired epileptic aphasia | Landau-Kleffner syndrome ([`DOID_2538`](http://www.disease-ontology.org/?id=DOID:2538))
Synonym Mapping | SNOMED_CT_20607006:Gingivostomatitis | Stomatitis ([`HP_0010280`](https://hpo.jax.org/app/browse/term/HP:0010280))
Ancestor Mapping | SNOMED_CT_23045005:Iinsulin dependent diabetes mellitus type 1A | Type 1 diabetes mellitus ([`DOID_9744`](http://www.disease-ontology.org/?id=DOID:9744))<br>Type 1 diabetes mellitus ([`HP_010065`](https://hpo.jax.org/app/browse/term/HP:010065))
Constructor Mapping | SNOMED_CT_787001:Rheumatic mitral stenosis with regurgitation | Mitral stenosis ([`HP_0001718`](https://hpo.jax.org/app/browse/term/HP:0001718))<br>Mitral regurgitation ([`HP_0001653`](https://hpo.jax.org/app/browse/term/HP:0001653))
