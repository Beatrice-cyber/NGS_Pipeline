
# NGS Data Processing Pipeline

A lightweight, reproducible pipeline for processing next-generation sequencing (NGS) FASTQ data and generating per-sample quality-control metrics.

This project was built to explore the engineering challenges involved in scientific sequencing workflows, with a focus on **data ingestion, reproducible processing, testing, and containerised execution** rather than developing new bioinformatics algorithms.

## Overview

Next-generation sequencing instruments generate large volumes of raw sequence reads, commonly stored in FASTQ files. Before downstream biological analysis, these files need to be processed and quality checked in a consistent and reproducible way.

This pipeline accepts one or more FASTQ files, validates and parses the sequencing reads, calculates basic quality metrics, and aggregates the results into structured CSV and JSON outputs suitable for downstream analysis.

```text
FASTQ files
     │
     ▼
Input validation
     │
     ▼
FASTQ parsing
     │
     ▼
Per-sample QC
     │
     ├── Number of reads
     ├── Mean read length
     ├── Mean Phred quality
     └── GC content
     │
     ▼
Pandas aggregation
     │
     ├── summary.csv
     └── summary.json
```

The application is containerised with Docker so that the same processing environment can be reproduced across different machines.

## Why I Built This

My previous work has primarily involved software engineering and machine learning with biomedical data. I built this project to gain practical experience with biological sequence data and understand how raw sequencing output can be transformed into reproducible, structured data for downstream scientific analysis.

The emphasis of the project is therefore on the **data-engineering layer of an NGS workflow**: understanding the input format, validating scientific data, building a repeatable processing pipeline, testing its behaviour, and packaging the environment reproducibly.

## FASTQ Data

FASTQ is a common format for storing raw sequencing reads. Each record contains four lines:

```text
@read_001
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGT
+
IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII
```

These represent:

1. a read identifier;
2. the nucleotide sequence;
3. a separator;
4. encoded quality scores for each nucleotide.

The quality characters can be converted into **Phred scores**, which estimate the probability that a base was called incorrectly during sequencing.

For standard Phred+33 encoding:

```text
Q = ASCII(character) - 33
```

Higher Phred scores indicate greater confidence in the sequenced base.

## Metrics

For each FASTQ sample, the pipeline calculates:

### Read count

The total number of sequencing reads contained in the sample.

### Mean read length

The average number of nucleotide bases per read.

### Mean Phred quality

The average base-quality score across the sequencing reads.

### GC content

The percentage of bases that are guanine (`G`) or cytosine (`C`):

```text
GC % = (G + C) / total bases × 100
```

These provide simple indicators of sequencing dataset characteristics and quality before downstream analysis.

## Project Structure

```text
ngs-data-pipeline/
│
├── data/
│   └── README.md
│
├── src/
│   ├── __init__.py
│   ├── fastq_parser.py
│   ├── metrics.py
│   └── pipeline.py
│
├── tests/
│   ├── test_fastq_parser.py
│   └── test_metrics.py
│
├── results/
│   └── .gitkeep
│
├── Dockerfile
├── requirements.txt
├── .gitignore
└── README.md
```

## Running the Pipeline

### Local execution

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the pipeline against a FASTQ file or input directory:

```bash
python -m src.pipeline --input data/ --output results/
```

The pipeline produces structured summaries such as:

```text
results/
├── summary.csv
└── summary.json
```

Example CSV output:

```text
sample,total_reads,mean_read_length,mean_quality,gc_percent
sample_01,10000,150.0,34.2,48.7
sample_02,10000,150.0,32.8,51.3
```

## Docker

The pipeline is containerised to provide a reproducible execution environment.

Build the image:

```bash
docker build -t ngs-data-pipeline .
```

Run the pipeline:

```bash
docker run --rm \
  -v "$(pwd)/data:/app/data" \
  -v "$(pwd)/results:/app/results" \
  ngs-data-pipeline
```

This separates the processing environment from the host machine and makes the workflow easier to reproduce.

## Testing

Tests cover core behaviour including:

* parsing valid FASTQ records;
* detecting malformed records;
* converting encoded quality values to Phred scores;
* calculating GC content;
* calculating aggregate read statistics.

Run the tests with:

```bash
pytest
```

## Example Data

The pipeline can be tested using small publicly available or subsampled FASTQ datasets.

Large sequencing datasets are not committed to this repository. Instructions for obtaining the example data used in the project are provided in `data/README.md` to keep the repository lightweight and make the data provenance explicit.

## Technologies

* **Python** — pipeline implementation
* **Pandas** — aggregation and structured outputs
* **pytest** — automated testing
* **Docker** — reproducible containerised execution
* **Git** — version control

## Limitations and Future Work

This project intentionally implements a small preprocessing and QC pipeline rather than a complete bioinformatics workflow.

Possible extensions include:

* integration with established QC tools such as FastQC;
* support for compressed FASTQ (`.fastq.gz`) files;
* read trimming and filtering;
* sequence alignment against a reference;
* workflow orchestration;
* automated cloud-based ingestion and processing;
* storage of processing metadata and pipeline run history.

A production NGS workflow would also use established, extensively validated bioinformatics libraries and tools for critical sequence-processing operations rather than relying on custom implementations.

## What I Learned

Building this project provided practical experience with the structure of NGS sequencing data and the engineering considerations involved in scientific data pipelines. In particular, it highlighted the importance of input validation, data provenance, reproducible environments, automated testing, and clearly structured outputs when computational workflows are used by scientific teams.

