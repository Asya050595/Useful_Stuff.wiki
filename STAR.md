**Spliced Transcripts Alignment to a Reference (STAR)** is a fast RNA-seq read mapper, with s**upport for splice-junction and fusion read detection**. STAR is an aligner designed to specifically address many of the challenges of RNA-seq data mapping using a strategy to account for spliced alignments.

STAR aligns reads by finding the **Maximal Mappable Prefix (MMP)** hits between reads (or read pairs) and the genome, using a **Suffix Array index**. Different parts of a read can be mapped to different genomic positions, corresponding to splicing or RNA-fusions. The genome index includes known splice-junctions from annotated gene models, allowing for sensitive detection of spliced reads. **STAR performs local alignment**, automatically soft clipping ends of reads with high mismatches.

STAR is shown to have high accuracy and outperforms other aligners by more than a factor of 50 in mapping speed, but it is memory intensive. The algorithm achieves this highly efficient mapping by performing a two-step process:
    1. Seed searching
    2. Clustering, stitching, and scoring

**Seed searching**
For every read that STAR aligns, STAR will search for the longest sequence that exactly matches one or more locations on the reference genome. These longest matching sequences are called the Maximal Mappable Prefixes (MMPs).

![image](https://github.com/user-attachments/assets/bd590df3-0373-48a0-a453-8d11c062999f)

**The different parts of the read that are mapped separately are called ‘seeds’.** So the first MMP that is mapped to the genome is called seed1.

STAR will then search again for only the unmapped portion of the read to find the next longest sequence that exactly matches the reference genome, or the next MMP, which will be seed2.

![image](https://github.com/user-attachments/assets/d8c0ce11-adfc-4c83-b416-92eda1bd427f)

STAR uses an uncompressed suffix array (SA) to efficiently search for the MMPs, this allows for quick searching against even the largest reference genomes. **If STAR does not find an exact matching sequence for each part of the read due to mismatches or indels, the previous MMPs will be extended.**

![image](https://github.com/user-attachments/assets/e67fed43-e63b-4942-af47-da2cc20b5fd8)

If extension does not give a good alignment, then the poor quality or adapter sequence (or other contaminating sequence) will be soft clipped.

![image](https://github.com/user-attachments/assets/90476a22-a554-416f-a88e-c565faded0d3)

**Clustering, stitching, and scoring**
The separate seeds are stitched together to create a complete read by first clustering the seeds together based on proximity to a set of ‘anchor’ seeds, or seeds that are not multi-mapping.

Then the seeds are stitched together based on the best alignment for the read (scoring based on mismatches, indels, gaps, etc.).

![image](https://github.com/user-attachments/assets/75c6cbf4-477d-4898-bea0-f7d241c50089)

Literature:
1) https://hbctraining.github.io/Intro-to-rnaseq-hpc-O2/lessons/03_alignment.html
2)https://support.illumina.com/help/BS_App_RNASeq_Alignment_OLH_1000000006112/Content/Source/Informatics/STAR_RNAseq.htm#:~:text=STAR%20performs%20local%20alignment%2C%20automatically,reads%20than%20other%20aligner%20methods.