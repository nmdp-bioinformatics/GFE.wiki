Welcome to the GFE wiki!



## GFE Database


The GFE database has a new schema that more clearly centralizes the GFE node and makes the IMGT_HLA curation and IMGT_HLA database versioning as optional annotation of GFEs.

![schema](https://github.com/nmdp-bioinformatics/GFE/blob/master/images/GFE3.png)

### Nodes 
**GFE** - Each node represents a distinct GFE object.  For example, a GFE with gfe_name="HLA-Aw2-1-1-1-1-4-1-1-1-2-1-1-1-1-1-1-4" corresponds to a  full sequence and also 17 features (FIVE_PRIME_UTR, EXON (1-8), INTRON (1-7), THREE_PRIME_UTR)

**GEN_ALIGN** - Genomic alignment of the genomic sequence corresponding to the GFE (deprecated)

**NUC_ALIGN** - Nucleoside alignment of the CDS nucleotide sequence corresponding to the GFE (deprecated)

**PROT_ALIGN** - Protein alignment of the amino acid sequences (deprecated)

**IMGT_HLA** - The name in the IPD/IMGT-HLA database

**CDS** - CoDing sequence (deprecated)

**SEQUENCE** - The nucleotide sequence corresponding to the GFE

**FEATURE** - A feature is a tuple of: locus, term, rank and sequence.  locus is "anything in [HUGO](https://www.genenames.org/)", term is "anything in [http://www.sequenceontology.org/](sequence ontology)" 

**G** - Big G group

**lg** - Little g group with "g" character

**lgx** - Little g group without "g" (clinical use)

**2nd_FIELD** - first two fields of nomenclature (deprecated)



This query `MATCH (n:GFE)-[:HAS_FEATURE]-(f:FEATURE)  where n.name ='HLA-A*01:03:01:01' RETURN f.term, f.rank
order by f.term, f.rank` returns the corresponding features. 
![query result](https://github.com/nmdp-bioinformatics/GFE/blob/master/images/GFE4.png)


***

### Edges

**HAS_FEATURE** - links a GFE to a FEATURE

**2nd_FIELD** - links an IMGT_HLA node to a 2nd_FIELD node (deprecated)

**HAS_CDS** - links a sequence to its CoDing sequence (CDS) 

**HAS_SEQUENCE** - links a GFE to the full sequence 

**HAS_ALIGNMENT** - deprecated

**G**

**HAS_GFE**

**lg**

**lgx**


 