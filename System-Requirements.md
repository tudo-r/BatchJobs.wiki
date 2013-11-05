  * Linux-like OS and Mac OS. Windows users can currently only use the interactive mode, see below. We are currently thinking about supporting at least Windows multicore machines, but this will probably take some time. 
  * The following execution modes are currently supported: 
    * Interactive mode: Default, jobs are executed sequentially in the current R session.  No cluster, no parallelization, no cookie ("try-out-mode"). Works on all OS. 
    * Multicore mode: Local parallel execution.
    * SSH mode: Connect a couple of machines. Works on Linux and Mac OS. Windows is underway. Works on Linux and Mac OS X.
    * Torque/PBS-based systems. Works on Linux.
    * Sun Grid Engine (SGE). Works on Linux.
    * Load Sharing Facilities (LSF). Works on Linux.
    * Slurm. Works on Linux.
    * It's actually pretty simple to integrate your own system! Please see [ClusterFunctions]. If you need help, send a mail. If you don't, please mail also, so we can publish your cluster-functions implementation (if you want) to assist other users. The reason we currently do not support a huge array of batch systems is mainly due to the fact that the packages are very new and we do not have access to all batch system variants.  It is therefore pretty hard to test their integration. 
  * Shared file system. Yes, this a clear limitation. If you really cannot live with that but are still interested in the project, please contact us.