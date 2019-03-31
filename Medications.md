Medications (8,647 unique)
Mapped OMOP/RxNorm terms to ChEBI
Approach:
Exported each RxNorm ID and it’s corresponding ingredients from OMOP De-ID
Queried each RxNORM ingredient and pharmacological class label against the NCBO BioPortal API (08.30.18).
The pharmacological class labels were only queried if nothing was returned when querying the ingredients against the API. 
Additional manual mapping was performed to verify all unmapped concepts from the API queries. Manual mapping aimed to map concepts using the ingredients and pharmacological classes.
