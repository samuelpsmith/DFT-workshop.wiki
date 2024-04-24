
This tutorial will show how to draw a molecule in Avogadro2, a popular molecular editing program, and export input files that Gaussian 16 will run on CARC. I provide some sample scripts and give some information about reading outputs and scraping useful data. 

## 1. Building Input Files.

Download the [Avogadro2](https://two.avogadro.cc/index.html)(Avo2) executable appropriate for your machine. Install the extension via the extensions menu. 

### Draw a Molecule:

Avo2 uses a straightforward click and drag drawing tool. You can ask it to guess at the bond order and hydrogens, or add them manually. The manipulation tool is used to prod your molecule into shape. The navigation tool can translate and rotate the molecule in space. 

[[ https://github.com/samuelpsmith/DFT-workshop/blob/main/media/Avo_draw.png | width = 500px ]]

[[ https://github.com/samuelpsmith/DFT-workshop/blob/main/media/s_nic.png | width = 500px ]]

You should pay attention to bond order, structure, and chirality. It’s a real bummer to come back to a job to find that you drew the molecule wrong. After drawing your molecule, it can be a good idea to use a basic force field  program to optimize your molecule for your initial ‘best-guess’ geometry. UFF or XTB can be good options for most molecules. If you run into errors using Avogadro2, you should report them on the [Avogadro2 Forum](https://discuss.avogadro.cc/). Doing so helps the developers maintain and improve the code. You can make a big difference!

### Import a Molecule:
Pubchem: https://pubchem.ncbi.nlm.nih.gov/ is a good source for structure files. It is more accurate for small molecules without dative bonds. Download the 2D or 3D structure. Sometimes I prefer 2-D for molecules that I need to do significant editing on.

Download a file format that Avo2 can read. I prefer SDF. PubChem is a community project and the accuracy of the 3D structure varies. You may or may not choose to make an initial guess via a force field. 

### Create input file.

Under the ‘input’ tab, choose 'Gaussian'. 

Give a filename base that makes sense to you. Try to avoid using filenames that have a space. Instead use the under_score. Spaces in filenames should be handled intelligently by Linux, but on occasion, it seems that Gaussian doesn’t do a good job passing these strings, so it can cause errors. 

Choose a number of processor cores that fits the computer you are running the calculation on. At CARC, the current computers are Wheeler, Hopper, and Xena. They have 8, 32, and 16 cores respectively. You should probably request max cores per node. In this example, we will use Hopper, and request 32 cores.

Request memory. You should request something like 80 or 90% of the memory on a node. If you request too much, the node will reject your request because it must keep some memory free. Whatever the maximum amount of memory that you may request (hardware and QOS limits), it is safest to request slightly less. This is because Gaussian sometimes poorly manages memory and may request slightly more than it is asked to. 

Choose a method. This is largely a matter of choosing the right tool for the job and is sometimes a matter of preference. Detailed discussion is beyond the scope of this tutorial. B3LYP and its family are very popular functionals. So are the Minnisota Functionals, including M06L and M06-2X. Other accurate and popular functionals include the PBE0 and wB97X functional families. 

Choose a basis set. A trade-off between computational cost and accuracy. The [Basis Set Exchange]( https://www.basissetexchange.org/) is a good place to compare basis sets. For small to moderate sized systems, 6-311G with appropriate polarization and diffuse functions is a good place to start.

Save your input file, or copy from the text field and paste into a input file directly. You should now have a .gjf or .com file, which can be transferred to CARC via the method of your choice. If you use VScode, you should be able to drag-and-drop into the file explorer. The suffix .gjf and .com are equivalent, but I prefer .gjf because I like that it stands for Gaussian Job File and is not confusable with a website.

## 2. Submitting a Job on CARC.

### Simple sample script

To submit a job on CARC you need a .sh file, which is a script that tells the compute node what to do, and a .gjf file, which is an input file that tells Gaussian what to do.

Here is a simple example of a single node job for Hopper. 


```bash

#!/bin/bash
#
#SBATCH --job-name=FredinPdTPFPP_5.22.2023_1.sh
#SBATCH --output=FredinPdTPFPP_5.22.2023_1.txt
#

## Slurm script for single-node (multicore) Gaussian calculation.
# Max cores (ntasks) that can be requested per node:
# Xena, 16; Wheeler, 8; Hopper, 32.
# Make sure that the # processors requested matches the number
# specified in the Gaussian .com input file invoked below.
#
# Set nodes=1 for single node execution. Adjust walltime request as needed.
# Note: multinode execution of Gaussian requires special scripting and
# instrumentation; nodes=1 only is allowed here; adjust ntasks to be the same
# as the value of nproc in the .com file you are submitting to g16 below.

#SBATCH --nodes=1
#SBATCH --ntasks=32
#SBATCH --time=47:45:00
#SBATCH --partition=general
#SBATCH --mail-user=ssmith43@unm.edu
#SBATCH --mail-type=ALL


module load gaussian/g16


INPUT_FILE=$SLURM_SUBMIT_DIR/FredinPdTPFPP_5.22.2023_1.gjf
OUTPUT_FILE=$SLURM_SUBMIT_DIR/FredinPdTPFPP_5.22.2023_1.log


jobstart=$(date)
g16 $INPUT_FILE $OUTPUT_FILE


jobend=$(date)
echo "job_start:$jobstart"
echo "job_end:$jobend"

```

The top stuff, in green, tells the SLURM scheduler details about the kinds of resources we need. It will put us in the queue depending on when those resources are available. The main body of the script begins by loading a module, which is a collection of software and their dependencies. We specify paths to input and output files and use the g16 command to run Gaussian16 on our input file and write output to our output file. To help understand how long this takes, we print information about the job start and end time. 

Clearly, this code needs to be modified to point to the right inputs and outputs each time.

You can clone this repo into a folder on your CARC directory by using the command:

```bash
git clone https://github.com/samuelpsmith/DFT-workshop.git
```

Now you have a copy of all my example files that you can edit locally and modify for your use. 

Additionally, we never request the full 48 hours, because Gaussian behaves poorly when canceled by the time limit. We give a small buffer so that the output can be saved if we need to restart the job from a checkpoint file later. 

### Submitting the Script 

Once you have a proper .sh and .gjf file, use the Sbatch command 
```bash
sbatch file_name.sh
```

to submit the .sh file to the SLURM scheduler to execute your code!!  

I will quickly discuss additional options for the .sh script before explaining how to check on running jobs and how to interpret the results of your jobs. 

### Advanced Sample Script

Here is a more advanced script that is used to run parallel jobs. It also has some quality of life improvements, like using variables so that I don’t have to retype the name of the file again and again. 

```bash
#!/bin/bash

## Multi-Node Gaussian Script
# 
#
#SBATCH --job-name=example_name
#SBATCH --output=example_name.txt
#

## NODES AND CPUs
# Here, we request multiple nodes with ntasks-per-node=1. This runs one instance of Gaussian per node, and then allocates cpus-per-task to that instance.
# I believe this to be the most efficient parallelization scheme for Gaussian jobs. 
# In single-node Gaussian, usually cpus per task can usually be handled intelligently by Guassian even if we only pass ntasks (not ntasks-per-node),
# but we seem to need to be explicit in multi-node jobs.
#

#SBATCH --nodes=2
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=32
#SBATCH --time=15:45:00
#SBATCH --partition=general
#SBATCH --mail-user=ssmith43@unm.edu
#SBATCH --mem=60Gb
#SBATCH --mail-type=ALL
#

### 3. BATCH SCRIPT
# The following script submits a job given the information above. It is commented line by line for clarity. 

# Store current working directory (the submit directory) for later use & print for log and debug purposes.
WRKDIR=$(pwd)
echo "Working directory: $WRKDIR"

# Load Gaussian and its dependencies
module load gaussian/g16

# Make linda print verbose messages - mostly of interest to the CARC folks. 
export GAUSS_LFLAGS="-v"

# Reformat the SLURM provided list of compute nodes to a format Gaussian can understand
# i.e. remove duplicates and replace newlines with commas
export GAUSS_WDEF=$(cat $CARC_NODEFILE | uniq | sed -z 's/\n/,/g;s/,$/\n/')

# Tell Linda to use as many nodes as requested by the user & report.
export GAUSS_PDEF=$SLURM_CPUS_PER_TASK
echo "Parallelizing $GAUSS_PDEF processes across $GAUSS_WDEF nodes."

# Set the input and output file names from the job name. Job name cannot contain certain prohibited characters. 
INPUT_FILE=$SLURM_SUBMIT_DIR/${SLURM_JOB_NAME}.gjf
OUTPUT_FILE=$SLURM_SUBMIT_DIR/${SLURM_JOB_NAME}.log

# Run Gaussian & report exit status.
jobstart=$(date)
g16 $INPUT_FILE $OUTPUT_FILE
g_exit_status=$?

# Formcheck the checkpoint file to a readable .fchk file. 
formchk -3 ${WRKDIR}/${SLURM_JOB_NAME}.chk ${WRKDIR}/${SLURM_JOB_NAME}.fchk

# Print job info at the end of the .txt output file. Job start and job end are crucial for multi-node jobs, in which case Gaussian cannot estimate walltime correctly. 
jobend=$(date)
echo ${SLURM_JOB_NAME}
echo "job_start:$jobstart"
echo "job_end:$jobend"
echo "job_exit_status:$g_exit_status"
exit $g_exit_status



```

In this case, the green stuff is still the same idea, but we request multiple nodes, and all the cpus per node. Some fancy scripting is used to get Gaussian and Linda, the parallelization program, to talk right with SLURM, the scheduling program.

Some scripting copies files that we need for restarting jobs into the scratch directory where our jobs files live during the calculation. Finally, we can automatically create interpretable fchk files for use with a program like Avo2. This brings us to…

## 3. Checking on Running Jobs

There are number of tools to check on the efficiency of your jobs. While a job is running, you can run the 'squeue' command to monitor it.

```
squeue
```

You will see all jobs running on the cluster, so let's narrow it down to just the ones that you are running. You can use the “squeue –me” command to see how just your jobs is doing. 

```
squeue --me
```
Is your job waiting for resources? Is it running? Most likely, it will submit and complete quickly, if you chose a small molecule and reasonable level of theory. If your job is waiting for resources, it could be that you requested more resources than are available on the cluster [(CARC Resource Limits)](https://github.com/UNM-CARC/webinfo/blob/main/resource_limits.md ), or you could have violated the Quality of Service (QOS) limits, a less well documented per-user limit that you can find by running `qgrok` on the cluster of your choice. You may need to resubmit this with fewer requested resources. 

`squeue` gave you a couple of nodes where the job is running- in this case, wheeler001. Let's `ssh` into the node and use `htop` to get a preliminary idea of how our jobs are running. 

```
ssh wheeler001
``` 

```
htop
```

Sometimes htop doesn't give you an accurate measure of your memory or CPU efficiency, or you want to read a report after the job has run. In that case, use `seff jobid` to read a report about the usage. 

Read more about monitoring a job at [this site maintained by the Other NM University](https://hpc.nmsu.edu/discovery/slurm/job-management/)

## 4. Interpreting the output of a Job.

The first step to interpreting the output of a job is to make sure that it is completed. Open the log file in a text editor and scroll to the bottom, or use the command `tail file_name.log` to print the last few lines to the terminal. 

You should be looking for the magic words: Normal Termination of Gaussian.

```

The archive entry for this job was punched.




A SCIENTIST IS SOMEONE WHOSE CURIOSITY SURVIVES
EDUCATION'S ASSAULTS ON IT.
- SIR HERMANN BONDI
Job cpu time: 4 days 0 hours 23 minutes 31.5 seconds.
Elapsed time: 0 days 12 hours 4 minutes 14.7 seconds.
File lengths (MBytes): RWF= 291 Int= 0 D2E= 0 Chk= 47 Scr= 2
Normal termination of Gaussian 16 at Thu Aug 24 06:24:43 2023.

```


This is what the last part of the log file looks like. You should see some information about the time it took to run the job, and a silly quote. 

The log file is full of information, and I will update this document to detail some of the most important things. You probably care about the SCF energy, maybe some of the dipoles, and charge density.

You can run additional jobs to get more information out of this job `POP` or confirm that you are seeing a global minima `FREQ` or get information about the excited states `TD` . I might try to update this later with some of the information.

Some of this information can be more easily visualized by opening the .log file in Avo2. Copy it to your computer however you see fit. 

To get the isodensity surfaces, the pictures that everyone likes to see, you will need a formatted check file, a .fchk file. To do this, use the formchk command.  First, load Gaussian 16 via

```
module load gaussian/g16 
```
then use 

```
formchk file_name.chk new_file_name.fchk
```

Or leave off the second entry if you want the .fchk file to have the same name as the .chk file.
Ok, more updates to come. 

Best,
Sam 

## 5. Troubleshooting.

In Computational Chemistry, 99% of the time, the error is a typo. You forgot to change some parameter in your input file or bash script. Rub the sleep out of your eyes, re-caffeinate, and take a look again. When you find it, rejoice! This is called experience and I am told that it is why we will eventually command large salaries. 

Gaussian is a fickle program that is prone to errors. Much of this, as far as I can tell, is a result of the poor memory handling and input sanitization. The input files are very specific and typos will cause errors. An overview of common Gaussian errror messages can be found on the [Digital Research Alliance of Canada Gaussian Error Page](https://docs.alliancecan.ca/wiki/Gaussian_error_messages)

Joaquin Barrosso is a computational chemist who has documented a number of more tricky issues at [his blog](https://joaquinbarroso.com/questions/). 

I have summarized a few common errors that you might run into below:



## 6. Respecting Gaussian's Intellectual Property and Avoiding 'Banned by Gaussian'

There are certain things that you may not do with Gaussian and remain a licensed user. 

* You may not use Gaussian if you are developing a competing program. 
* You may not release certain performance metrics about Gaussian as compared to other software packages. 

For more information, you may read this [nature article](https://www.nature.com/articles/429231a), the [archived anonymous complaint](https://web.archive.org/web/20180810083536/http://bannedbygaussian.org/), and [Gaussian's reply. ](https://gaussian.com/silly/)

