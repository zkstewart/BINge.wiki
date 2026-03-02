# Prerequisites

BINge is written in Python and requires a modern version 3 [note: development occurred using >= 3.9, and I'm not sure how far backwards its compatibility goes].

BINge and its associated utility scripts makes use of several other Python packages which include:
- networkx (https://networkx.org/)
- sci-kit-learn (https://scikit-learn.org/)
- intervaltree (https://github.com/chaimleib/intervaltree)
- goatools (https://github.com/tanghaibao/goatools)
- biopython (https://biopython.org/)
- pyfaidx (https://pypi.org/project/pyfaidx/)
- numpy (https://numpy.org/)

It also calls upon external programs including:
- GMAP (http://research-pub.gene.com/gmap/)
- MMseqs2 (https://github.com/soedinglab/MMseqs2)
- salmon (https://combine-lab.github.io/salmon)

And optionally:
- CD-HIT (https://sites.google.com/view/cd-hit)

BINge has been developed on Linux and within Windows Subsystem for Linux (WSL), although it should work on any system which can run the aforementioned prerequisite packages and programs. You should make sure all external programs are installed and locateable within your system PATH variable, although BINge does allow you to explicitly indicate some program locations e.g., `--mmseqsDir` and `--gmapDir`.

See the [Installing BINge wiki page](https://github.com/zkstewart/BINge/wiki/Installing-BINge) for details on how to install these software and packages to perform a BINge analysis.
