# Installing conda

If you are unfamiliar with running Python programs, a great starting point is to use **conda**. Conda provides easy access to program packages, and allows for virtual environments to be created to ensure compatibility of programs within these environments.

Conda is available on all operating systems, and can be obtained as the main ***Anaconda distribution*** or as ***Miniconda***. The main distribution comes with most packages that BINge relies upon, however there may be licensing constraints since it makes use of packages that are part of the official Anaconda channel. Miniconda, on the other hand, avoids the use of packages on this channel and, if you stick to community channels like **conda-forge** or **bioconda**, you can use conda without licensing concerns. Refer to the [Anaconda FAQ](https://www.anaconda.com/pricing/terms-of-service-faqs) site if you think there's any chance this might apply to you.

For help with installing this, see the [Anaconda documentation](https://www.anaconda.com/docs/getting-started/getting-started).

# Option 1: Automatically install BINge as a conda package

BINge has its own package available through the bioconda channel. You should install it as its own environment to ensure compatible program versions. Try using a command like the following.

```
conda create -n binge bioconda::binge
conda activate binge
```

This should automatically handle all prerequisites for using BINge. You can then test that BINge is available by invoking the executables like:

```
BINge -h
BINge_post -h
```

This differs to how you run BINge when obtaining it as demonstrated in option 2 below, where the BINge scripts must be invoked as `python /location/of/BINge.py -h` for example. If you see this method of invocation being used anywhere in this documentation, you should adapt any commands to account for this change.

# Option 2: Manually setting up a conda environment for BINge

## Option 2.1: Create conda environment

First, configure your conda channel to ensure that you are obtaining public channel packages, and avoid any licensing issues. This may not be a concern for you, but if it's just as easy, why not?

```
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

Now, run the below command to set up a conda environment inclusive of all software and packages detailed at the [Prerequisites](https://github.com/zkstewart/BINge/wiki/Prerequisites) page. We will start by obtaining the Python packages and external bioinformatic software using the command below:

```
conda create -n binge "python >=3.11,<=3.13" networkx scikit-learn intervaltree goatools biopython pyfaidx numpy scipy minimap2 gmap mmseqs2 salmon cd-hit "ncls >=0.0.68" -y
conda activate binge
```

At this point you should have a working Python installation. In your command terminal, if you enter `python --version` you should see a message akin to:

`Python 3.X.X`

You should make sure your Python version is `3.9` or higher, as BINge has not been validated to be compatible with older versions. For now, versions higher than `3.13` are not explicitly supported in part due to conda package incompatibilities. Additionally, the author would need to perform adequate testing as newer Python versions become available to ensure correct functionality.

## Option 2.2: Obtain the BINge source code

Now that you have an environment ready to run BINge, we need to obtain the software. You can do that by going to a location you'd like to store BINge's code, then cloning the repository like:

```
git clone https://github.com/zkstewart/BINge.git
```

Alternatively, you can obtain the latest release from [the releases section of this repository](https://github.com/zkstewart/BINge/releases) and decompressing the archive at a suitable location.

As a collection of Python scripts, you do not need to compile the software, and it should be available to run immediately. You can check this by requesting help information from each BINge script. To begin, do the below:

```
cd BINge
python BINge.py -h
```

You should see a message which begins with:

`usage: BINge.py [-h] [-v] {initialise,init,cluster,view} ...`

Note: when obtaining the software using option 2, you must invoke the BINge scripts using python as e.g., `python /location/of/BINge/BINge.py` rather than `BINge` as you would do for option 1. Aside from the difference in program invocation, everything else behaves identically.

# Anything else?

If you see some other message when running the unit tests or asking for program help information, make an issue in this repository and I will give you some guidance on what might be going wrong.

Otherwise, you are now ready to use BINge! Feel free to start on that immediately, or go to the [Using BINge](https://github.com/zkstewart/BINge/wiki/Using-BINge) page if you need some guidance on how to do this.
