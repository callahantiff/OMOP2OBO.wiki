***
***

## Purpose  

**Collaborators:** [Bill Baumgartner](https://www.linkedin.com/in/billbaumgartner), [Nicole Vasilevsky](https://nicolevasilevsky.github.io/)  

This page describes the validation work performed in order to demonstrate the logical consistency of the `OMOP2OBO` mappings. For additional information on how we creates semantic representations of the `OMOP2OBO` mappings see [this](https://github.com/callahantiff/OMOP2OBO/wiki/Semantic-Mapping-Representation) wiki page. The experiment described below was designed to assess the semantic representation of the mappings.  

### Table of Contents 
- [Experiments](#experiments) 
- [Results](#results)  

***

<br>

### Experiment   
***  

Experiments were designed to evaluate the logical consistency of each mapping with respect to its specific ontology. Although we have mapped multiple ontologies to each clinical domain (table shown below), this experiment aimed to evaluate the consistency of each of the mappings with respect to each contributing ontology.

**Clinical Domains and Ontologies**  

Clinical Domain | Ontologies  
:--: | :--:  
Conditions | HPO, MONDO    
Drug Ingredients | CHEBI, PRO, NCBITaxon, VO  
Measurements | HPO, UBERON, CL, CHEBI, NCBITaxon, PRO 

For each ontology, a new ontology class for all mappings involving 2 or more ontology concepts (since single concepts already existing within each ontology) will be created. Once all mappings for a given ontology are generated (using the patterns described in the [Semantic Mapping Representation](#semantic-mapping-representation) section), reasoners will be run and the output evaluated as described below.

**Reasoner(s):**   
- Planning on using `Hermit` first and if that does not work, then `ELK`  
- Run reasoner on each ontology before and adding new concepts  

**Reasoner Output and Statistics:**  
For each run, the following results will be recorded:  
- Whether or not the reasoner finished. If not, record the reasons why and how the issues were fixed.  
- The number of new inferences generated that include the mappings      


<br>

### Results    
_____


<br> 

***  
