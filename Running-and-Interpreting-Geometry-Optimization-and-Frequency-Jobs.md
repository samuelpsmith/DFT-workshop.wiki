# Running a Gaussian Job. 

This tutorial will cover creating a molecule in Avogadro2, a popular molecular editing program and exporting necessary information to the input files that Gaussian 16 will need to run on CARC. It will also provide some sample scripts and also give some information about reading outputs and scraping useful data. 

## 1. Building Input Files.

Download the Avogadro2 (Avo2) executable appropriate for your machine. (If you don’t already have it.) https://two.avogadro.cc/index.html

Open Avo2.

Draw or import a molecule.

### Draw:

Avo2 uses a fairly straightforward click and drag drawing tool. You can ask it to guess at the bond order and hydrogens, or add them manually. The manipulation tool is used to prod your molecule into shape. The navigation tool can translate and rotate the molecule in space. 

![[ https://github.com/samuelpsmith/DFT-workshop/blob/main/media/Avo_draw.png | width = 500px ]]

![[ https://github.com/samuelpsmith/DFT-workshop/blob/main/media/s_nic.png | width = 500px ]]

You should pay attention to bond order, structure, and chirality. It’s a real bummer to come back to a job to find that you drew the molecule wrong. After drawing your molecule, it can be a good idea to use a basic force field  program to optimize your molecule for your initial ‘best-guess’ geometry. Here, we use one that is included in Avo2. On some systems Avo2 does not install these tools by default, and you must install them as add-ons. 

### Import:
Pubchem: https://pubchem.ncbi.nlm.nih.gov/ is a good source for structure files. It is more accurate for small molecules without dative bonds. Download the 2D or 3D structure. Sometimes I prefer 2-D for molecules that I need to do significant editing on.

Download a file format that Avo2 can read. I think it now supports most of these, but I prefer SDF. Pubchem is a community project and the accuracy of the 3D structure varies. You may or may not choose to make an initial guess via a force field. 

Create input file.

Under the ‘input’ tab, choose gaussian. 

Give a filename base that makes sense to you. Try to avoid using filenames that have a space. Instead use the under_score. Spaces in filenames should be handled intelligently by Linux, but on occasion, it seems that Gaussian doesn’t do a good job passing these strings properly, so it can cause errors. 

Choose a number of processor cores that fits the computer you are running the calculation on. At CARC, the current computers are Wheeler, Hopper, and Xena. They have 8, 32, and 16 cores respectively. You should probably request max cores. In this example, we will use Hopper, and request 32 cores.

Request memory. You should request something like 80 or 90% of the memory on a node. If you request too much, the node will reject your request because it must keep some memory free. Also, even if you are allowed to request some amount of memory, like 26Gb on a 28Gb node, it could be safest to request slightly less. This is because Gaussian sometimes poorly manages memory and may request slightly more than it is asked to. 

Choose a method. This is largely a matter of choosing the right tool for the job and is sometimes a matter of preference. Detailed discussion is beyond the scope of this tutorial. B3LYP and its family are very popular functionals. So are the Minnisota Functionals, including M06L and M06-2X. Other accurate and popular functionals include the PBE0 and wB97X functional families. 

Choose a basis set. A trade-off between computational cost and accuracy. The basis set exchange, https://www.basissetexchange.org/ is a good place to compare basis sets. For small to moderate sized systems, 6-311G with appropriate polarization and diffuse functions is a good place to start.

Save your input file, or copy from the text field and paste into a file directly. You should now have a .gjf or .com file, which can be transferred to CARC via the method of your choice. If you use VScode, you should be able to drag-and-drop into the file explorer. The suffix .gjf and .com are equivalent, but I prefer .gjf because I like that it stands for Gaussian Job File and is not confusable with a website.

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
Additionally, we never request the full 48 hours, because Gaussian behaves poorly when canceled by the time limit. We give a small buffer so that the output can be saved if we need to restart the job from a checkpoint file later. 

### Submitting the Script 

Once you have a proper .sh and .gjf file, use the Sbatch command “sbatch file_name.sh” to submit the .sh file to the SLURM scheduler to execute your code!! You can use the “squeue –me” command to see how your job is doing. Is it waiting for resources? Is it running? Most likely, it will submit and complete quickly, if you chose a small molecule and reasonable level of theory. 

I will quickly discuss additional options for the .sh script before explaining interpreting the results of your jobs. 

### Advanced Sample Script

Here is a more advanced script that is used to run parallel jobs. It also has some quality of life improvements, like using variables so that I don’t have to retype the name of the file again and again. 

```bash
#!/bin/bash
#
#SBATCH --job-name=FePyr3EtM06L_09-20-23_1
#SBATCH --output=%x.txt
#
## Slurm script for multi-node (multicore) Gaussian calculation.
# Max cores (ntasks) that can be requested per node:
# Xena, 16; Wheeler, 8; Hopper, 32.
# the normal partition is called general on Hopper.
# Make sure that the # processors requested matches the number
# specified in the Gaussian .com input file invoked below.
#
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=32
#SBATCH --time=04:45:00
#SBATCH --mail-user=ssmith43@unm.edu
#SBATCH --mail-type=ALL
#SBATCH --partition=general
WRKDIR=$(pwd)
echo "Working directory: $WRKDIR"

# Copy the checkpoint file to the scratch directory, if one exists.
cd $GAUSS_SCRDIR
echo "GAUSS_SCRDIR: $GAUSS_SCRDIR"
if [ -f ${WRKDIR}/${SLURM_JOB_NAME}.chk ]; then
cp ${WRKDIR}/${SLURM_JOB_NAME}.chk .
fi

module load gaussian/g16
# To make linda print verbose messages
export GAUSS_LFLAGS="-v"


# Reformat the SLURM provided list of compute nodes to a format Gaussian can understand
# i.e. remove duplicates and replace newlines with commas
export GAUSS_WDEF=$(cat $CARC_NODEFILE | uniq | sed -z 's/\n/,/g;s/,$/\n/')


# Tell Linda to use as many nodes as requested by the user
export GAUSS_PDEF=$SLURM_CPUS_PER_TASK
echo "Parallelizing $GAUSS_PDEF processes across $GAUSS_WDEF nodes."


# Set the memory Gaussian variable
#export GAUSS_MDEF=4GB


# Set the input and output file names
INPUT_FILE=$SLURM_SUBMIT_DIR/${SLURM_JOB_NAME}.gjf
OUTPUT_FILE=$SLURM_SUBMIT_DIR/${SLURM_JOB_NAME}.log


# Run Gaussian
jobstart=$(date)
g16 $INPUT_FILE $OUTPUT_FILE
g_exit_status=$?


# Copy the checkpoint file back to the submit directory
if [ -f ${SLURM_JOB_NAME}.chk ]; then
cp ${SLURM_JOB_NAME}.chk ${WRKDIR}
formchk -3 ${WRKDIR}/${SLURM_JOB_NAME}.chk ${WRKDIR}/${SLURM_JOB_NAME}.fchk
fi


# Print job info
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

You will see all jobs running on the cluster, so let's narrow it down to just the ones that you are running.

```
squeue --me
```

This gives a couple of nodes where the job is running- in this case, wheeler001. Let's ssh into the node and use 'htop' to get a preliminary idea of how our jobs are running. 

```
ssh wheeler001
``` 

```
htop
```

## 4. Interpreting the output of a Job.

The first step to interpreting the output of a job is to make sure that it is completed. Open the log file in a text editor and scroll to the bottom, or use the command “tail file_name.log” to print the last few lines to the terminal. 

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

You can run additional jobs to get more information out of this job (POP) or confirm that you are seeing a global minima (FREQ) or get information about the excited states (TD). I might try to update this later with some of the information.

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

Troubleshooting.
https://docs.alliancecan.ca/wiki/Gaussian_error_messages
How to diagnose gaussian error messages. 

Good Blog
https://joaquinbarroso.com/questions/
