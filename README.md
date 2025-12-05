![alt text](https://img.shields.io/badge/nextflow-%E2%89%A522.10.1-brightgreen.svg)


![alt text](https://img.shields.io/badge/container-docker-blue.svg)


![alt text](https://img.shields.io/badge/pipeline-RNA--Seq-purple)

📌 Overview

This repository contains a Nextflow DSL2 pipeline for RNA-Seq quantification and Quality Control. It demonstrates the ability to handle multiple samples simultaneously, process them in parallel using Docker containers, and aggregate the results into a single report.

The workflow implements a standard transcriptomics analysis path:

    Quality Control: Using FastQC.

    Alignmet: Hisat2, samtools for BAM

    Report Aggregation: Using MultiQC to collect outputs from all samples into a final dashboard.

    Context: This project serves as a proof-of-concept for building modular Nextflow pipelines involving channel manipulation (operators) and report consolidation.
