***
***

# Purpose  
This page describes the work performed in order to demonstrate the accuracy of the `OMOP2OBO` mappings. This work was specifically designed to verify the accuracy of `manually` constructed mappings (i.e. mappings that were not created from automatic alignment of existing database cross-references or exact string mappings). A subset of the most difficult `manual` and `manual constructor` mappings were randomly selected and verified by members of the clinical team shown below. Additional information about this task is provided below.

## Clinical Domains  
- [Conditions](#conditions)  
- [Drug Ingredients](#drug-ingredients)  
- [Laboratory Measurements](#laboratory-measurements)   
***
***

<br><br> 

***
## Conditions  
***

### Resources  

Timeline | Documentation | Ontologies  
:-- | :-- | :--  
`10/2018-11/2019` Perform Mapping<br>`04/2019-06/2019` Clinician verification | [Instructions for Experts](https://paper.dropbox.com/doc/PEDSnet-OMOP-Condition-Annotation-Verification--AaPe9f5gcWDRQGgLj1UP3L95Ag-XSgIZ3tUDYNo6vQ5cwqt5)<br>[Verification Spreadsheet]() | [Human Phenotype Ontology (HPO)](https://hpo.jax.org/)<br>[Disease Ontology (DOID)](http://disease-ontology.org/)<br>[Mondo Disease Ontology (MONDO)](https://mondo.monarchinitiative.org/)     

<a href="https://www.linkedin.com/in/jordanwyrwa/" rel="some text"><img width="225" align="right" src="https://user-images.githubusercontent.com/8030363/97812225-1bcdff80-1c3d-11eb-8e5c-b630fe0af0b8.png"></a>

### Verification Details   
**Domain Expert:** [`Jordan Wyrwa, DO`](https://www.linkedin.com/in/jordanwyrwa)    

This [form](https://paper.dropbox.com/doc/PEDSnet-OMOP-Condition-Annotation-Verification--AaPe9f5gcWDRQGgLj1UP3L95Ag-XSgIZ3tUDYNo6vQ5cwqt5) was used by our domain expert to verify a random subset (n=2,000) of the mappings between `OMOP` condition concepts and ontology terms from `HPO` and `DOID`.    
 
As described in the referenced document, the domain expert was asked to do the following when completing this task:   
- Verify the condition concept mappings to `DOID` and `HPO`      
- For incorrect mappings, search each condition concept in the ontology browser to find a better mapping    
- Discuss all incorrect mappings with project lead until an agreement was reached  

**Updates:** Since the verification was performed, all `DOID` concepts were replaced by `MONDO`. Exact match alignments between these ontologies were utilized to ensure accurate translation between ontologies. In addition to providing the exact mappings to `MONDO`, the spreadsheet (link above) also contains updated mappings (marked with `V1.0` in the header) to illustrate how the mappings have been updated as the algorithm evolves.  

#### Results  
A screenshot of the results spreadsheet (link provided in table at top of section) is provided below:  
- The number of needed iterations to reach agreement on the mappings varied with: 
  - 1,747 (87.35%) requiring no iterations  
  - 168 (8.40%) requiring 1 iteration  
  - 70 (3.50%) requiring 2 iterations  
  - 15 (0.75%) requiring 3 or more iterations  
- The majority of the mappings were perceived to be correct (64.10%; n=1,282) and 22.95% (n=459) were found to be incorrect. Just under 13% of the mappings required additional discussion of which, 56 (2.80%) were found to be incorrect   

<img width="1427" alt="Screen Shot 2020-11-01 at 13 02 04" src="https://user-images.githubusercontent.com/8030363/97813010-859cd800-1c42-11eb-81b5-06752197399e.png">

<br><br>  

***  
## Drug Ingredients  
_____

### Resources  

Timeline | Documentation | Ontologies  
:-- | :-- | :--  
`01/2019-10/2019` Perform Mapping<br>`02/2019-04/2019` Pharmacist verification | [Instructions for Experts](https://paper.dropbox.com/doc/PEDSnet-OMOP-Medication-Annotation-Verification--AaZ1p5D1bu8Yfc29uV9Kw4lYAg-zMHhOtnOYlUMY56H9YUZn)<br>[Verification Spreadsheet]() | [Chemical Entities of Biological Interest (ChEBI)](https://www.ebi.ac.uk/chebi/)<br>[Vaccine Ontology (VO)](http://www.violinet.org/vaccineontology/index.php)<br>[NCBI Organism Taxonomy (NCBITaxon)](https://github.com/obophenotype/ncbitaxon)<br>[Protein Ontology (PRO)](https://proconsortium.org/pro/pro.shtml)       

<a href="https://www.linkedin.com/in/jessica-sinclair-pharmd-mats-62163ba3/" rel="some text"><img width="245" align="right" src="https://user-images.githubusercontent.com/8030363/97813183-9dc12700-1c43-11eb-9c63-5a4278a8da28.png"></a>

### Verification Details   
**Domain Expert:** [`Jessica Sinclair, PharmD`](https://www.linkedin.com/in/jessica-sinclair-pharmd-mats-bc-adm-62163ba3)  

This [form](https://paper.dropbox.com/doc/PEDSnet-OMOP-Medication-Annotation-Verification--AaZ1p5D1bu8Yfc29uV9Kw4lYAg-zMHhOtnOYlUMY56H9YUZn) was used by our domain expert to verify a random subset (n=116) of the mappings between `OMOP` drug exposure ingredient concepts and ontology terms from `CHEBI`, `PRO`, `NCBItaxon`, and `VO`. 

As described in the referenced document, the domain expert was asked to do the following when completing this task:   
- Verify the `OMOP` drug exposure ingredient mappings to `CHEBI`, `PRO`, `NCBItaxon` and `VO`       
- For incorrect mappings, search each ingredient concept in the ontology browser to find a better mapping   
- Discuss all incorrect mappings with project lead until an agreement was reached  

**Updates:** Since the initial verification was performed, significant improvements have been made to the mapping algorithm and the way that drug mappings are conceptualized. The results of this work have been applied to update the verification spreadsheet, but the initial results remain intact.

### Results  
A screenshot of the results spreadsheet (link provided in table at top of section) is provided below:  
- The number of needed iterations to reach agreement on the mappings varied with:  
  - 67 (57.76%) requiring no iterations  
  - 48 (41.38%) requiring 1 iteration  
  - 1 (0.86%) requiring 3 iterations    
- The majority of the mappings were perceived to be correct (59.60%; n=66) and 15.52% (n=18) were found to be incorrect. Just under 30% of the mappings required additional discussion of which, 16 (50%) were found to be incorrect   

<img width="1530" alt="Screen Shot 2020-11-01 at 13 08 48" src="https://user-images.githubusercontent.com/8030363/97813148-6f434c00-1c43-11eb-85b6-6e92db221c40.png">

<br><br>  

***
## Laboratory Measurements   
____

### Resources  

Timeline | Documentation | Ontologies  
:-- | :-- | :--  
`01/2019-10/2019` Perform Mapping<br>`10/2018-01/2019` Survey<br>`01/2019-03/2019` LOINC2HPO Extension | [Instructions for Experts](https://paper.dropbox.com/doc/PEDSnet-OMOP-Laboratory-Test-Result-Annotation--Aab~u45IVvVUbTZcJOnHSdrrAg-C1Zmf691Txfzlz1h4rTrN)<br>[Survey](https://survey.az1.qualtrics.com/jfe/form/SV_cAZvVBV7LU0YVa5?Q_CHL=qr)<br>[Verification Spreadsheet]() | [Chemical Entities of Biological Interest (ChEBI)](https://www.ebi.ac.uk/chebi/)<br>[Human Phenotype Ontology (HPO)](https://hpo.jax.org/)<br>[NCBI Organism Taxonomy (NCBITaxon)](https://github.com/obophenotype/ncbitaxon)<br>[Protein Ontology (PRO)](https://proconsortium.org/pro/pro.shtml)<br>[Uber-Anatomy Ontology (UBERON)](http://uberon.github.io/about.html)<br>[Cell Ontology (CL)](https://github.com/obophenotype/cell-ontology)       

### Verification Details   
**Domain Experts** 

<img width="185" src="https://user-images.githubusercontent.com/8030363/71548105-b0553a80-2966-11ea-95c5-b062588af06a.png"> | <img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/93726772-0dd48b80-fb75-11ea-808c-bbc72975b86a.png"> | <img width="190" src="https://user-images.githubusercontent.com/8030363/93726787-217ff200-fb75-11ea-83c1-2fc7c0824491.png"> | <img width="160" src="https://user-images.githubusercontent.com/8030363/71548075-26a56d00-2966-11ea-8984-5008b9d69261.png"> | <img width="190" src="https://user-images.githubusercontent.com/8030363/93727048-9869ba80-fb76-11ea-9e4d-43e2112cad75.png">      
:--: | :--: | :--: | :--: | :--:      
[Tell Bennett, MD](https://github.com/tdbennett) ⚕️ | [James Feinstein, MD](https://www.linkedin.com/in/james-feinstein/) ⚕️ | [Blake Martin, MD](https://www.linkedin.com/in/blake-martin-b5025711/) ⚕️ | [Adrianne L. Stefanski, PhD](https://github.com/stefanskial) 🔬 | [Nicole Vasilevsky, PhD](https://www.linkedin.com/in/nicolevasilevsky/) 🖥️  
Survey | Survey | Survey | Survey | LOINC2HPO Extension  


#### SURVEY    
A subset of pediatric-specific laboratory test result mappings (n=270) were independently validated by five domain experts (i.e., three pediatric clinicians, a PhD-level molecular biologist, and a master’s-level epidemiologist). The study was approved by the Colorado Multiple Institutional Review Board (`15-0445`). To perform this validation, a Qualtrics survey (see QR code below) was designed so that each question featured a laboratory test description and set of reasonable HPO concepts.

<img align="left" width="100" src="https://paper-attachments.dropbox.com/s_5866B8A7F7B26C02941B02A52E71B062AF39F9FCD04BB4613A960948A8348CDB_1554084824558_Screen+Shot+2019-03-31+at+20.12.38.png">

After completing the survey, any laboratory test mapping that did not meet agreement by at least one clinician and both the biologist and epidemiologist were re-evaluated with one clinician until consensus was reached. These terms were additionally vetted on the [loinc2hpoAnnotation GitHub](https://github.com/TheJacksonLaboratory/loinc2hpoAnnotation/issues) tracker by the entire team of HPO biocurators.

<br>

#### LOINC2HPO EXTENSION AND ALIGNMENT   
This [form](https://paper.dropbox.com/doc/PEDSnet-OMOP-Laboratory-Test-Result-Annotation--Aab~u45IVvVUbTZcJOnHSdrrAg-C1Zmf691Txfzlz1h4rTrN) was used by our domain expert to verify a random subset of the mappings between 600 `OMOP` lab tests (1,800) lab test result concepts and ontology terms from `HPO`.

As described in the referenced document, the domain expert was asked to do the following when completing this task:   
- Verify the `OMOP` lab test result mappings to `HPO`          
- Discuss all incorrect mappings with project lead until an agreement was reached  

<br>

**Updates:** Since the initial verification was performed significant improvements have been made to the mapping algorithm and the way that lab test results are conceptualized. The results of this work have been applied to update the verification spreadsheet, but the initial results remain in tact. Additionally, since the verification was performed, all of the mappings have been extended to include the following additional ontologies: `UBERON`, `CHEBI`, `PRO`, `NCBItaxon`, and `CL` 

### Results  
#### SURVEY  
A screenshot of the survey results (link provided in table at top of section) is provided below:  
- Clinician reverification was performed for 58 terms where at least 2 clinicians did not agree      
- 2 out of 3 clinicians agreed on 230 result annotations (85.19%)  
- The biologist and epidemiologist agreed on 214 result annotations (79.26%)  
- The biologist or epidemiologist agreed with at least 1 clinician on 251 result annotations (92.96%)   

<img width="1387" alt="Screen Shot 2020-11-01 at 14 11 26" src="https://user-images.githubusercontent.com/8030363/97815755-a3bc0580-1c4d-11eb-97ce-22cb6204a4ba.png">

<br><br>

#### LOINC2HPO EXTENSION AND ALIGNMENT   
- There was a strong agreement found between 1,314 (73.00%) mappings when considering all labs  
- When removing the LOINC2HPO purposefully unannotated results, agreement rose to 97.33%  

<img width="1231" alt="Screen Shot 2020-11-01 at 14 13 21" src="https://user-images.githubusercontent.com/8030363/97815765-b0405e00-1c4d-11eb-9408-8d651a499560.png">

<br>

***  
