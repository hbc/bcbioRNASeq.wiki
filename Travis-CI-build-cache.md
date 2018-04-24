Set `script: true` in `.travis.yml`.

Replace `DESCRIPTION` with this:

```
Package: bcbioRNASeq
Title: TRAVIS BIOCONDUCTOR CACHE
Description: TRAVIS BIOCONDUCTOR CACHE
Version: 0.0.9000
Depends:
    R (>= 3.4),
    SummarizedExperiment
Imports:
    BiocGenerics,
    GenomicFeatures,
    S4Vectors
```