So, it's time to set up a SLURM worker! Much of this guide is derived from https://github.com/SergioMEV/slurm-for-dummies, a good resource for such things, though some things differ to our tastes.  You may notice that a lot of this guide is similar to [Setting up a SLURM controller](https://github.com/CIF-Rochester/wiki/wiki/Setting-up-a-SLURM-controller).  This is due to the fact that setting up a controller and a worker are very similar processes!  

As of S2026, CIF has many worker nodes (11, to be exact).  They are all named after knights of the roundtable, per [[Roundtable]]'s naming convention.  These servers are as follows: <br>
[lancelot](https://github.com/CIF-Rochester/wiki/wiki/Lancelot) <br>
[galahad](https://github.com/CIF-Rochester/wiki/wiki/Galahad) <br>
[gawain](https://github.com/CIF-Rochester/wiki/wiki/Gawain) <br>
[tristan](https://github.com/CIF-Rochester/wiki/wiki/Tristan) <br>
[kay](https://github.com/CIF-Rochester/wiki/wiki/Kay) <br>
[agravain](https://github.com/CIF-Rochester/wiki/wiki/Agravain) <br>
[pellinore](https://github.com/CIF-Rochester/wiki/wiki/Pellinore) <br>
[bors](https://github.com/CIF-Rochester/wiki/wiki/Bors) <br>
[dagonet](https://github.com/CIF-Rochester/wiki/wiki/Dagonet) <br>
[lamorak](https://github.com/CIF-Rochester/wiki/wiki/Lamorak) <br>
[palamedes](https://github.com/CIF-Rochester/wiki/wiki/Palamedes) <br>

All of these worker nodes are set up identically, per how SLURM works.  

# It's SLURM-ing time

First Things First, this guide is made for Debian 13. I will presume that you have already installed Debian on the machine you intend to follow this guide with, have kerberized it, and installed the regular suite of tools (Such as SSH, sudo, resolvconf, etc).

## Networking

In our network, we have a designated NATed Network for [Roundtable](https://github.com/CIF-Rochester/wiki/wiki/Roundtable), ($$$.$$$.1.0/24). $$$.$$$.1.100 is presently assigned to the SLURM controller, and anything assigned 101-199 is designated to be a SLURM node. Items designated from 76-99 are designated to be part of the Roundtable Network, but not directly part of SLURM (Such as GPU nodes, etc), and should descend from 99 down. 10-75 are reserved for DHCP, whilst 1-9 are reserved for network infrastructure.

So, naturally, you will need to set a static IP for Debian, by editing the /etc/network/interfaces file, and adding the following line, modifying it to use your computer's network interface name.

```
auto INTERFACE
iface INTERFACE inet static
    address $$$.$$$.1.ADDRESS
    netmask 255.255.255.0
    gateway $$$.$$$.1.1
    dns-nameservers ###.###.167.66 ###.###.167.67 1.1.1.1 1.0.0.1
```

Then, of course restarting Networking,

```
sudo systemctl restart networking
```

Due to how SLURM works, you will need to declare the IP addresses of each node (Including the controller node) inside of the /etc/hosts file. Arthur's hosts file is as follows:

```
127.0.1.1       NAME.cif.rochester.edu        NAME
127.0.0.1 localhost
$$$.$$$.1.100 arthur
$$$.$$$.1.101 lancelot
$$$.$$$.1.102 pellinore
$$$.$$$.1.103 galahad
$$$.$$$.1.104 palamedes
$$$.$$$.1.105 lamorak
$$$.$$$.1.106 dagonet
$$$.$$$.1.107 agravain
$$$.$$$.1.108 bors
$$$.$$$.1.109 gawain
$$$.$$$.1.110 kay
$$$.$$$.1.111 tristan
$$$.$$$.1.ADDRESS NAME
```

Since the computer is Kerberized, and for what it is doing, you will need to connect it to our NFS server, so users may have access.

edit `/etc/fstab`, and add the following line

```
lal.cif.rochester.edu:/mnt/nfs_share    /home   nfs     rw      0       0
```

## Munge

Next on the list is to set up Munge, an authentication service for creating and validating credentials. It basically exists for things like this, so it makes sense to use!  It should have already been set up on your SLURM controller, so note that you will need to take a key from that computer (likely [[Arthur]]).  This file should be called `munge.key`, and a copy should be in `/copy`, or in the canonical location at `/etc/munge/munge.key`.  

But, first thing's first, we need to install a few packages!

```
sudo apt install munge libmunge2 libmunge-dev
```

You can test if all this worked by running the following command,

```
munge -n | unmunge | grep STATUS
```

Now, here is where the key file I mentioned on the controller comes in.  You can either copy it over via a flash drive (Floppy if you are feeling spicy), or via an scp request.  The exact method matters little, merely the fact that it is copied over to your new worker node.  

simply replace the file located at `/etc/munge/munge.key` with the munge.key file you pulled from the controller node.  

Once you have swapped out munge.key, we need to make sure munge's permissions are correct on this worker node. We do that like so:

```
sudo chown -R munge: /etc/munge/ /var/log/munge/ /var/lib/munge/ /run/munge/
sudo chmod 0700 /etc/munge/ /var/log/munge/ /var/lib/munge/
sudo chmod 0755 /run/munge/
sudo chmod 0700 /etc/munge/munge.key
sudo chown -R munge: /etc/munge/munge.key
```

Once all that is done, we need to restart the munge service, and enable it to start it on startup.

```
sudo systemctl enable munge
sudo systemctl restart munge
```

Of course, you should make sure it is running,

```
systemctl status munge
```

Now, we can test of the connection munge uses is properly configured with the controller node.  

```
munge -n | ssh CONTROLLER unmunge 
```

Of course, replace CONTROLLER with the name of your SLURM controller.  As mentioned before, for most purposes, this should be "[[arthur]]".  

## Setting up SLURM

You will need to install SLURM onto the worker. Do so with the following command:

```
sudo apt install slurm-wlm
```

Next, is the wonder of configuration of SLURM. This is done by editing `/etc/slurm/slurm.conf`, or more accurately pasting things into that file.  You should not be generating a new file for each SLURM worker, for the slurm.conf file needs to be identical between all of them.  if you want to be sure of this, copy the slurm.conf from the controller node and place it at `/etc/slurm/slurm.conf`

This is a copy of Arthur's slurm.conf file

```
# slurm.conf file generated by configurator.html.
# Put this file on all nodes of your cluster.
# See the slurm.conf man page for more information.
#
ClusterName=Roundtable
SlurmctldHost=arthur
#SlurmctldHost=
#
#DisableRootJobs=NO
#EnforcePartLimits=NO
#Epilog=
#EpilogSlurmctld=
#FirstJobId=1
#MaxJobId=67043328
#GresTypes=
#GroupUpdateForce=0
#GroupUpdateTime=600
#JobFileAppend=0
#JobRequeue=1
#JobSubmitPlugins=lua
#KillOnBadExit=0
#LaunchType=launch/slurm
#Licenses=foo*4,bar
#MailProg=/bin/mail
#MaxJobCount=10000
#MaxStepCount=40000
#MaxTasksPerNode=512
MpiDefault=pmix
#MpiParams=ports=#-#
#PluginDir=
#PlugStackConfig=
#PrivateData=jobs
ProctrackType=proctrack/linuxproc
#Prolog=/mount.sh
#PrologFlags=
#PrologSlurmctld=
#PropagatePrioProcess=0
#PropagateResourceLimits=
#PropagateResourceLimitsExcept=
#RebootProgram=
ReturnToService=1
SlurmctldPidFile=/var/run/slurmctld.pid
SlurmctldPort=6817
SlurmdPidFile=/var/run/slurmd.pid
SlurmdPort=6818
SlurmdSpoolDir=/var/spool/slurmd
SlurmUser=slurm
#SlurmdUser=root
#SrunEpilog=
#SrunProlog=
StateSaveLocation=/var/spool/slurmctld
#SwitchType=
#TaskEpilog=
TaskPlugin=task/affinity,task/cgroup
#TaskProlog=
#TopologyPlugin=topology/tree
#TmpFS=/tmp
#TrackWCKey=no
#TreeWidth=
#UnkillableStepProgram=
#UsePAM=0
#
#
# TIMERS
#BatchStartTimeout=10
#CompleteWait=0
#EpilogMsgTime=2000
#GetEnvTimeout=2
#HealthCheckInterval=0
#HealthCheckProgram=
InactiveLimit=0
KillWait=30
#MessageTimeout=10
#ResvOverRun=0
MinJobAge=300
#OverTimeLimit=0
SlurmctldTimeout=120
SlurmdTimeout=300
#UnkillableStepTimeout=60
#VSizeFactor=0
Waittime=0
#
#
# SCHEDULING
#DefMemPerCPU=0
#MaxMemPerCPU=0
#SchedulerTimeSlice=30
SchedulerType=sched/backfill
SelectType=select/cons_tres
#
#
# JOB PRIORITY
#PriorityFlags=
#PriorityType=priority/multifactor
#PriorityDecayHalfLife=
#PriorityCalcPeriod=
#PriorityFavorSmall=
#PriorityMaxAge=
#PriorityUsageResetPeriod=
#PriorityWeightAge=
#PriorityWeightFairshare=
#PriorityWeightJobSize=
#PriorityWeightPartition=
#PriorityWeightQOS=
#
#
# LOGGING AND ACCOUNTING
#AccountingStorageEnforce=0
#AccountingStorageHost=
#AccountingStoragePort=
#AccountingStorageType=
#AccountingStoreFlags=
#JobCompHost=
#JobCompLoc=
#JobCompParams=
#JobCompPass=
#JobCompPort=
JobCompType=jobcomp/none
#JobCompUser=
#JobContainerType=
JobAcctGatherFrequency=30
#JobAcctGatherType=
SlurmctldDebug=info
SlurmctldLogFile=/var/log/slurmctld.log
SlurmdDebug=info
SlurmdLogFile=/var/log/slurmd.log
#SlurmSchedLogFile=
#SlurmSchedLogLevel=
#DebugFlags=
#
#
# POWER SAVE SUPPORT FOR IDLE NODES (optional)
#SuspendProgram=
#ResumeProgram=
#SuspendTimeout=
#ResumeTimeout=
#ResumeRate=
#SuspendExcNodes=
#SuspendExcParts=
#SuspendRate=
#SuspendTime=
#
#
# COMPUTE NODES
NodeName=lancelot,pellinore,galahad,palamedes,lamorak,dagonet,agravain,bors,gawain,kay,tristan CPUs=8 Sockets=1 CoresPerSocket=4 ThreadsPerCore=2 RealMemory=15703 State=Idle
PartitionName=camelot Nodes=ALL Default=YES MaxTime=INFINITE State=UP
```

Remember that the slurm.conf file must be identical across all of your worker nodes and the controller node.  If you want to add a new worker node, you WILL have to edit the files in all locations to accomplish this goal, not just the file on the new server.  

Next things next, you'll have to start and enable the service

```
systemctl enable slurmd
systemctl restart slurmd
```

You can make sure it is running by checking the service,

```
systemctl status slurmd
```

You can also run `sinfo` on the controller node to see all the nodes.  If they all show up, you can test running things through slurm with `srun hostname`  Remember that you will have to restart the slurmctld service on the controller, as well as the slurmd service on all the nodes, to accommodate for the editing of all the files.  

## OpenMPI
Chances are, people will want to utilize MPI when on Roundtable to make use of multiple cores.  

To install, 
```
sudo apt install openmpi-bin libopenmpi-dev
```

From here, everything *should* just work.  I hope.  


# Notes

Of course, setting up SLURM workers requires a SLURM controller! Please visit [Setting up a SLURM controller](https://github.com/CIF-Rochester/wiki/wiki/Setting-up-a-SLURM-controller) to see how to set those up. Note that whenever you add a new worker node, or change the name of a worker node, you will have to edit files in many locations, so be prepared to do so.  