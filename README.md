# Halmai Lab

This document is for Hive users in the Halmai Lab. If you are not familiar with how to use a computing environment, please see [this repository](https://github.com/vhaghani26/python_focus_group) to learn basic UNIX commands and/or Python.

## Table of Contents

* [Requesting a Hive Account](#requesting-a-hive-account)
* [Logging into Hive](#logging-into-hive)
* [Configuring Your Profile](#configuring-your-profile)
* [Job Submission](#job-submission)
* [Data Storage](#data-storage)
	* [Genomes](#genomes)
	* [Aliasing Data](#aliasing-data)
	* [Transferring Data](#transferring-data)
* [Submitting Data to a Public Repository](#submitting-data-to-a-public-repository)
* [Conda Usage](#conda-usage)

## Requesting a Hive Account

1. Go to this webpage: https://hippo.ucdavis.edu/clusters
2. Select "HIVE" for the cluster
3. Select "jhalmaigrp" as the group
4. Write "Julian Halmai" for the PI
5. Make your SSH key
	- To make an SSH key, you will need to run the following on a Unix based terminal (which is the native terminal for macOS and Linux, but for Windows may be something like Ubuntu):

```
ssh-keygen
ls -al ~/.ssh
cat ~/.ssh/*.pub
```

6. Copy and paste the ENTIRE key into the prompt 
7. Submit your profile request for approval. Once approved, it may take a few hours for your account to become active

### More on SSH Keys

In order to access your HPC account, you need to generate an SSH key pair for authorization. You generate a pair of keys: a public key and a private key. The private key is kept securely on your computer or device. The public key is submitted to HPCCF to grant you access to a cluster. This helps verify your identity to grant you access to the cluster.

Additional user documentation can be found at https://docs.hpc.ucdavis.edu.

## Logging Into Hive

Your **username** will be emailed to you once your account is live. You will need to log in using the device you generated the SSH key on. Enter your **Kerberos password** when prompted to log in.

### CLI Interface

If you just want to work with the command line, then you can run:

```
ssh {username}@hive.hpc.ucdavis.edu
```

### Desktop Interface

Some software has a Graphical User Interface (GUI), and requires X11 to be enabled. X11 forwarding allows an application on a remote server (in this case, Franklin) to render its GUI on a local system (your computer). How this is enabled depends on the operating system the computer you are using to access Franklin is running.

#### Linux 

If you are SSHing from a Linux distribution, you likely already have an X11 server running locally, and can support forwarding natively. If you are on campus, you can use the `-Y` flag to enable it, like so:

```
ssh -Y {username}@hive.hpc.ucdavis.edu
```

If you are off campus on a slower internet connection, you may get better performance by enabling compression with:

```
ssh -Y -C {username}@hive.hpc.ucdavis.edu
```

If you have multiple SSH key pairs, and you want to use a specific private key to connect to the clusters, use the option `-i` to specify path to the private key with SSH:

```
ssh -i ~/.ssh/id_hpc {username}@hive.hpc.ucdavis.edu
```

#### macOS

macOS does not come with an X11 implementation out of the box. You will first need to install the free, open-source [XQuartz package](https://www.xquartz.org/), after which you can use the same ssh flags as described in the Linux instructions above.

#### Windows

The client you use will determine how you access Hive. If you are using MobaXterm, which is recommended by the Genome Center, X11 forwarding should be enabled by default. You can confirm this by checking that the X11-Forwarding box is ticked under your Franklin session settings. For off-campus access, you may want to tick the Compression box as well.

#### OnDemand

You can alternatively open up an instance of Hive through your browser by logging in here: https://ondemand.hive.hpc.ucdavis.edu. This will allow you to launch an RStudio Server, a Linux Desktop, JupyterLab, or VSCode Server, which are all interactive.

## Configuring Your Profile

Whenever you log into a computer, a special file, like `.bashrc` or `.profile` run in the background. These files help you set up how your terminal looks and what commands are available. Most of the time, you will only rely on `.bashrc`, but on Hive, you will actually need both. `.bashrc` is a script that runs whenever a new Bash shell is started, whereas `.profile` is sourced by the Bash shell upon login. When logging into Hive, you unknowingly run `.profile`. The complication here is that any process you run outside of that immediate session requires `.bashrc`. This includes things like SLURM, screen, tmux, etc. How do we fix this? Well, we set up our files in a way that you only have to edit one file and they'll both be "in sync." First, we will create our `.profile`:

```
cd ~
touch .profile
```

This creates our `.profile`. I like to put a variety of things in my `.profile`, including aliases and commands to make things easier for myself (but mostly failsafes for when I inevitably do something stupid at the terminal). For example:

```
alias ls="ls -F" # Helps distinguish files, directories, aliases, etc. every time you run ls
```

I also like to put some fun personal configuration stuff in there. The following code formats my terminal to make my conda environnment the default text color, my username and hostname green, and my working directory blue. 

```
# Set color codes
GREEN="\[\e[32m\]"
BLUE="\[\e[36m\]"
RESET_COLOR="\[\e[0m\]"

# Customize the PS1 prompt
PS1="${GREEN}\u@\h${RESET_COLOR}: ${BLUE}\W${RESET_COLOR}\$ "
```

For more advanced configuration options, see [here](https://github.com/vhaghani26/Halmai_Lab_Hive/blob/main/advanced_configuration.md). Otherwise, once you have determined all the things you want to put in your `.profile`, edit and save it.

Now, you will create a `.bashrc`:

```
cd ~
touch .bashrc
```

All you are going to put in your `.bashrc` is:

```
source ~/.profile
```

To implement any changes, either restart your terminal or run `source ~/.profile` and they will be implemented. 

## Job Submission

Jobs should not be run on the head/login node, so you will need to use the SLURM system to request resources. Information on job submission can be found [here](https://github.com/vhaghani26/Halmai_Lab_Hive/blob/main/slurm.md).

## Data Storage

To determine how much space we have available, use `df`.

```
df -h .
```

This will report the size of the partition and how much is in use. If you want to know exactly how much is in each project directory (for example), use `du`.

```
du -sh --total {directory}
```
### Genomes

To prevent unnecessary space from being taken up, we will have genomes in a central location for the lab to use. This can be found in:

```
/quobyte/jhalmaigrp/genomes/
```

It is divided by species and has subdirectories for easy access to indexed genomes.

### Aliasing Data

One way we can prevent duplicated data is by aliasing (linking) the files we need into our own directories. Let's say you are running an analysis and need to use a genome FASTA file. You can just symbolically link it into your working directory. This allows you to use/access the file or directory without taking up any extra space - especially for large files! The **l**i**n**k command, `ln`, allows us to do this. When we use the command, it will generally look like this:

```
ln -s <original file> <link to file>
```

Second, we will **always** use the `-s` option when using `ln`. `-s` represents that the link is "symbolic," which means that it creates a soft link rather than a hard link. A **soft link** is equivalent to a shortcut in Windows, or rather a redirection to the original location and file. A **hard link**, on the other hand, associates two files (which may have different names) to the same file information. We don't want hard links; we only want to use soft links, hence our strict use of `ln -s` instead of *just* `ln`.

### Transferring Data 

**1. Transfer using `scp`**

To copy files to Hive, you can use `scp`.

```
scp my_file username@hive.hpc.ucdavis.edu:/quobyte/jhalmailab/FileName
```

You can also copy whole directories with the `-r` option.

```
scp -r my_dir username@hive.hpc.ucdavis.edu:/quobyte/jhalmailab/DirectoryName
```

Of course, you can also `scp` files or directories from Hive back to your personal computer.

```
scp -r username@hive.hpc.ucdavis.edu:/quobyte/jhalmailab/DirectoryName .
```

**2. Transfer using `rsync`**

Alternative transfer protocol from Hive to local, use `rsync`. `rsync` is famous for its delta-transfer algorithm, which reduces the amount of data sent over the network by sending only the differences between the source files and the existing files in the destination. Rsync is widely used for backups and mirroring and as an improved copy command for everyday use.

TLDR; it only transfers files that haven't been transfered and does not overwrite or replace already exisiting files.

*Transfer from Hive to local*

Perform an `rsync` dry run using `-n`, `-a` archives files, `-z` compresses files, `-P` shows progress, and `-v` is verbose which will tell you how many files and the size of the data being transferred. *ssh to Hive is not required, run this on terminal locally*

```
rsync -azPnv username@hive.hpc.ucdavis.edu:/quobyte/jhalmailab/UserFolder/DirectoryName "local path"
```

The local path is identified by right-clicking your folder and selecting "Copy as Pathname" (PC) or by right clicking your folder and holding the option key (Mac) "Copy 'Folder Name' as Pathname"

Run `rsync` by removing `-nv`

```
rsync -azP username@hive.hpc.ucdavis.edu:/quobyte/jhalmailab/UserFolder/DirectoryName "local path"
```

If transfer fails, run `rsync` again and the transfer will resume from the last file being transferred

*Transfer from local to Hive*

Perform `rsync` dry run to check if file paths are correct. If using an external drive or the L-drive please put path in `""`. `""` is not required for local folders in your personal computer. Example below is for files in external drives. Remove `""` for local folders.

```
rsync -azPnv "local path" username@hive.hpc.ucdavis.edu:/quobyte/jhalmailab/UserFolder/DirectoryName
```

**Highly recommend running a dry run before every transfer to check files being transferred.**

```
rsync -azP "local path" username@hive.hpc.ucdavis.edu:/quobyte/jhalmailab/UserFolder/DirectoryName
```

## Submitting Data to a Public Repository

### NCBI SRA

1. Initiate the SRA submission process on NCBI
2. Fill out all necessary metadata tables/project details
3. At the file upload step, select "FTP Instructions"
4. Run `ftp [ftp link]` where `[ftp link]` is the string it sends you starting with `ftp-`
5. For some reason that eludes me, this fails every time, so just type `quit` and rerun the exact same command as before. This will prompt you for a username. Enter the username it says in the "FTP Instructions" (something like `subftp`)
6. Enter the password from the portal when prompted
7. Enter the directory by copying the `cd` command in the portal
8. Create a new directory (I usually do something like `projectname_datatype`)
9. Change into the new directory
10. Type `mput *.fq.gz` or `mput *.fastq.gz` depending on your file extension
11. It will ask something with mput followed by a bunch of letters. Type `a` and click enter (this means "all" with regards to the files following the wildcard you specified)
12. Run this whole thing in screen, otherwise the transfer will stop once you log out/internet cuts out. When you check in and it says the transfer is complete, log back into the NCBI SRA portal and load the folder you made use "Preload Folder" and it will confirm the files are all uploaded

## Conda Usage 

Are you using Conda? The answer should be _yes_. Please see the [`conda.md`](https://github.com/vhaghani26/Halmai_Lab_Hive/blob/main/conda.md) file for more information.