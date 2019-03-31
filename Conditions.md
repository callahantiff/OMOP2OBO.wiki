Conditions (n=29,129 unique)
Mapped OMOP/SNOMED-CT terms to the Human Phenotype Ontology and the Human Disease Ontology
Approach:
Exported each SNOMED-CT ID and it’s most senior ancestors from OMOP DeID
Map all terms to DOID/HPO except: things not caused by disease
Create new classes for unions, intersections, and complements
Automated Mappings:
Mapped all SNOMED-CT IDs to UMLS CUIs and then mapped all UMLS CUIs to UMLS Semantic Types -- used UMLS MRCONSO file and Python UMLS API (October)
Extracted ontology DbXRefs for SNOMED-CT and UMLS terms and ancestors
Used BOW+TF-IDF with cosine similarity to identify potential matches using:
SNOMED-CT: label
HPO/DOID: combined label, definitions and oboInOwl:hasExactSynonym, oboInOwl:hasBroadSynonym, oboInOwl:hasNarrowSynonym, and oboInOwl:hasRelatedSynonym
Manually mapped all terms not mapped at term or ancestor level by automatic methods
