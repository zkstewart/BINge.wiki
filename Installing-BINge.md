# Installing conda

If you are unfamiliar with running Python programs, a great starting point is to use **conda**. Conda provides easy access to program packages, and allows for virtual environments to be created to ensure compatibility of programs within these environments.

Conda is available on all operating systems, and can be obtained as the main ***Anaconda distribution*** or as ***Miniconda***. The main distribution comes with most packages that BINge relies upon, however there may be licensing constraints since it makes use of packages that are part of the official Anaconda channel. Miniconda, on the other hand, avoids the use of packages on this channel and, if you stick to community channels like **conda-forge** or **bioconda**, you can use conda without licensing concerns. Refer to the [Anaconda FAQ](https://www.anaconda.com/pricing/terms-of-service-faqs) site if you think there's any chance this might apply to you.

For help with installing this, see the [Anaconda documentation](https://www.anaconda.com/docs/getting-started/getting-started).

# Setting up a conda environment for BINge

First, configure your conda channel to ensure that you are obtaining public channel packages, and avoid any licensing issues. This may not be a concern for you, but if it's just as easy, why not?

```
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

Now, run the below command to set up a new environment for running BINge.

`conda create -n binge python`

For now, we just want a blank environment containing Python. We will build on this shortly.

# Validating Python installation

At this point you should have a working Python installation. In your command terminal, if you enter:

`python --version`

You should see some message akin to:

`Python 3.X.X`

You should make sure your Python version is `3.9` or higher, as BINge has not been validated to be compatible with older versions.

# Installing Python prerequisites

The next step is to install the Python packages as listed [on the main README page](https://github.com/zkstewart/BINge?tab=readme-ov-file#prerequisites). The below command should do this all automatically.

```
conda install networkx scikit-learn intervaltree goatools biopython pyfaidx numpy -y # conda-forge
conda install gmap mmseqs2 salmon cd-hit -y # bioconda
pip install ncls
```

# Obtaining BINge

Now that you have an environment ready to run BINge, we need to obtain the software. You can do that by going to a location you'd like to store BINge's code, then cloning the repository like:

```
git clone https://github.com/zkstewart/BINge.git
```

As a collection of Python scripts, you do not need to compile the software.

# Validating BINge installation

At this point, BINge should be available to run. You can check this by doing a few things.

First, check that `BINge.py` returns help information when requested. After doing the below:

```
cd BINge
python BINge.py -h
```

You should see a message like the below:

```
usage: BINge.py [-h] [-v] {initialise,init,cluster,view} ...

BINge.py pipelines the first steps of a BINge clustering analysis. Set up a working directory with 'initialise' and then run 'cluster' to perform the clustering analysis. Use 'view' to see the metadata of an
analysis directory.

positional arguments:
  {initialise,init,cluster,view}
    initialise (init)   Initialise a working directory for the BINge pipeline
    cluster             Run BINge clustering analysis
    view                View the metadata of an analysis directory

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
```

If you ask `BINge_post.py` to show you its help information:

```
python BINge_post.py -h
```

You should also see a message like the below:

```
usage: BINge_post.py [-h] [-v] {blast,salmon,filter,representatives,dge,annotate} ...

BINge_post.py provides the ability to 'filter' clusters from a BINge clustering analysis, as well as pick 'representatives' for each cluster. Data required to do this (i.e., BLAST and salmon read
quantification) is facilitated by the 'blast' and 'salmon' options, respectively. Note that the term 'BLAST' is being used informally; the MMseqs2 program is used for any sequence similarity searches.

positional arguments:
  {blast,salmon,filter,representatives,dge,annotate}
    blast               Run MMseqs2 query against a database
    salmon              Run salmon read quantification against sequences
    filter              Run filtering to remove low-quality clusters
    representatives     Pick representative sequences for each cluster
    dge                 Format inputs for downstream DGE analysis
    annotate            Produce an annotation table for clusters

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
```

The last thing you can do to make sure everything is working is run a few *unit tests* that ensure that various parts of BINge are operating as expected. To do this, try:

```
cd tests
python test_units.py
```

This should return a message that looks like the below:

```
..................
----------------------------------------------------------------------
Ran 18 tests in 0.115s

OK
```

# Anything else?

If you see some other message when running the unit tests or asking for program help information, make an issue in this repository and I will give you some guidance on what might be going wrong.

Otherwise, you are now ready to use BINge! Feel free to start on that immediately, or go to the [Using BINge](https://github.com/zkstewart/BINge/wiki/Using-BINge) page if you need some guidance on how to do this.
