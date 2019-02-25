On the current moment project has the following structure

* d3dcore - as follows from the name, core library responsible for collecting data from Direct3D and related interfaces, describing all aspects of the graphical subsystem on the current Windows platform. Could be used by multiple frontends to provide information either in human-readable of automation-friendly format

* frontends - this directory contains various frontends using `d3dcore` as an API provider
    * d3ddiagex - command-line based frontend
    * qd3ddiagex - graphical frontend, based on Qt
