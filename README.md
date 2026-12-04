# Personalised Reference Genomes for Cancer Genomics

**Zack Guo · BSc Cancer Biomedicine final-year project, 2026–27**  
UCL Cancer Institute · Supervised by Professor Nicholas McGranahan

Can we identify changes in a lung tumour more reliably if we use the patient's own genome as the reference? In this project, I will use sequencing data from the TRACERx study to investigate where a personalised reference improves on the standard human reference genome, GRCh38.

## Planned analyses

1. **Build a reference for each patient.** I will use long-read whole-genome sequencing of matched normal samples to assemble the two inherited haplotypes and assess the quality of each assembly.
2. **Compare the same samples against both references.** I will examine how reference choice affects read alignment, the detection of somatic mutations and structural variants, and estimates of copy number and gene expression.
3. **Investigate disagreements.** Where the two analyses differ, I will compare the underlying read evidence and examine whether inherited sequence differences explain the discrepancy.

## Why the HLA region is of particular interest

Human leukocyte antigen (HLA) genes vary extensively between individuals, and several HLA genes share similar sequences. Both features can make it difficult to assign a read to the correct gene or allele. For example, if few tumour reads map to one HLA allele, has the tumour lost that allele, or did those reads align poorly? Representing both of the patient's HLA haplotypes may help distinguish these explanations. This matters because losing an HLA allele can help a tumour evade immune recognition.

## Looking ahead

Over the next five years, personalised references could become a routine part of cancer genome analysis if they consistently improve accuracy across patients and become practical to assemble at scale. One question I hope to answer is whether the benefits extend across the genome or concentrate in complex regions such as HLA.

**Project status:** Work began in December 2026. I will update this repository with analysis code and results as they become available for public release.
