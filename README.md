# Personalised Reference Genomes for Cancer Genomics

**Zack Guo · BSc Cancer Biomedicine final-year project, December 2026 – April 2027**  
UCL Cancer Institute · Supervised by Professor Nicholas McGranahan

To identify mutations acquired by a lung tumour, researchers compare DNA from the tumour with DNA from the same patient's normal tissue. They usually align sequencing reads from both samples to the standard human reference genome, GRCh38. In regions where the patient's inherited DNA differs substantially from GRCh38, reads may align to the wrong location or fail to align at all. This can hide genuine tumour mutations or lead to false mutation calls.

Using data from the TRACERx study, I will test whether a reference that represents both copies of each patient's inherited genome improves somatic mutation detection. I am particularly interested in the HLA region, where extensive variation between individuals and similarities between genes make read alignment especially difficult.

## How I will assess whether personalisation helps

For each patient, I plan to analyse the same matched tumour and normal samples against GRCh38 and a personalised diploid reference. I will compare results within patients, keeping the analysis settings comparable and documenting any changes needed for a diploid reference.

| Analysis | What I will compare | How I will assess the difference |
| --- | --- | --- |
| Read alignment | Coverage, ambiguous mappings and callable bases | Identify regions that gain or lose usable coverage and trace where the same reads map under each reference. |
| Somatic SNVs and indels | Shared calls, calls unique to either reference and variant allele fractions | Check discordant calls against independent evidence. Where a truth set exists, compare precision and recall within its validated regions. |
| Structural variants | Breakpoint locations, event types and supporting reads | Match equivalent events across references and check whether independent reads or calls support each rearrangement. |
| Copy number | Segment boundaries, gains, losses and allele-specific estimates | Compare calls with independent copy-number evidence where available, paying particular attention to apparent HLA allele loss. |
| RNA expression | Gene counts and allelic imbalance at matched loci | Check whether changes reflect reassignment of reads, differences in annotation or DNA copy number. |
| Cancer gene alterations | Which known cancer genes carry potentially functional alterations in each tumour | Trace changes in gene or consequence assignments to differences in variant calls, callable sequence or transcript annotation. |
| Mutation sharing across tumour regions | Mutations detected in all, some or only one sampled region | Recheck coverage and allele support in each region before interpreting a change in the sharing pattern. |
| Differential expression | Log fold changes, effect directions and gene rankings for the same biological contrast | Fit the same DESeq2 model to both count matrices and examine whether shifts in effect size track changes in read assignment. |
| Pathway enrichment | GO and KEGG gene set rankings, normalised enrichment scores and adjusted P values | Run GSEA on both rankings using the same gene universe. Compare leading-edge genes to identify what drives shifts in pathways such as antigen presentation. |

Multi-region comparisons require multiple tumour samples per patient. Differential expression and enrichment analyses depend on a suitable biological contrast and sufficient independent RNA-seq samples. These analyses show which biological conclusions depend on reference choice. Independent validation helps establish which interpretation is better supported.

I will report results separately for regions that can be compared directly and sequences that GRCh38 does not represent. Where independent validation is unavailable, I will report agreement and uncertainty. A higher call count alone cannot establish greater accuracy.

## Does reference choice change the biological conclusions?

I will examine whether the two analyses implicate the same cancer genes and pathways. For example, if an alteration in a known lung cancer gene appears under only one reference, I will trace the difference back to the variant call, local coverage and gene annotation.

If the RNA-seq data support a biological comparison with sufficient independent samples, I will repeat that comparison under each reference using the same samples, statistical model and set of comparable genes. I will compare gene-level effect sizes and run gene set enrichment analysis (GSEA) on both ranked gene lists. For pathways that shift in rank or direction, I will examine which genes drive the change, particularly in antigen presentation and other immune pathways. These comparisons measure how sensitive the conclusions are to reference choice. Establishing accuracy requires independent evidence.

If multi-region data are available, I will also ask whether changing the reference changes which mutations appear shared across tumour regions. For example, a mutation may appear confined to one region because another region had insufficient coverage at that site.

## Workflow and progress

The tools below are candidates. The final choices will depend on the sequencing platform, available datasets and existing workflows in the group.

| Step | Task and expected output | Techniques and candidate tools | Status |
| --- | --- | --- | --- |
| 1 | Define the primary comparison and review published approaches. | Literature review | In progress |
| 2 | Record available tumour regions, matched normal samples, sequencing platforms and validation data. | Sample inventory and coverage summaries | Planned |
| 3 | Assemble both germline haplotypes for each patient or review existing assemblies. | Long-read de novo assembly and phasing with hifiasm or Verkko | Planned |
| 4 | Assess assembly completeness, continuity and base accuracy. Flag unreliable regions. | Contig N50, k-mer completeness and QV with Merqury where applicable | Planned |
| 5 | Map coordinates between each haplotype and GRCh38. Record ambiguous and unmappable intervals. | Whole-genome alignment, minimap2, coordinate liftover, BEDTools | Planned |
| 6 | Align matched DNA reads to both references and assess haplotype ambiguity. | minimap2 for long reads or BWA-MEM2 for short reads, SAMtools, haplotype-specific k-mers | Planned |
| 7 | Compare alignment quality and callable sequence by patient and genomic region. | mosdepth, SAMtools, BEDTools | Planned |
| 8 | Call and match somatic SNVs and indels across references. | Paired variant calling with DeepSomatic or Mutect2 as appropriate, bcftools, allele-aware matching | Planned |
| 9 | Compare somatic rearrangements and inspect discordant breakpoints. | Long-read SV calling with nanomonsv where applicable, breakpoint and sequence comparison, IGV | Planned |
| 10 | Compare copy-number profiles and investigate allele-specific changes at HLA loci. | Tumour-to-normal depth ratios, B-allele frequencies, segmentation | Planned |
| 11 | Compare expression estimates using corresponding gene annotations if RNA-seq data are available. | Annotation transfer with Liftoff, splice-aware alignment with STAR for short reads, gene and allele counts | Planned |
| 12 | Validate discordant findings and summarise gains and losses across patients and genomic regions. | Independent evidence, paired comparisons and visualisation in Python and R | Planned |
| 13 | Compare affected cancer genes and, where possible, mutation sharing across tumour regions. | Variant consequence annotation (Ensembl VEP), cancer gene lists and regional coverage checks | Planned |
| 14 | Repeat the same differential expression analysis under each reference and compare effect sizes and gene rankings. | DESeq2 with a study design accounting for patient structure | Conditional on RNA-seq data and replication |
| 15 | Compare pathway enrichment and identify the genes driving differences. | GSEA with fgsea, GO and KEGG gene sets, normalised enrichment scores, adjusted P values and leading-edge genes | Conditional on step 14 |
| 16 | Document the final methods and share results cleared for public release. | Reproducible scripts, figures and analysis notes | Planned |

## Why the HLA region is of particular interest

Human leukocyte antigen (HLA) genes vary extensively between individuals, and several HLA genes share similar sequences. Both features can make it difficult to assign a read to the correct gene or allele. For example, if few tumour reads map to one HLA allele, has the tumour lost that allele, or did those reads align poorly? Representing both of the patient's HLA haplotypes may help distinguish these explanations. This matters because losing an HLA allele can help a tumour evade immune recognition.

## Looking ahead

Over the next five years, personalised references could become a routine part of cancer genome analysis if they consistently improve accuracy across patients and become practical to assemble at scale. One question I hope to answer is whether the benefits extend across the genome or concentrate in complex regions such as HLA.

**Project status:** Work began in December 2026. I will update this repository with analysis code and results as they become available for public release.
