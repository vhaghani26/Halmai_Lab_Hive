# Conda

Much of this has been adapted from Dr. C. Titus Brown's material teaching Conda and Dr. Ian Korf's Conda setup.

## Why should you use Conda?

Software installation is difficult. It's a confusing ecosystem of operating systems (Mac OS X, many versions of Linux, Windows), and many software has many dependencies (e.g. just consider base language -- C++, Java, Python, R, and their different versions).


![isolation](https://github.com/ngs-docs/2021-GGG298/raw/latest/Week3-conda_for_software_installation/conda-isolation.png)


This leads to confusing situations where different versions of underlying software are needed to run two different programs. What if you wanted to run Macs14 and sourmash both, but one wanted 'python' to mean python2 and the other wanted 'python' to mean python3?

![versions](https://github.com/ngs-docs/2021-GGG298/raw/latest/Week3-conda_for_software_installation/versions.png)

Decoupling user-focused software from underlying operating systems is a Big Deal - imagine, otherwise you'd have to rebuild software for every OS! (This is kind of what conda does for you, actually - it's just centralized!)

Also, lot of software installation currently requires (or at least is much easier with) sysadmin privileges, which is inherently dangerous.

**Why do you need isolated software install environments? Some specific reasons:**

* Your work relies on a bunch of specific versions (perhaps old versions?)
* Working with a collaborator who really likes a particular feature!
* Experiment with new packages without messing up current workflow (reproducibility!)
* Publication ("here's what I used for software", repeatability!)
* Sometimes workflows rely on incompatible software packages! see [Titus' Twitter question](https://twitter.com/ctitusbrown/status/1218252506335080449)

Conda tries to solve all of these problems, and (in my experience) largely succeeds. That's what we'll explore today.

Conda is a solution that seems to work pretty well, and can be used by any user. Downsides are that it can get big to have everyone install their own software system, but it's not that big... (The farm admins like it, too!)

![conda image](https://angus.readthedocs.io/en/2019/_static/conda2.png)

Note that conda emerged from the Python world but is now much broader and works for many more software packages, including R!

## Setting Up Conda Locally

Go to the [Anaconda website](https://www.anaconda.com/download#downloads) and download whatever version is appropriate for your computer setup. Since I use Ubuntu via WSL2 (even though I'm on Windows), I download the Linux version. Once you have downloaded it, change into the directory containing the file and run it. The example below uses my personal setup:

```
cd /mnt/c/Users/vicky/Downloads/
sh Anaconda3-2023.03-1-Linux-x86_64.sh
```

Read the license agreement and answer "yes" (without quotes) to accept the terms. Use the default location for the install by pressing Enter. It will take a little time to install. When the installer asks if you want to initialize Anaconda3 by running conda init, answer "yes."

Close your terminal and open a new one. You should see `(base)` at the start of each prompt. This means you're in the `base` Conda environment. When you install new bioinformatics programs or even programming languages, use Conda to do that for you.

## Setting Up Conda on Hive

Hive already does it for you! Simply run:

```
module load conda
```

If you want to do this automatically upon login, add it into your `.profile`. More information on Hive-specific information can be found [here](https://docs.hpc.ucdavis.edu/software/conda/?h=conda). You can also refer to the [Conda documentation](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for how to create environments, activate them, deactivate them, and more.

## Installing R Packagyes

Once you have conda set up, create an environment.

```
conda create r_example
```

Activate the environment

```
conda activate r_example
```

Now install R. You can specify the version of R if needed like so (I usually like to include this in the name of the environment):

```
conda install r-base=4.1.2
```

Or just run the following to get the most recent version:

```
conda install r-base
```

In order to install R packages (i.e. those that typically use **`install.packages()`**, use the following notation:

```
conda install -c conda-forge r-{package_name}
```

The package name should be all lowercase like so:

```
conda install -c conda-forge r-tidygraph
```

Here are some other examples:

```
conda install -c conda-forge r-remotes
conda install -c conda-forge r-xml2
conda install -c conda-forge r-igraph
conda install -c conda-forge r-reticulate
conda install -c conda-forge r-v8
conda install -c conda-forge r-ggraph
conda install -c conda-forge r-umap
conda install -c conda-forge r-treemap
conda install -c conda-forge r-juicyjuice
conda install -c conda-forge r-rcpptoml
```

If you want to use a Bioconductor package, first run the following to set up Bioconductor (note that I don't know _exactly_ what this is doing, but it works when I run it and lets me use Bioconductor packages, so just run it):

```
conda install -c conda-forge r-biocmanager
conda install -c bioconda bioconductor-biocversion
conda install bioconductor-biocparallel
```

Now you can install Bioconductor packages using this notation, again with the names being all lowercase:

```
conda install -c bioconda bioconductor-{bioconductor_package}
```

Here are some examples:

```
conda install -c bioconda bioconductor-chipseeker
conda install -c bioconda bioconductor-rrvgo
conda install -c bioconda bioconductor-pcatools
conda install -c bioconda bioconductor-enrichplot
```