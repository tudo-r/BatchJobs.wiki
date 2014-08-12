Cluster functions are the interface to your specific batch system.
They are not hard coded into the package, therefore you can customize them to suite your needs.

We implemented cluster functions for different batch systems that run on your system or at least are easy to adept using templates:

  * Local execution (interactive, current R session):
    * Constructor: [makeClusterFunctionsInteractive](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctionsInteractive.html)
    * Implementation: [clusterFunctionsInteractive](../blob/master/R/clusterFunctionsInteractive.R)
    * Used in default configuration
  * Multicore (on a standalone machine):
    * Constructor: [makeClusterFunctionsMulticore](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctionsMulticore.html)
    * Implementation: [clusterFunctionsMulticore](../blob/master/R/clusterFunctionsMulticore.R), [linux-helper](../blob/master/inst/bin/linux-helper)
  * Makeshift SSH batch system:
    * Constructor: [makeClusterFunctionsSSH](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctionsSSH.html)
    * Implementation: [clusterFunctionsSSH](../blob/master/R/clusterFunctionsSSH.R), [linux-helper](../blob/master/inst/bin/linux-helper)
  * TORQUE/Maui/PBS batch systems
    * Constructor: [makeClusterFunctionsTorque](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctionsTorque.html)
    * Implementation: [clusterFunctionsTorque](../blob/master/R/clusterFunctionsTorque.R)
    * Exemplary [template files](../blob/master/examples/cfTorque/)
  * Sun Grid Engine
    * Constructor: [makeClusterFunctionsSGE](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctionsSGE.html)
    * Implementation: [clusterFunctionsTorque](../blob/master/R/clusterFunctionsSGE.R)
    * Exemplary [template files](../blob/master/examples/cfSGE/)
  * Load Sharing Facility (LSF)
    * Constructor: [makeClusterFunctionsLSF](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctionsLSF.html)
    * Implementation: [clusterFunctionsTorque](../blob/master/R/clusterFunctionsLSF.R)
    * Exemplary [template files](../blob/master/examples/cfLSF/)
  * SLURM
    * Constructor: [makeClusterFunctionsSLURM](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctionsLSF.html)
    * Implementation: [clusterFunctionsSLURM](../blob/master/R/clusterFunctionsLSF.R)
    * Exemplary [template files](../blob/master/examples/cfSLURM/)


You can define a backend for your own cluster using `makeClusterFunctions`.
For details see the constructor's [help page](http://www.rdocumentation.org/packages/BatchJobs/functions/makeClusterFunctions.html) and the [[FAQ]].
If you have implemented cluster functions for a batch system yet unsupported, please contact us.
