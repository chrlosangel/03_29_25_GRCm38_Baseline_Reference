# GRCm38 Baseline Reference Generation
> Results can be replicated by running generate_reference_genomes/ see ning generate_reference_genomes/README.md to execute

Builds a personalized haplotype-aware reference genome for the GRCm38 parental (h2/baseline) sample. Takes paired-end WGS reads, calls variants against GRCm38, and produces a custom FASTA.

> BWA/STAR indices and lifted annotations are generated with generate_alleleseq2/generate_inputs for use as hap2 in downstream AlleleSeq2 analyses.

## Sample

- **Sample**: `parental_GRCm38_h2_baseline`
- **Condition**: baseline
- **Input**: `parental_GRCm38_h2_baseline_R1/R2.fastq.gz` (paired-end WGS)
- **Reference**: GRCm38 (*Mus musculus*)

## Pipeline Configuration

Main config: `03_29_25_GRCm38_Baseline_Reference.json`

- **Genome**: GRCm38
- **Sequencing type**: PE (paired-end)
- **Variant caller**: GATK HaplotypeCaller (min QUAL 30, ploidy 2)

## Pipeline Steps

All outputs are under `Generated_References/`:

| Step | Directory | Description |
|------|-----------|-------------|
| 01 | `01_BWA_alignments/` | BWA alignment of WGS reads to GRCm38 |
| 02 | `02_remove_duplicates/` | Picard duplicate removal |
| 03 | `03_mergedBAMS/` | Merged, deduplicated BAM (~44 GB) |
| 05 | `05_VC/` | GATK HaplotypeCaller raw variants (356,258 total) |
| 06 | `06_VC_HardFilter/` | Hard-filtered PASS variants; genotype-only VCF |
| 07 | `07_vcf2FASTA/` | Personalized haplotype FASTA + indices + annotations |
| — | `imputation_statistics/` | Variant counts and density per chromosome |

## Key Output Files

```
Generated_References/
├── 03_mergedBAMS/
│   └── *.bam                                        # merged WGS alignments (44 GB)
├── 05_VC/
│   └── *.vcf.gz + .tbi                              # raw variants
├── 06_VC_HardFilter/
│   ├── *.filtered.sorted.PASS.vcf.gz + .tbi         # hard-filtered PASS variants
│   └── *.filtered.sorted.PASS.gt.vcf.gz             # genotype-only VCF
├── 07_vcf2FASTA/
│   ├── *.fasta + BWA index (.bwt, .sa, .pac, ...)   # personalized genome FASTA (2.6 GB)
│   ├── chr_fasta/chr*.fasta                          # per-chromosome FASTAs
│   ├── STAR_idx_hap2/                               # STAR RNA-Seq index (25 GB)
│   └── annotation/
│       ├── diploid.gff                              # full diploid annotation (1.4 GB)
│       └── *.lifted.gff                            # GRCm39 → GRCm38 lifted annotation
└── imputation_statistics/
    ├── chr.variant.counts                           # variants per chromosome
    ├── chr.snps.perMb                               # SNP density
    └── chr.snp_indel_ratio.txt
```

## Variant Summary

| Category | Count |
|----------|-------|
| Total raw variants | 356,258 |
| SNPs | ~117,900 |
| Indels | ~125,700 |
| Highest variant chr | chr4 (24,918) |
| Lowest variant chr | chrY (854) |

## Usage in Downstream Analyses

The outputs of this pipeline are used as **hap2** references in AlleleSeq2 runs:
- `*.fasta` → `hap2.fasta`
- `STAR_idx_hap2/` Generated during run_alleleseq2.sh haplotype tracks
- `annotation/GRCm39_Mus_musculus_To_GRCm38_Mus_musculus_parental_GRCm38_h2_baseline.lifted` → `hap2.gff`
- `annotation/diploid.gff`
- `*.filtered.sorted.PASS.vcf.gz` → hetSNV generation
