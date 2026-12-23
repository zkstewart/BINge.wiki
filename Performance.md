# Performance

This page compares BINge around the time of its [publication](https://doi.org/10.1111/1755-0998.70137) to version 1.3.0, using the same data. It also explains how to repeat these evaluations.

- [Summary](#summary)
- [What was compared](#what-was-compared)
- [Annotated genes](#annotated-genes)
- [Read separability](#read-separability)
- [Orthologs](#orthologs)
- [The same sequences](#the-same-sequences)
- [Compact genomes](#compact-genomes)
- [Repeating these evaluations](#repeating-these-evaluations)

## Summary
- **Far fewer genes are left out.** BINge used to remove sequences that looked like fragments or chimeras, and genes could be lost entirely as a result. This affected 7 - 12% of genes in citrus, compared to 2 - 4% now.
- **Read separability is improved for most species.** Clusters are now a better match to the genes that reads can actually distinguish, which is the purpose of BINge.
- **Agreement with annotated genes is mixed.** Scores are better for some species and worse for others. This is partly since genes that used to be left out are now included, and partly since BINge now does more to separate or join genes based on their similarity than how they were annotated.
- **Fewer orthologs are grouped between distantly related species when using minimap2,** which is now the default aligner. You should consider using GMAP in this situation, see [Orthologs](#orthologs).

## What was compared
| | Before | Now |
|---|---|---|
| Version | 1.1.2 | 1.3.0 |
| Aligner | GMAP | minimap2 |
| Vote threshold | 0.66 | not needed |
| Identity | 0.98 for citrus, otherwise 0.85 | not needed |

- The publication doesn't state which version it used; 1.1.2 was the latest release around that time.
- For the vertebrates, 'before' is the result file that was made for the publication. This was given extra input (NCBI's coding sequences in addition to the annotations), so it isn't a perfect comparison.
- Annotations were not used to pre-seed genomes when running these versions of BINge.
- Better scores in the 'now' columns are in **bold**. Scores can differ to the publication's figures, as these were not necessarily made using the same settings or annotation versions.

The metrics are the Adjusted Rand Index (ARI) and Adjusted Mutual Information (AMI). A score of 1 is perfect, and 0 is no better than random. ARI is strongly affected by genes with many isoforms, so a single gene can noticeably alter it.

## Annotated genes
This asks whether the isoforms of each annotated gene are clustered together, and separately to those of other genes. Scores ignore any genes that are missing from the clustering result, so the percentage of these is also shown.

| Species | ARI before | ARI now | AMI before | AMI now | Genes missing before | Genes missing now |
|---|---|---|---|---|---|---|
| *Citrus maxima* | 0.951 | 0.949 | 0.952 | 0.945 | 11.6% | **1.7%** |
| *Citrus reticulata* | 0.965 | 0.955 | 0.960 | 0.945 | 8.8% | **2.4%** |
| *Citrus sinensis* | 0.982 | **0.986** | 0.979 | **0.981** | 6.6% | **2.5%** |
| Human (with other vertebrates) | 0.850 | **0.872** | 0.954 | **0.963** | 3.7% | **0.2%** |
| Mouse (with other vertebrates) | 0.986 | **0.992** | 0.986 | **0.992** | 4.6% | **0.0%** |
| Rat (with other vertebrates) | 0.984 | **0.991** | 0.986 | **0.992** | 5.3% | **0.0%** |
| Zebrafish (with other vertebrates) | 0.907 | **0.908** | 0.920 | **0.922** | 1.0% | **0.1%** |
| Human | 0.886 | 0.873 | 0.960 | **0.963** | 0.7% | **0.2%** |
| Zebrafish | 0.912 | 0.906 | 0.922 | 0.922 | 0.8% | **0.1%** |
| *Xenopus tropicalis* | 0.984 | 0.975 | 0.988 | 0.986 | 0.2% | **0.0%** |
| *Brassica rapa* | 0.898 | 0.885 | 0.963 | 0.960 | 0.4% | **0.0%** |
| *Arabidopsis thaliana* | 0.983 | **0.986** | 0.986 | **0.990** | 0.3% | **0.0%** |

Most genes which are missing now are chimeras i.e., they contain more than one gene. These are left out intentionally, see [Using BINge](https://github.com/zkstewart/BINge/wiki/Using-BINge#interpreting-results).

*Xenopus* scores are lower since BINge now separates the isoforms of some unusual genes (e.g., protocadherins) which have little sequence in common. *Brassica rapa* and human have near-identical genes which BINge clusters together; this is counted as an error here, but not below.

## Read separability
BINge is intended for differential gene expression analysis. Genes should be clustered separately if their expression can be measured in isolation, but if they are so similar that reads can't be uniquely mapped to one or the other, then they should be clustered together. An annotation doesn't tell us this, so the scores above will penalise BINge for doing what's intended.

Here, genes are treated as being the same if at least 75% of the possible 150 bp reads from one are identical to reads from the other.

| Species | ARI before | ARI now | AMI before | AMI now |
|---|---|---|---|---|
| *Citrus maxima* | 0.960 | 0.959 | 0.962 | 0.957 |
| *Citrus reticulata* | 0.966 | 0.962 | 0.962 | 0.956 |
| *Citrus sinensis* | 0.985 | **0.988** | 0.984 | **0.986** |
| Human (with other vertebrates) | 0.976 | **0.978** | 0.987 | **0.992** |
| Mouse (with other vertebrates) | 0.988 | **0.993** | 0.989 | **0.994** |
| Rat (with other vertebrates) | 0.984 | **0.992** | 0.987 | **0.992** |
| Zebrafish (with other vertebrates) | 0.944 | **0.945** | 0.969 | **0.973** |
| Human | 0.959 | **0.977** | 0.989 | **0.992** |
| Zebrafish | 0.943 | **0.944** | 0.969 | **0.973** |
| *Xenopus tropicalis* | 0.960 | 0.950 | 0.984 | 0.982 |
| *Brassica rapa* | 0.904 | **0.943** | 0.974 | **0.975** |
| *Arabidopsis thaliana* | 0.989 | **0.990** | 0.992 | **0.993** |

## Orthologs
This asks whether genes that NCBI considers to be orthologs are clustered together. For individual species, it treats copies of a gene (e.g., those on alternate scaffolds) as being the same.

| Species | ARI before | ARI now | AMI before | AMI now |
|---|---|---|---|---|
| Human | 0.972 | **0.974** | 0.986 | **0.991** |
| Mouse | 0.992 | **0.996** | 0.994 | **0.997** |
| Rat | 0.989 | **0.995** | 0.992 | **0.997** |
| Zebrafish | 0.910 | **0.914** | 0.932 | **0.938** |
| All four together | 0.858 | 0.845 | 0.911 | **0.913** |

Each species scores better, but ARI is lower for all four together. This is caused by human and rodent genes, where the percentage of orthologs that were clustered together changed from 67 - 70% to 60 - 61%. There was no change between mouse and rat (95%).

The reason is that minimap2 is less able to align sequences from distantly related species. GMAP was able to place 29% of mouse genes along the human genome compared to 23% with minimap2, when tested with 3,000 genes. If you are comparing species as different as these, use `--aligner gmap` when running 'initialise'.

## The same sequences
As more genes are now included in results, the scores above are not based on the same sequences. These are the scores when limited to sequences which were clustered both before and now.

| Species | Sequences | ARI before | ARI now | AMI before | AMI now |
|---|---|---|---|---|---|
| *Citrus maxima*, annotated genes | 38,150 | 0.952 | **0.958** | 0.953 | **0.956** |
| *Citrus reticulata*, annotated genes | 37,793 | 0.967 | 0.966 | 0.962 | 0.958 |
| *Citrus sinensis*, annotated genes | 43,984 | 0.983 | **0.987** | 0.980 | **0.982** |
| Human, orthologs | 121,065 | 0.972 | **0.979** | 0.986 | **0.991** |
| Mouse, orthologs | 73,667 | 0.992 | **0.997** | 0.994 | **0.998** |
| Rat, orthologs | 55,514 | 0.989 | **0.996** | 0.993 | **0.997** |
| Zebrafish, orthologs | 48,905 | 0.910 | **0.913** | 0.933 | **0.936** |
| All vertebrates, orthologs | 299,151 | 0.858 | 0.844 | 0.912 | 0.908 |

## Compact genomes
Most genes in these annotations have just one isoform. ARI and AMI aren't informative when this is the case, so Normalised Mutual Information (NMI) is shown instead for how well clusters agree with annotated genes.

| Species | NMI before | NMI now | Genes missing before | Genes missing now |
|---|---|---|---|---|
| *Citrus hindsii* | 0.993 | 0.993 | 9.0% | **3.6%** |
| *Saccharomyces cerevisiae* | 0.998 | 0.999 | 0.7% | **0.0%** |
| *Candida albicans* | 0.999 | 1.000 | 0.2% | **0.0%** |
| *Escherichia coli* | 0.997 | 0.997 | 2.6% | **2.4%** |
| *Haloferax lucentense* | 1.000 | 1.000 | 1.7% | 1.7% |

## Repeating these evaluations
The scripts are included with BINge. In these examples, `annotations1` refers to the first file that was given to `--ig` during 'initialise', and should be changed for each species.

Annotated genes:
```
python utilities/evaluate_clustering.py -g annotation.gff3 -c BINge_clustering_result.tsv -p binge \
    --sequenceFile annotations1 --beTolerant -o genes.txt
```

Read separability, which also reports how many genes are missing:
```
python utilities/evaluate_read_separability.py -g annotation.gff3 -f /location/of/working/directory/sequences/annotations1.cds \
    -c BINge_clustering_result.tsv -p binge --sequenceFile annotations1 -o reads.txt
```

Orthologs, using the `gene_orthologs` file from [NCBI](https://ftp.ncbi.nih.gov/gene/DATA):
```
python tests/evaluate_vertebrates_clustering.py -g gene_orthologs -a annotation.gff3 -c BINge_clustering_result.tsv -p binge \
    --sequenceFile annotations1 --beTolerant -o orthologs.txt
```

- Specify `--noMRNA` for bacteria and archaea with the first two scripts. These should also be run through 'initialise' with `--microbial`.
- Results from versions of BINge before 1.2.0 can be evaluated too, but do not use `--sequenceFile` as they don't contain this information.
- `evaluate_read_separability.py` accepts the results of other clustering programs in the same way as `evaluate_clustering.py`. You can alter what it considers to be the same gene with `--readLength` and `--shared`.
