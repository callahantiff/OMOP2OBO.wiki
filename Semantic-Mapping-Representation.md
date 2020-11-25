***
***

## Purpose  

**Collaborators:** [Bill Baumgartner](https://www.linkedin.com/in/billbaumgartner), [Nicole Vasilevsky](https://nicolevasilevsky.github.io/)  

This page describes how semantically rich representations of the mappings were created utilizing the Resource Description Framework (RDF). This may initially seem like an easy task, but several steps, guided by domain experts, were needed in order to ensure that the resulting representations were both accurate and clinically meaningful.

### Table of Contents 
- [Semantic Mapping Representation](#semantic-mapping-representation) 
- [Multi-Ontology Mapping Definitions](#multi-ontology-mapping-definitions)  

***

<br>  

### Semantic Mapping Representation  
_____

The most important task is to develop semantic definitions for the `OMOP2OBO` mappings. In order to do this, logical definitions or representations of each of the mappings needed to be created. This required creating templates to represent the primary design patterns utilized by the mappings. Each of the patterns is built around the use of different combinations of the [Web Ontology Language (OWL) constructors](https://www.w3.org/TR/owl-guide/) `owl:intersectionOf`, `owl:unionOf`, `owl:complementOf`. Examples of how each of these constructors (and combinations of them) are shown below.

**Relevant GitHub Issues:**  **[`issue #34`](https://github.com/callahantiff/OMOP2OBO/issues/34)**  

**Data Needed to Create Semantic Mappings:** [`omop2obo_class_relations.txt`](https://zenodo.org/api/files/dfadd304-1055-4668-a7ab-ee42c57e5e73/omop2obo_class_relations.txt)    

#### OWL Constructors used to Construct Classes  
**`owl:complementOf`**     
**Class_Name:** 'Skin appearance normal (`OMOP_4021360`)'    
**Class Expression Syntax:** `not('Abnormality of the skin')`  

**New Triples:**  

```
omop2obo: <https://github.com/callahantiff/omop2obo/obo/ext/>
oboInOwl: <http://www.geneontology.org/formats/oboInOwl>
owl: <http://www.w3.org/2002/07/owl>
rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns>
rdfs: <http://www.w3.org/2000/01/rdf-schema>

omop2obo:OMOP_4021360 oboInOwl:hasOBONamespace OMOP2OBO
omop2obo:OMOP_4021360 oboInOwl:id OMOP:4021360  
omop2obo:OMOP_4021360, rdf:type, owl:Class
omop2obo:OMOP_4021360, rdfs:label, 'Skin appearance normal'

omop2obo:OMOP_4021360, owl:equivalentClass, ec1
ec1, rdf:type, owl:Class
ec1, owl:complementOf, obo:HP_0000951
```

<br>  

**`owl:unionOf`**  
**Class_Name:** 'Longitudinal deficiency of tibia AND/OR fibula (`OMOP_434473`)'    
**Class Expression Syntax:** ```('Abnormality of fibula morphology' or 'Abnormality of tibia morphology')```  

**New Triples:**  

```
omop2obo: <https://github.com/callahantiff/omop2obo/obo/ext/>
oboInOwl: <http://www.geneontology.org/formats/oboInOwl>
owl: <http://www.w3.org/2002/07/owl>
rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns>
rdfs: <http://www.w3.org/2000/01/rdf-schema>

omop2obo:OMOP_434473 oboInOwl:hasOBONamespace OMOP2OBO
omop2obo:OMOP_434473 oboInOwl:id OMOP:434473  
omop2obo:OMOP_434473, rdfs:label, "Longitudinal deficiency of tibia AND/OR fibula"
omop2obo:OMOP_434473, rdf:type, owl:Class
omop2obo:OMOP_434473, owl:equivalentClass, ec1
 
ec1, rdf:type, owl:Class
ec1, owl:unionOf _ec1_union1
ec1_union1, rdf:first, obo:HP_0002991
ec1_union1 rdf:type rdf:list
 
ec1_union1, rdf:rest,  ec1_union2
ec1_union2 , rdf:first, obo:HP_0002992
ec1_union2, rdf:rest, rdf:nil
```
<br>  

**`owl:intersectionOf`**  
**Class_Name:** 'Abnormal cervical smear (`OMOP_434165`)'  
**Class Expression Syntax:**  ```('Abnormal cell morphology' and 'Abnormality of the uterine cervix')```  

**New Triples:**  

```
omop2obo: <https://github.com/callahantiff/omop2obo/obo/ext/>
oboInOwl: <http://www.geneontology.org/formats/oboInOwl>
owl: <http://www.w3.org/2002/07/owl>
rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns>
rdfs: <http://www.w3.org/2000/01/rdf-schema>

omop2obo:OMOP_434165 oboInOwl:hasOBONamespace OMOP2OBO
omop2obo:OMOP_434165 oboInOwl:id OMOP:434165
omop2obo:OMOP_434165, rdfs:label, "Abnormal cervical smear"
omop2obo:OMOP_434165, rdf:type, owl:Class
omop2obo:OMOP_434165, owl:equivalentClass, ec1
 
ec1, rdf:type, owl:Class
ec1, owl:intersectionOf, ec_intersection1
ec_intersection1,  rdf:first, obo: HP_0012888
ec_intersection1, rdf:rest,  ec_intersection2
 
ec_intersection1,  rdf:first, obo:HP_0025461
ec_intersection2, rdf:rest, rdf:nil
```
<br>  

**`owl:intersectionOf` + `owl:unionOf`**  
**Class_Name:** 'Joint effusion of ankle AND/OR foot (`OMOP_77072`)'  
**Class Expression Syntax:**  
```
('Joint swelling' and 'Abnormality of the ankles')
or
('Joint swelling' and 'Abnormality of the foot')
``` 

**New Triples:**   

```
omop2obo: <https://github.com/callahantiff/omop2obo/obo/ext/>
oboInOwl: <http://www.geneontology.org/formats/oboInOwl>
owl: <http://www.w3.org/2002/07/owl>
rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns>
rdfs: <http://www.w3.org/2000/01/rdf-schema>

omop2obo:OMOP_77072 oboInOwl:hasOBONamespace OMOP2OBO
omop2obo:OMOP_77072 oboInOwl:id OMOP:77072
omop2obo:OMOP_77072,rdfs:label, "Joint effusion of ankle AND/OR foot"
omop2obo:OMOP_77072, rdf:type, owl:Class,
omop2obo:OMOP_77072, owl:equivalentClass, ec1
 
ec1, rdf:type, owl:Class
ec1, owl:unionOf, ec_union1
ec_union1, rdf:type, rdf:List
 
ec_union1, rdf:first, ec_union_member_1
ec_union_member_1, rdf:type, owl:Class
ec_union_member_1, owl:intersectionOf, ec_intersection1
ec_intersection1, rdf:type, rdf:List
 
ec_intersection1, rdf:first, obo:HP_0001386
ec_intersection1, rdf:rest, ec_intersection1b
ec_intersection1b, rdf:type, rdf:List
ec_intersection1b, rdf:first,  obo:HP_0001760
ec_intersection1b, rdf:rest, rdf:nil
 
ec_union1, rdf:rest, ec_union_2
ec_union_2, rdf:type, rdf:List
ec_union_2, rdf:rest, rdf:nil
 
ec_union_2, rdf:first, ec_union_member_2
ec_union_member_2, rdf:type, owl:Class
ec_union_member_2, owl:intersectionOf, ec_intersection2
ec_intersection2, rdf:type, rdf:List
 
ec_intersection2, rdf:first, obo:HP_0001386
ec_intersection2, rdf:rest, ec_intersection2b
ec_intersection2b, rdf:type, rdf:List
ec_intersection2b, rdf:first, obo:HP_0003028
ec_intersection2b, rdf:rest, rdf:nil
```
<br>  

**`owl:intersectionOf` + `owl:complementOf`**  
**Class_Name:** 'Non-diabetic disorder of endocrine pancreas (`OMOP_4120313`)'  
**Class Expression Syntax:** ```'Abnormality of the pancreas' and not('has phenotype' some 'Diabetes mellitus')```  
 
**New Triples:**  

```
omop2obo: <https://github.com/callahantiff/omop2obo/obo/ext/>
oboInOwl: <http://www.geneontology.org/formats/oboInOwl>
owl: <http://www.w3.org/2002/07/owl>
rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns>
rdfs: <http://www.w3.org/2000/01/rdf-schema>

omop2obo:OMOP_4120313 oboInOwl:hasOBONamespace OMOP2OBO
omop2obo:OMOP_4120313 oboInOwl:id OMOP:4120313
omop2obo:OMOP_4120313, rdfs:label, "Non-diabetic disorder of endocrine pancreas"
omop2obo:OMOP_4120313, rdf:type, owl:Class
omop2obo:OMOP_4120313, owl:equivalentClass, ec1
 
ec1, owl:someValuesFrom, ec1_intersection1
ec1_intersection1, rdf:type, owl:Class
ec1_intersection1, owl:intersectionOf,  ec1_intersection_member1
ec1_intersection_member1 , rdf:first, obo:HP_0001732
ec1_intersection_member1 , rdf:type, rdf:List
 
ec1_intersection_member1 , rdf:rest, ec1_intersection_member2
ec1_intersection_member2, rdf:first,  ec1_complement
ec1_intersection_member2, rdf:rest, rdf:nil
ec1_intersection_member2 , rdf:type, rdf:List
ec1_complement, owl:complementOf, obo:HP_0000819
```
<br>  

**`owl:intersectionOf` + `owl:unionOf` + `owl:complementOf`**  
**Class_Name:** 'Periostitis without osteomyelitis, of the pelvic region and/or thigh (`OMOP_435352`)'   
**Class Expression Syntax:**  

```
((Periostitis and 'Abnormality of femur morphology')
    and not(Osteomyelitis and 'Abnormality of femur morphology'))
or
((Periostitis and 'Abnormality of pelvic girdle bone morphology')
    and not(Osteomyelitis and 'Abnormality of pelvic girdle bone morphology'))
 ```

**New Triples:**  

```
omop2obo: <https://github.com/callahantiff/omop2obo/obo/ext/>
oboInOwl: <http://www.geneontology.org/formats/oboInOwl>
owl: <http://www.w3.org/2002/07/owl>
rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns>
rdfs: <http://www.w3.org/2000/01/rdf-schema>

_:pelvic rdf:label "Periostitis without osteomyelitis, of the pelvic region"
_:pelvic rdf:type owl:Class
_:pelvic owl:equivalentClass _:ecp
_:ecp owl:intersectionOf _:ecp1
_:ecp1 rdf:type rdf:List
_:ecp1 rdf:first obo:HP_0002644 # abnormality of pelvic region
_:ecp1 rdf:rest _:ecp2
_:ecp2 rdf:type rdf:List
_:ecp2 rdf:first HP_0040165 # periostitis
_:ecp2 rdf:rest _:ecp3
_:ecp3 rdf:type rdf:List
_:ecp3 rdf:first _:ecp4
_:ecp4 rdf:type owl:Class
_:ecp4 owl:complementOf obo:HP_0002754 # osteomyelitis
_:ecp3 rdf:rest rdf:nil
 
_:thigh rdf:label "Periostitis without osteomyelitis, of the thigh"
_:thigh rdf:type owl:Class
_:thigh owl:equivalentClass _:ect
_:ect owl:intersectionOf _:ect1
_:ect1 rdf:type rdf:List
_:ect1 rdf:first obo:HP_0002823 # abnormality of femur morphology
_:ect1 rdf:rest _:ect2
_:ect2 rdf:type rdf:List
_:ect2 rdf:first HP_0040165 # periostitis
_:ect2 rdf:rest _:ect3
_:ect3 rdf:type rdf:List
_:ect3 rdf:first _:ect4
_:ect4 rdf:type owl:Class
_:ect4 owl:complementOf obo:HP_0002754 # osteomyelitis
_:ect3 rdf:rest rdf:nil
 
omop2obo:OMOP_435352 oboInOwl:hasOBONamespace OMOP2OBO
omop2obo:OMOP_435352 oboInOwl:id OMOP:435352
omop2obo:OMOP_435352, rdfs:label, "Periostitis without osteomyelitis, of the pelvic region and/or thigh"
omop2obo:OMOP_435352, rdf:type, owl:Class
omop2obo:OMOP_435352, owl:equivalentClass, ec1
 
ec1 rdf:type owl:Class
ec1, owl:unionOf, ec2
ec2 rdf:type rdf:List
ec2, rdf:first, _:pelvic
ec2 rdf:rest ec3
ec3 rdf:type rdf:List
ec3 rdf:first _:thigh
ec3 rdf:rest rdf:nil
```

<br>  

***  
### Multi-Ontology Mapping Definitions  
***  

Once the experiments described above are complete, a more complex representation spanning all ontologies for a given mapping, rather than creating ontology-specific mappings, was created. Mappings that span multiple ontologies requires additional content not currently included in each mapping and consists of new patterns that are specific to each clinical domain. Details are provided below for each clinical domain. Additional detail is included below, which describes the steps taken to add mapping categories and evidence.  

#### Conditions
_______  

*Ontologies:* `HPO`, `MONDO`  

*Assumptions*  
- All classes created in `OMOP2OBO` namespace using the original `OMOP` concept identifier  
- All mappings for `Concepts Used in Practice` (annotated with a mapping category other than `Unmapped`) that have at least 1 `HPO` or `MONDO` concept   
- All `phenotypes` will be subclass of `phenotypic abnormality` ([`HP_0000118`](http://purl.obolibrary.org/obo/HP_0000118))    
- All `diseases` will be subclass of `disease or disorder` ([`MONDO_0000001`](http://purl.obolibrary.org/obo/MONDO_0000001))   
- Use `owl:equivalentClass` for all 1:1 mappings where the `HPO` and `MONDO` represent the same concept  
- Use `RO` relations for all mappings where the `HPO` and `MONDO` represent different diseases/phenotypes  

**Intra-Ontology Relations:**  
- `HPO` - [`phenotype of`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002201) - `MONDO`  
- `MONDO` - [`has phenotype`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002200) - `HPO` 

*Mapping Combinations*  
The following 3 mapping patterns exist for this clinical domain are shown in the figure below (click on image to enlarge in current tab):    

<a target="_blank" rel="noopener noreferror" href="https://user-images.githubusercontent.com/8030363/100019658-a4067700-2d9b-11eb-98d6-823912793599.png"> <img width="400" src="https://user-images.githubusercontent.com/8030363/100019658-a4067700-2d9b-11eb-98d6-823912793599.png"></a>    

<br><br> 

#### Drug Exposure Ingredients  
***  

**Ontologies:** `CHEBI`, `PRO`, `NCBITaxon`, `VO`  

*Assumptions*  
- All classes created in `OMOP2OBO` namespace using the original `OMOP` concept identifier  
- For all `Concepts Used in Clinical Practice` drugs and ingredients with at least 1 `CHEBI` annotation      
- Additional annotations will be added to connect each ingredient to its `RxNorm` drug   
- All new `OMOP2OBO`classes for drug ingredients will be subclass of `chemical entity` ([`CHEBI_24431`](http://purl.obolibrary.org/obo/CHEBI_24431))     

**Intra-Ontology Relations:**  
*Drugs and Ingredients*      
- DRUG - [`has component`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002180) - INGREDIENT  

*Ingredients*    
- `CHEBI` - [`has part`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/BFO_0000051) - `PRO`  
- `CHEBI` - [`has part`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/BFO_0000051) - `VO`  
- `CHEBI` - [`in taxon`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002162) - `NCBITaxon` 
- `PRO` - [`in taxon`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002162) - `NCBITaxon` 
- `VO` - [`in taxon`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002162) - `NCBITaxon`  

*Mapping Combinations*

The following 13 mapping patterns exist for this clinical domain are shown in the figure below (click on image to enlarge in current tab):  

<a target="_blank" rel="noopener noreferror" href="https://user-images.githubusercontent.com/8030363/100247695-d7f6af00-2ef7-11eb-8abc-7834b1298aaf.png"> <img src="https://user-images.githubusercontent.com/8030363/100247695-d7f6af00-2ef7-11eb-8abc-7834b1298aaf.png"></a>  

*Class Construction Heuristics*   
- Assigning `NCBITaxon` from spreadsheet:  
  - If `PRO` and `VO` don't have a taxon assignment → `NCBITaxon` to both  
  - If only `PRO` and it doesn't have a taxon assignment → `NCBITaxon` to `PRO`    
  - If only `VO` and it doesn't have a taxon assignment  → `NCBITaxon` to `VO` 
  - If `CHEBI` → `NCBITaxon` to `CHEBI`   

<br><br> 

#### Measurements  
***  

*Ontologies* `HPO`, `CHEBI`, `UBERON`, `NCBITaxon`, `CL`, `PRO`  

*Assumptions*  
- All classes created in `OMOP2OBO` namespace using the original `OMOP` concept identifier   
- For all lab test results (annotated with a mapping category other than `Unmapped`) with at least 1 `HPO` annotation and at least 1 `UBERON` annotation           
- Since mappings are to lab test results, but we know what LOINC code each test is mapped to, additional annotations will be added to connect each lab test result to its `LOINC` `measurement_concept_id`. TO do this, each original `OMOP` concept id with be appended with the result type (i.e. `_NORMAL`, `_LOW`, `_HIGH` or `_NEGATIVE`, `_POSITIVE`)  
- All new `OMOP2OBO` classes for measurements will be subclass of `phenotypic abnormality` ([`HP_0000118`](http://purl.obolibrary.org/obo/HP_0000118))   

**Intra-Ontology Relations:**  
*Lab Test and Results*    
- LAB TEST - [`has output`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002234) - LAB TEST RESULT    

*Lab Test Results*    
- `HPO` - [`has part that occurs in`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002479) - `UBERON`  
- `HPO` - [`has part`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/BFO_0000051) - `CL`  
- `HPO` - [`has part`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/BFO_0000051) - `PRO`  
- `HPO` - [`has part`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/BFO_0000051) - `CHEBI`  
- `UBERON` - [`in taxon`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002162) - `NCBITaxon` 
- `CL` - [`in taxon`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002162) - `NCBITaxon` 
- `PRO` - [`in taxon`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002162) - `NCBITaxon` 
- `CHEBI` - [`in taxon`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002162) - `NCBITaxon`  

*Mapping Combinations*  
The following 20 mapping patterns exist for this clinical domain are shown in the figure below (click on image to enlarge in current tab). Note that a dashed line is used to show multiple patterns that exist, but not for every case. There are two special cases of the patterns shown below: (1) `IgE` antibody tests and (2) `IgA`, `IgD`, `IgG`, and `IgM` (i.e. Antibody, but not `IgE`). These specific patterns are also demonstrated below.

<a target="_blank" rel="noopener noreferror" href="https://user-images.githubusercontent.com/8030363/100276003-1606c980-2f1e-11eb-8a0b-8a2452d242c9.png"> <img width="2000" src="https://user-images.githubusercontent.com/8030363/100276003-1606c980-2f1e-11eb-8a0b-8a2452d242c9.png"></a>  

*Class Construction Heuristics*  
- Assigning `NCBITaxon` from spreadsheet:  
  - If only `PRO` and it doesn't have a taxon assignment → `NCBITaxon` to `PRO`   
  - If `CHEBI` → `NCBITaxon` to `CHEBI` 
  - All `UBERON` → `NCBITaxon_9606`    
  - All `CL` → `NCBITaxon_9606`     

<br><br>

#### OMOP2OBO Class Mapping Categories and Evidence    
***  

For the first initial release, mapping categories and evidence are represented as class annotations, similar to how synonyms and dbxrefs are annotated to ontology classes. Each annotation includes metadata for the original OMOP concepts, original OBO concepts, OMOP Common Data Model (CDM) version used, ontologies version date, and url for current `OMOP2OBO` release. Examples for each major type of evidence are shown below.

*Mapping Categories*    
Mapping categories added as class annotation.

*Mapping Evidence*    
Evidence can come in the following forms:
- OBO DbXRef to OMOP Source Code
  - OBO_DbXRef-OMOP_CONCEPT_SOURCE_CODE:xxxxxxx   
  - OBO_DbXRef-OMOP_ANCESTOR_SOURCE_CODE:xxxxxxx   

- OBO Label to OMOP Synonym or Label  
  - OBO_LABEL-OMOP_CONCEPT_LABEL:xxxxxxx   
  - OBO_LABEL-OMOP_ANCETSOR_LABEL:xxxxxxx   
  - OBO_LABEL-OMOP_CONCEPT_SYNONYM:xxxxxxx   
  - OBO_LABEL-OMOP_ANCETSOR_SYNONYM:xxxxxxx   

- OBO Synonym to OMOP Synonym or Label  
  - OBO_hasSynonymType-OMOP_CONCEPT_LABEL:xxxxxxx   
  - OBO_hasSynonymType-OMOP_ANCETSOR_LABEL:xxxxxxx   
  - OBO_hasSynonymType-OMOP_CONCEPT_SYNONYM:xxxxxxx   
  - OBO_hasSynonymType-OMOP_ANCETSOR_SYNONYM:xxxxxxx   

- Concept Similarity Score → CONCEPT_SIMILARITY:OBO_URI_x.x

*REPRESENTATION*

*DbXRef Example 1:* `OBO_DbXRef-OMOP_CONCEPT_SOURCE_CODE:ABC_1234567`  
Pattern for all `DbXref` evidence to an OMOP <u>concept</u>.

```
class_id SKOS:exactMatch ABC_1234567

BNode owl:annotatedSource class_id
BNode owl:annotatedProperty SKOS:exactMatch
BNode owl:annotatedTarget ABC_1234567

BNode oboInOwl:source "Mapping Category"

BNode oboInOwl:source OBO_xxxxxxx
BNode oboInOwl:source "OBO:version date"
BNode oboInOwl:source OMOP_xxxxxxx
BNode oboInOwl:source "OMOP: common data model v5.0"
BNode oboInOwl:source http://omop2obo/wikiv1
```

*DbXRef Example 2:* `OBO_DbXRef-OMOP_ANCESTOR_SOURCE_CODE:ABC_1234567`  
Pattern for all `DbXref` evidence that includes an OMOP <u>concept ancestor</u>.

```
class_id oboInOwl:hasDbXref ABC_1234567

BNode owl:annotatedSource class_id
BNode owl:annotatedProperty oboInOwl:hasDbXref
BNode owl:annotatedTarget ABC_1234567

BNode oboInOwl:source "Mapping Category"

BNode oboInOwl:source OBO_xxxxxxx
BNode oboInOwl:source "OBO:version date"
BNode oboInOwl:source OMOP_xxxxxxx
BNode oboInOwl:source "OMOP: common data model v5.0"
BNode oboInOwl:source http://omop2obo/wikiv1
```

*Label Example:* `OBO_LABEL-OMOP_CONCEPT_LABEL:xxxxxxx`    
All OBO-OMOP label matches (even those to concept ancestors) will utilize `SKOS:exactMatch` since this type of match only happens when the OBO and OMOP strings match exactly.

```
class_id SKOS:exactMatch OMOP_1234567

BNode owl:annotatedSource class_id
BNode owl:annotatedProperty SKOS:exactMatch
BNode oboInOwl:target OMOP_1234567

BNode oboInOwl:source "Mapping Category"

BNode oboInOwl:source OBO_xxxxxxx
BNode oboInOwl:source "OBO:version date"
BNode oboInOwl:source "LABEL STRING"
BNode oboInOwl:source "OMOP: common data model v5.0"
BNode oboInOwl:source http://omop2obo/wikiv1
```

*OBO Synonym Example:* `OBO_hasSynonymType-OMOP_CONCEPT_LABEL:xxxxxxx`    
This would be the pattern for all OBO Synonym matches. Note that this example uses a generic `oboInOwl:hasSynonymType` for this example, the actual axioms will use the specific types recorded from each matched ontology.

```
class_id oboInOwl:hasSynonymType "Synonym string"

BNode owl:annotatedSource class_id
BNode owl:annotatedProperty oboInOwl:hasSynonymType
BNode owl:annotatedTarget "Synonym string"

BNode oboInOwl:source "Mapping Category"

BNode oboInOwl:source OBO_xxxxxxx
BNode oboInOwl:source "OBO:version date"
BNode oboInOwl:source OMOP_xxxxxxx
BNode oboInOwl:source "OMOP: common data model v5.0"
BNode oboInOwl:source http://omop2obo/wikiv1
```

*Similarity Example:* `CONCEPT_SIMILARITY:OBO_URI_1.0`  
The pattern for all cosine similarity-generated evidence will use the `RO` property *is evidence with support from* ([`RO_0002614`](https://www.ebi.ac.uk/ols/ontologies/ro/properties?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FRO_0002614)) with the `NCIT` class *Cosine Distance Method* [`NCIT_C272662`](https://www.ebi.ac.uk/ols/ontologies/ncit/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FNCIT_C72662). In addition to extending the metadata sources to include the similarity score float value.

```
class_id obo:RO_0002614 NCIT_C27662

BNode owl:annotatedSource class_id
BNode owl:annotatedProperty RO_0002614
BNode owl:annotatedTarget NCIT_C27662

BNode oboInOwl:source "Cosine similarity score of x.x derived from applying a Bag-Of-Words TF-IDF vector space model to all available OMOP and OBO labels and synonyms"

BNode oboInOwl:source "Mapping Category"

BNode oboInOwl:source OBO_xxxxxxx
BNode oboInOwl:source "OBO:version date"
BNode oboInOwl:source OMOP_xxxxxxx
BNode oboInOwl:source "OMOP: common data model v5.0"
BNode oboInOwl:source http://omop2obo/wikiv1
```
