# Prerequisites

BINge is written in Python and requires a modern version 3 [note: development occurred using >= 3.9, and I'm not sure how far backwards its compatibility goes].

BINge and its associated utility scripts makes use of several other Python packages which include:
- networkx (https://networkx.org/)
- intervaltree (https://github.com/chaimleib/intervaltree)
- goatools (https://github.com/tanghaibao/goatools)
- biopython (https://biopython.org/)
- pyfaidx (https://pypi.org/project/pyfaidx/)
- numpy (https://numpy.org/)
- scipy (https://scipy.org/); only used by the scripts that evaluate clustering results
- scikit-learn (https://scikit-learn.org/); only used when running the unit tests

It also calls upon external programs including:
- minimap2 (https://github.com/lh3/minimap2)
- MMseqs2 (https://github.com/soedinglab/MMseqs2)
- salmon (https://combine-lab.github.io/salmon)

And optionally:
- GMAP (http://research-pub.gene.com/gmap/); an alternative to minimap2, and the only aligner available prior to BINge version 1.3.0
- CD-HIT (https://sites.google.com/view/cd-hit); only used by the `cdhit_parameter_pipeline.py` utility

BINge has been developed on Linux and within Windows Subsystem for Linux (WSL), although it should work on any system which can run the aforementioned prerequisite packages and programs. You should make sure all external programs are installed and locateable within your system PATH variable, although BINge does allow you to explicitly indicate some program locations e.g., `--mmseqsDir` and `--minimap2Dir`.

See the [Installing BINge wiki page](https://github.com/zkstewart/BINge/wiki/Installing-BINge) for details on how to install these software and packages to perform a BINge analysis.
