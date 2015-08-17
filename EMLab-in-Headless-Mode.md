EMLab-Generation can be run in headless mode, and can in this way automatically run a range of scenarios on a single machine, or even on a High-Performance Cluster. This description is written for linux.

## Configuration
The necessary scripts to do so, can be found in the folder `shellscripts/headlessScripts`. Before starting to use them, it is necessary to configure their usage by filling out the template `TEMPLATE_scriptConfigurations.cfg` and saving it as `scriptConfigurations.cfg`. In this way the scenario folder, results folder etc. can be defined. If the scripts are only to be run locally, the fields with REMOTE or SERVER can be left empty.

## Running EMLab locally
The scripts to run EMLab locally are `localHeadlessSingle.sh`, to run a single run of EMLab and `localHeadlessArray.sh` to run a range of scenarios. `localHeadlessSingle.sh` can be called with `localHeadlessSingle.sh YOURJOBNAME SCENARIONAME (QUERYFILE)` where YOURJOBNAME is an arbitrary name, SCENARIONAME the scenario file name **without** the .xml file ending and QUERYFILE an optional parameter that can be passed to change the query file, which determines which queries are saved at the end of each tick.
 
There could be a configuration of the `localHeadlessSingle.sh` and `localHeadlessArray.sh` necessary in case of 1. a 32 bit operating system or 2. a limited RAM capacity. In this situation the mentioned files need an adjustment. In the last 10 lines of code `java -d64 -server -Xmx3072m` can be found. In case of a 32 bit operating system remove the `-d64 -server` part in his totality. In case of limited RAM capacity check the memory available of the machine and change `-Xmx3072m` into for example `-Xmx1000m` when you have one GB memory left.

`localHeadlessArray.sh` is run similarly with `localHeadlessSingle.sh YOURJOBNAME SCENARIONAME START END (QUERYFILE)`. START and END should be numbers and define the set of scenarios that are run, if these scenario files follow the naming start SCENARIONAME-START.xml to SCENARIONAME-END.xml (e.g. scenarioA-ToyModel-0.xml, scenarioA-ToyModel-1.xml, scenarioA-ToyModel-2.xml, ...).

Note: The command to be executed is `sh localHeadlessSingle.sh JOBNAME SCENARIOFILE`, from the folder emlab-generation/shellScripts/headlessScripts. If you get the error, scriptConfigurations.cfg file not found, try executing the command in the following form: `./localHeadlessSingle.sh JOBNAME SCENARIOFILE`

## Running HPC on a TORQUE cluster
The other scripts in the headless are folder are for running and maintaining jobs on a HPC (that uses TORQUE as a job manager, also see http://www.clusterresources.com/torquedocs21/). The most important of these scripts are `hpcArrayRun.sh JOBNAME SCENARIOFILE(incl. xml-ending) NUMBEROFRUNS WALLTIME` and `scenarioRuns.sh JOBNAME SCENARIO(excl. xml-ending) NUMBEROFRUNS START END PAUSE WALLTIME`. NUMBEROFRUNS defines the number of repetitions for each scenario file that is run, in case that the simulation itself contains stochastic elements, START and END define the range of numbers that should be iterated through (see paragraph above) and PAUSE defines the length of the pause between each NUMBEROFRUNS. It should be given in the format `60m`, for example. WALLTIME is the maximum time one job is allowed to take. It should be given in the format HH:MM:SS.

However, before starting any jobs the folder headlessScripts, as well as the file `epilogueHpc.sh` should have the correct permissions set, which can be done with `chmod go+x PATHTO/headlessScripts` and `chmod go+x PATHTO/epilogueHpc.sh`. For the correct functioning of all scripts, the filled out `scriptConfigurations.cfg` needs to be present on the HPC.

## Technical details
The script files make use of the headless or HPC mode of AgentSpring. In this mode several system arguments can be passed to the simulation to set the output folder, scenario file folder etc. The full statement usually is:
`java -d64 -server -Xmx3072m -Drun.id=$JOBNAME -DSCENARIO_FOLDER=$SCENARIOPATH` `-Dresults.path=$LOCALRESULTFOLDER/$JOBNAME -Dscenario.file=$SCENARIO".xml" $QUERYFILEPATH -jar $LOCALJARFILE`.

The flags `-Xmx3072m' sets the java heap size that the simulation is allowed to use, and might need to be adjusted to the system configuration.

## Running instructions for HPC

1. The first step for running EMlab-Generation on the HPC is to update the `scriptConfigurations.cfg` with the correct remote user, server names and file paths. 

2. Run the `copyEmlabDirectory.sh` script to copy the emlab-generation directory to the HPC. (NOTE: This command is run locally)

3. On the HPC create the output folder at the location specified in the `scriptConfigurations.cfg`.

3. Run the `copyJARtoHPC.sh` to copy the jar file to the output folder.  (NOTE: This command is run locally)

4. Set the correct permissions using `chmod go+x *.sh` in the headlessScripts folder on the HPC.

5. The emlab-generation model can now be run on the HPC by either using `hpcArrayRun.sh RUNNAME JOBNAME SCENARIOFILE(incl. xml-ending) NUMBEROFRUNS WALLTIME (00:00:00 Format)` or `scenarioRuns.sh RUNNAME SCENARIO(excl. xml-ending) NUMBEROFRUNS START END PAUSE WALLTIME (00:00:00 Format)` as required by the user.

6. After completion of the simulation, the results can be transferred back to the local PC using the rsync command on the HPC. SYNTAX: `rsync -r USER@HPCextension:RESULTFOLDERPATH_HPC RESULTFOLDERPATHLOCAL`.

7. Simulations can stopped using the `qdel all` command for stopping all jobs or `qdel JOBID` for stopping specific single jobs.

8. The `clearTmpAndVarTmpAllNodes.sh` script can be used for clearing all the nodes.

9. The status of the jobs on the HPC can be checked using `qstat -nt1` command.