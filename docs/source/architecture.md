# Pipeline architecture

Every sample follows the branch for its input type (`illumina`, `ont`, `fasta`, or `vcf`), then joins
the shared annotation, Nextclade typing, reporting, and FHIR steps. De novo assembly (Illumina),
clinical metadata, linking, and server upload run only when enabled by their parameters.

```mermaid
flowchart TD
    IN[/"Samplesheet or input folders"/]
    IN --> ILLQC["Illumina Read QC<br/>FastQC · fastp · Hostile"]
    IN --> ONTQC["ONT Read QC<br/>NanoPlot · chopper · Hostile"]
    ILLQC --> ILLCON["Illumina Consensus<br/>Bowtie2 · iVar trim · mosdepth · bcftools/iVar"]
    ONTQC --> ONTCON["ONT Consensus<br/>minimap2 · ampliconclip · mosdepth · Medaka"]
    IN --> FA["FASTA<br/>Prepare consensus"]
    IN --> VCF["VCF<br/>bcftools norm"]
    ILLCON & ONTCON & VCF --> ANN["snpEff annotation"]
    ILLCON & ONTCON & FA --> LIN["Nextclade & WHO tier<br/>QC completeness gate"]
    VCF --> LIN
    ILLQC -. "--skip_assembly false" .-> ASM["De novo assembly<br/>Cutadapt · MEGAHIT · BLAST · ABACAS · QUAST"]
    ANN & LIN --> REP["Sample report"]
    ANN & LIN --> GEN["FHIR genomic bundle<br/>(no patient data)"]
    META[/"Clinical metadata<br/>(optional)"/] --> CLIN["FHIR clinical resources"]
    GEN & CLIN --> LINK["Linked transaction bundle"]
    GEN & LINK --> VAL["FHIR validation<br/>IG 3.0.0"]
    VAL --> UP["Upload<br/>(optional)"]
```
