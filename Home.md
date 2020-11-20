## OMOP2OBO

***

<img width="300" align="right" alt="Screen Shot 2020-10-14 at 20 48 36" src="https://user-images.githubusercontent.com/8030363/96350526-7d09a680-1073-11eb-9e45-a510c496bcc1.png">

## Project Description  

*Motivation*  
A significant promise of electronic health records (EHRs) lies in the ability to perform large-scale investigations of mechanistic drivers of complex diseases. Despite significant progress in biomarker discovery, this promise remains largely aspirational due to its disconnectedness from biomedical knowledge ([`PMID:32335224`](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7179504/), [`PMID:30304648`](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6503847/)). Linking molecular data to clinical EHR data will support biologically meaningful analysis of that data, and can be achieved by integrating knowledge about biology and pathophysiology from multiple ontologies. Similar to clinical terminologies, computational ontologies are classification systems that provide detailed representations of a specific domain of knowledge consisting of a set of concepts and logically defined relationships. Unlike most clinical terminologies, ontologies are computable and interoperable, which means they can be logically verified using description logics and easily integrated with other ontologies and non-ontological data including data from basic science and clinical research ([`PMID:30304648`](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6503847/)).

The usefulness of normalizing (i.e. mapping or annotating) clinical data to ontologies, like those in the Open Biomedical Ontology (OBO) Foundry, has been recognized as a fundamental need for the future of deep phenotyping [[`PMID:32335224`](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7179504/)]. Existing work has largely focused on using ontologies to improve phenotyping in specific diseases (i.e. infectious [`PMID:31160594`](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6546783/) and rare diseases [`PMID:31231902`](https://pubmed.ncbi.nlm.nih.gov/31231902/)) and for the enhancement of specific biological and clinical domains (e.g. laboratory tests [`PMID:31119199`](https://pubmed.ncbi.nlm.nih.gov/31119199/) and diagnoses [`PMID:29295235`](https://pubmed.ncbi.nlm.nih.gov/29295235/)). Prior work has been largely limited to one-to-one mappings (e.g. mapping a single clinical term to a single ontology concept) and rarely includes external validation. Unfortunately, learning algorithms are not yet able to capture the complex clinical and biological semantics underlying these concepts and their relationships. Until a comprehensive, robust resource that includes mappings between multiple clinical domains and biomedical ontologies is created and validated, automatic generation of inference between patient-level clinical observations and biological knowledge will not be possible. 

**Objective:** To address these limitations, we have developed OMOP2OBO, the first health system-wide integration and alignment between OMOP standardized clinical terminologies and eight OBO biomedical ontologies spanning diseases, phenotypes, anatomical entities, cell types, organisms, chemicals, metabolites, hormones, vaccines, and proteins. To verify that the mappings are both clinically and biologically meaningful, we have performed extensive validation with assistance from multiple domain experts spanning molecular biology, clinical pharmacology, pediatric and adult medicine, and biomedical ontology curation. Here, we present preliminary validation results examining the coverage of the mappings in two institutions’s EHR data.   

<br>

## ⚙ Releases ⚙   
### Current Release
- **[`v1.0.0`](https://github.com/callahantiff/OMOP2OBO/wiki/V1.0)**  

<br>

***  
## 📝📊 Publications and Presentations
- We submitted a [podium abstract]((https://docs.google.com/document/d/1T6NB5Z5l_rkLRS8RfMpMfS5EGkFu4m2tRa3pIaLQwcA/edit)) to the 2021 [Virtual Joint Summits of the American Medical Informatics Association](https://www.amia.org/summit2021)  
- We presented preliminary results from OMOP2OBO at the [2020 OHDSI Symposium](https://www.ohdsi.org/2020-global-symposium-showcase-23/)
- We presented the results of our [validation](https://github.com/callahantiff/BioLater/blob/master/resources/Presentations/UCDenver_AMC_LOINC2HPO%20Mapping.pdf) for mapping LOINC lab result to the Human Phenotype Ontology group.
- Vasilevsky N, Zhang A, Yates A et al. [LOINC2HPO: Curation of Phenotype Data from the Electronic Health Records using the Human Phenotype Ontology](https://f1000research.com/slides/8-383) [version 1; not peer reviewed]. F1000Research 2019, 8:383 (slides) (doi: 10.7490/f1000research.1116524.1)
- Vasilevsky N, Zhang A, Gourdine J et al. [LOINC2HPO: Curation of Phenotype Data from the Electronic Health Records using the Human Phenotype Ontology](https://f1000research.com/posters/8-382) [version 1; not peer reviewed]. F1000Research 2019, 8:382 (poster) (doi: 10.7490/f1000research.1116517.1)  
