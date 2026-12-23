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
BINge automates the alignment of the input sequences against the genome sequences using minimap2 (or, optionally, GMAP). The best alignment of each sequence shows where it belongs in each genome. Where a gene has been annotated onto
the genome in a GFF3 file, its location can be used too.

After this, BINge will look at how much sequences overlap each other in these locations. This is measured as the number of bases that overlap, relative to the shorter sequence. Two groups of sequences are clustered together
when they overlap by more than half on average, so that sequences end up with those that they mostly agree with. Overlap is only measured within genomes that both sequences were placed on, which allows sequences to be compared across many species even if
some of them don't align to every genome.

Isoforms and orthologs will align to the same place, and so they get clustered together. The same is true for copies of a gene which are so similar that reads can't be mapped uniquely to one or the other, since BINge will place a sequence in several locations if they're nearly identical.

Genes from distantly related species often can't be placed on each other's genomes, since they align poorly or not at all. Where that's the case, BINge will join clusters if their proteins are the best match of each other.

BINge also finds any **_chimeras_** which contain more than one gene, such as when two neighbouring genes have been mistakenly predicted as one. These aren't clustered, since reads from one gene would be counted towards the other.

# What to find in this Wiki
Refer to the [Installing BINge](https://github.com/zkstewart/BINge/wiki/Installing-BINge) page for a detailed run-through of BINge's installation.

Refer to the [Using BINge](https://github.com/zkstewart/BINge/wiki/Using-BINge) page for a detailed overview of each BINge function.

Refer to the [Citrus Tutorial](https://github.com/zkstewart/BINge/wiki/Citrus-Tutorial) to learn how one of the BINge evaluation studies was performed and practice using the program. Through following this tutorial, you should be able to generate a script with several variables you can modify for use in your own project.

Refer to the [Performance](https://github.com/zkstewart/BINge/wiki/Performance) page to see how accurate BINge is, how this has changed since its publication, and how to evaluate it for yourself.
