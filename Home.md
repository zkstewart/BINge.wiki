<img src="https://raw.githubusercontent.com/wiki/zkstewart/BINge/images/binge_logo.jpg" alt="BINge logo" width=400 >

# Introduction to BINge
BINge (**Bin** **G**enes for **E**xpression analyses) is a sequence clustering script which aims to group alternative isoforms, orthologs, and paralogs into sequence clusters.
Its algorithm can do this accurately while receiving multiple species' sequences as input, a feat that currently existing clustering programs cannot achieve.
In doing so, BINge enables differential gene expression analyses to take place that compare one or many species in a way that minimises biases associated with:
- Data mappability (e.g., reads from species A not aligning optimally to sequence models derived from species B), and
- Ortholog sequence length (e.g., a gene in species A may be longer than the ortholog in species B which means, at an equal sequencing depth and amount of expression, we might expect
more reads to be sequenced from species A's ortholog)

The solution to these biases is to not just map to a single species' reference models - we should map to all species' sequences. This way, we allow the reads from species A to align
optimally to its own sequences, and so on. Then we can tally the number of alignments made to all the sequences in a cluster after they've been quantified taking sequence length bias into account. 

# What does BINge actually do?
BINge automates the alignment of the input sequences against the genome sequences using minimap2 (or, optionally, GMAP). A **_bin_** will be positioned along the genome where these sequences align, or where a gene has been annotated onto the
genome in a GFF3 file. This **_bin_** loosely corresponds to an exon, and BINge will remember any sequences which align over that _binned_ position.

After this, BINge will look at each input sequence to see how many times other sequences were placed into the same bin with it. Fundamentally, this is measuring how many exons the input sequence shares in
common with any other sequence. When two sequences share many exon alignments in common with each other, they will be clustered together; this is the 'clustering by co-occurrence' algorithm that BINge employs.

Because BINge aligns each input sequence against many positions in each genome, but only looks at the best and near-best alignments, we can expect isoforms, orthologs, and paralog sequences to co-occur with each other
in bins. Hence, these sequences get clustered together.

# What to find in this Wiki
Refer to the [Installing BINge](https://github.com/zkstewart/BINge/wiki/Installing-BINge) page for a detailed run-through of BINge's installation.

Refer to the [Using BINge](https://github.com/zkstewart/BINge/wiki/Using-BINge) page for a detailed overview of each BINge function.

Refer to the [Citrus Tutorial](https://github.com/zkstewart/BINge/wiki/Citrus-Tutorial) to learn how one of the BINge evaluation studies was performed and practice using the program. Through following this tutorial, you should be able to generate a script with several variables you can modify for use in your own project.
