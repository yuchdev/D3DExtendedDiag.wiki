On the current moment project has the following structure

* d3dcore - as follows from the name, core library responsible for collecting data from Direct3D and related interfaces, describing all aspects of the graphical subsystem on the current Windows platform. Could be used by multiple frontends to provide information either in human-readable of automation-friendly format
* frontends - this directory contains various frontends using `d3dcore` as an API provider
    * d3ddiagex - command-line-based frontend, intended to provide information in a number of formats, which is going to be most convenient for automated processing diagnostic results **[currently under development]**
    * qd3ddiagex - graphical frontend, based on Qt. Human-readable, convenient for development, debugging and diagnostic purposes **[currently being designed]**
    * wd3ddiagex - plain Windows graphical frontend, would be suitable for most users **[currently being designed]**
* refactoring - this is ugly designed and poorly implemented diagnostic tool, which I picked up from DirectX 9 SDK Samples. Going to be transferred into the renovated application and gradually vanish
