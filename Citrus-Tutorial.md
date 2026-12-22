# Using BINge to cluster four citrus species

In the [BINge publication](https://doi.org/10.1111/1755-0998.70137), a study is performed using four citrus species to compare its performance against several other sequence clustering tools. This tutorial will provide instruction on how this was performed in the hopes that it will assist you in running your own clustering analysis.

## Data sources
We must first obtain the genome sequences (as FASTA files) and their annotations (as GFF3) from the [Citrus Genome DB](https://www.citrusgenomedb.org/). The four species used in the study are *Citrus reticulata* ([MSYJ v1.0](https://www.citrusgenomedb.org/Analysis/89)), *C. sinensis* ([DHSO v3.0](https://www.citrusgenomedb.org/Analysis/1749921)), *C. maxima* ([Cupi Majiayou v1.0](https://www.citrusgenomedb.org/Analysis/2294125)), and *C. hindsii* ([S3y-45 v2.0](https://www.citrusgenomedb.org/Analysis/2296403)).

Downloading these sources, you should have obtained the files indicated below. For ease of replication, we will assign these values to a series of variables. For your own data, you can substitute the files and use more or less files as needed.

```
A1=${PWD}/C.reticulata_v1_MSYJ.gene.models.gff3 # can change $PWD for a full path to the file locations
A2=${PWD}/C.sinensis_DHSO_v3_HZAU.geneModels.gff3
A3=${PWD}/CMJ.v1.0.gene.model.gff3
A4=${PWD}/GJ.v2.0.gene.model.gff3

G1=${PWD}/C.reticulata_v1_MSYJ.scaffold.fa
G2=${PWD}/C.sinensis_DHSO_v3_HZAU.scaffolds.fa
G3=${PWD}/CMJ.v1.0.genome.fa
G4=${PWD}/GJ.v2.0.genome.fa
```

## Initialise a directory
The first step in any BINge analysis is to initialise a working directory. This location will contain symbolic links to all the files being used in your analysis, and store the intermediate and final results from any analyses you perform. To start with, set a few variables which will make it simpler to define your input and output file locations.

```
BINGEDIR=/home/your/location/of/the/repository/BINge # this should contain the BINge.py and BINge_post.py files
PREFIX=citrus_tutorial # this will determine the working directory name
THREADS=8 # set to an appropriate value for your computer
```

We also need to make sure we have an aligner available. The study was performed using GMAP, so we will use that here to replicate it. For your own data, you can leave out the `--aligner` and `--gmapDir` arguments to use minimap2 instead, which gives very similar results and is many times faster. If you are using a version of BINge older than 1.3.0, you must leave out `--aligner` as it always uses GMAP.

```
GMAPDIR=/home/location/where/you/installed/gmap # this should contain the 'gmap' and 'gmap_build' executables
```

Now let's initialise the directory:

```
python ${BINGEDIR}/BINge.py initialise -d ${PREFIX} \
    -i ${A1},${G1} ${A2},${G2} ${A3},${G3} ${A4},${G4} \
    --aligner gmap \
    --gmapDir ${GMAPDIR} \
    --threads ${THREADS}
```

Providing pairs of genome FASTA and GFF3 through `-i` will do two things. Firstly, we are specifying the genome FASTA files to use as references for clustering. If we do not provide a paired GFF3 here, this is all that `-i` is necessary for. However, by providing its associated GFF3 annotation, we *pre-seed* the genome and we extract the sequences to use during the clustering.

There are other ways you can input files to BINge as well. In brief, you must always set at least one reference genome through `-i` (with or without a paired GFF3 annotation), and you can set other sequences to be clustered through the `--ig` or `--ix` arguments; these sequences and genomes won't be used as references.

That aside, you will need to wait for some time here, as this is when all sequences are aligned against each genome. This is slow when using GMAP, so expect it to take an hour or more.

After initialisation has completed, you should see a message saying `Initialisation complete!`

## Cluster sequences

Before clustering, we need to make sure we have MMseqs2 available. Assuming it's not in your PATH, we can set a variable to make sure BINge can locate the program.

```
MMS2DIR=/home/location/where/you/installed/mmseqs # this should contain the 'mmseqs' executable
```

The process of clustering can be performed simply as below.

```
python ${BINGEDIR}/BINge.py cluster -d ${PREFIX} \
    --threads ${THREADS} \
    --mmseqsDir ${MMS2DIR}
```

The clustering process will usually not take too long, especially if running with multiple threads. After complete, you should see the `Clustering complete!` message.

## Pick cluster representatives

After clustering, you likely want to obtain non-redundant sequences (in FASTA format) for downstream purposes like DGE. There are many ways you can do this. The simplest is to pick the longest sequence from each cluster to be a representative. This is what happened in the BINge study, and can be done like:

```
python ${BINGEDIR}/BINge_post.py representatives -d ${PREFIX}
```

For the study, we wanted to keep representative selection unbiased and uniform across all evaluated software. However, representative picking is improved by using biological criteria othan than mere sequence length. If you have run 'salmon' and/or 'blast', you can incorporate that information to select representatives based on maximising sequence coverage and/or E-value against a database like RefSeq. Refer to [Using BINge](https://github.com/zkstewart/BINge/wiki/Using-BINge) for more information on this process.

After representative picking is complete, you should see the `Representative picking complete!` message.

And, for a normal clustering analysis, ***at this point you are done.***

## Calculating clustering metrics
For replicating the BINge study's results, there are two more processes to perform. The first is to evaluate the clustering result against the original reference genome annotations.

Before starting, we should specify where our clustering result is.

```
BINGEFILE=${PREFIX}/analysis/run_*/BINge_clustering_result.tsv
```

Each run is associated with a hash code (e.g., `run_55f34...`) and the above variable will set itself correctly so long as you've only run one analysis. If you have run multiple, set the appropriate run hash value explicitly.

After this, we'll perform the evaluation for each reference file.

```
for ANNOTATION in ${A1} ${A2} ${A3} ${A4}; do
    BASEPREFIX=$(basename ${ANNOTATION});
    python ${BINGEDIR}/utilities/evaluate_clustering.py -g ${ANNOTATION} \
        -p binge \
        -c ${BINGEFILE} \
        -o ${BASEPREFIX}.evaluation.txt \
        --beTolerant;
done;
```

We should receive four outputs, one for each reference GFF3 file. These will contain clustering metric scores which will show how closely the output clusters match the original reference loci. The `evaluate_clustering.py` script is capable of receiving outputs from several other programs (CD-HIT, Corset, PanTools, MMSeqs2, OrthoFinder, and SonicParanoid2) which were also used for the BINge study.

## Calculating clustering completeness

The second process is to use compleasm to score the completeness of the clustering results. Assuming the program is installed and you have set up a database containing the `eudicots` or `eudicotyledons` ODB models, we can set a few variables:

```
COMPLEASMDIR=/home/location/where/you/installed/compleasm_kit
COMPLEASMDB=${COMPLEASMDIR}/db # or as appropriate
LINEAGE=eudicots # or eudicotyledons with newer BUSCO ODB versions
PROTEINFILE=${PREFIX}/representatives/run_*/BINge_clustering_representatives.aa
```

And then we can run the analysis like below.

```
python ${COMPLEASMDIR}/compleasm.py protein -p ${PROTEINFILE} \
    -L ${COMPLEASMDB} -l ${LINEAGE} -t ${THREADS} \
    -o ${PREFIX}_compleasm;
```

And that gives a full replication of the BINge study involving the four citrus organisms! Of course, several different ways of running BINge were also enacted i.e., with different combinations of reference genomes. After running with all four species, you could replicate those results by initialising new BINge working directories with fewer variables e.g., `$A1/$G1` through `$A4/$G4`.
