# Nasir Nesirli

**Clinical Bioinformatician · AMR Genomics** 

*Wet lab reality, dry lab tools.*

I build clinical genomics pipelines that a laboratory can actually trust: from raw reads to benchmarked variant calls and clinical-style reports. Before bioinformatics I spent 10+ years in clinical laboratories, first as a clinical microbiologist, then managing labs across multiple regional sites, where I set up PCR and molecular units and built a quality management system.

> 🟢 **Open to roles in Ankara:** Bioinformatics Specialist · Application Specialist (NGS / clinical genomics / infectious disease). Remote collaborations welcome.

---

## What I can do for a lab

- **Build and validate NGS pipelines** against public truth sets (GIAB, SEQC2, GeT-RM), with documented benchmarks
- **Set up and support clinical genomics workflows**: QC, variant calling, annotation, interpretation-ready reports
- **Train lab teams** to understand their data, from the bench perspective
- **Bridge wet lab and dry lab**: I know how clinical samples are produced and where results go wrong

---

## Clinical human genomics

| Project | What it does | Benchmark |
|---|---|---|
| [germline-variants-smk](https://github.com/nesirli/germline-variants-smk) | Single-sample germline calling: SNVs/indels, CNVs and structural variants | — |
| [germline-trio-pedigree-smk](https://github.com/nesirli/germline-trio-pedigree-smk) | Rare-disease trio joint genotyping, relatedness QC, read-backed phasing, de novo / compound-het prioritisation | GIAB Ashkenazi trio |
| [pgx-cpic-smk](https://github.com/nesirli/pgx-cpic-smk) | Clinical pharmacogenomics from WGS: star alleles incl. CYP2D6 SVs, CPIC/DPWG drug recommendations | CDC GeT-RM |
| [hla-typing-smk](https://github.com/nesirli/hla-typing-smk) | High-resolution HLA class I/II typing from WGS/WES, two-typer concordance, CPIC risk-allele flagging | Typer concordance |

## Cancer genomics, transcriptomics & epigenomics

| Project | What it does | Benchmark |
|---|---|---|
| [somatic-variants-smk](https://github.com/nesirli/somatic-variants-smk) | Tumor-normal and tumor-only SNV/indel, CNV and SV calling, PoN filtering, TMB and MAF reporting | SEQC2 HCC1395 |
| [splice-rnaseq-smk](https://github.com/nesirli/splice-rnaseq-smk) | Clinical RNA-seq: gene fusions (Arriba, STAR-Fusion), aberrant splicing and expression outliers (FRASER, OUTRIDER) | — |
| [pathway-de-smk](https://github.com/nesirli/pathway-de-smk) | Bulk RNA-seq differential expression and pathway enrichment (STAR, Salmon, DESeq2, clusterProfiler) | MAQC / SEQC2 |
| [wgbs-meth-smk](https://github.com/nesirli/wgbs-meth-smk) | WGBS / EM-seq methylation: Bismark, M-bias QC, MethylDackel, DMRs with DSS and dmrseq | — |

## Microbial genomics & antimicrobial resistance

| Project | What it does |
|---|---|
| [amr-genomics-smk](https://github.com/nesirli/amr-genomics-smk) | Bacterial isolate WGS for clinical microbiology: species ID, assembly QC, MLST, AMR / virulence / plasmid profiling, recombination-aware outbreak SNP trees |
| [kleb-amr-ml](https://github.com/nesirli/kleb-amr-ml) | Predicting meropenem resistance in *Klebsiella pneumoniae*: DNA language models vs. gene-feature XGBoost, with lineage-aware evaluation |

## Machine learning & AI for health

| Project | What it does |
|---|---|
| [stroke-risk](https://github.com/nesirli/stroke-risk) | Stroke risk prediction with production ML engineering: scikit-learn, MLflow, FastAPI, Gradio, Docker |
| [metascholar](https://github.com/nesirli/metascholar) | RAG-based question answering over the metagenomics literature |

---

## How I build

- **Benchmarked:** pipelines are tested against public reference data, and the numbers are reported
- **Reproducible:** Snakemake workflows with containerised environments
- **Report-ready:** every number in a report comes from the pipeline
- **Safe data:** public or simulated data only, never patient data

**Stack:** Snakemake · Python · R · Docker · scikit-learn · MLflow · FastAPI

---

## Background

- 🎓 MSc Bioinformatics (thesis), University of Birmingham: interpretable ML for predicting multidrug resistance in *K. pneumoniae*
- 🧫 10+ years in clinical labs: microbiology, molecular diagnostics (PCR), lab management, QMS
- 🌍 English · Turkish · Azerbaijani

📫 [LinkedIn](https://www.linkedin.com/in/nasirnesirli) 🌍 [My Website](https://www.nasirnesirli.com)
