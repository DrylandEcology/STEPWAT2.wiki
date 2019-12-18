* Ensure that you have administrator privileges on the PC 
* Enable developer mode and Windows Subsystem for Linux (computer will restart)
  * [Enable developer mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development)
  * [Enable Windows Subsystem for Linux](https://winaero.com/blog/enable-wsl-windows-10-fall-creators-update/)
* [Download Git for Windows](https://git-scm.com/download/win)
  * Ensure that the destination location does not include spaces in the path name (e.g. avoid “program files”)
* [Download MinGW-64](https://sourceforge.net/projects/mingw-w64/)
* [Download Cygwin](https://www.cygwin.com/)
  * Avoid file paths with spaces
  * When the package selection is near the end of installation, select “not installed” from the drop-down menu in the upper left hand corner
    * Mark necessary packages for installation (in addition to the ones automatically selected by Cygwin) using the drop menu in the row of the package name
    * Required packages:
      * Git
      * Gcc-core
      * Make
      * R
    * Select the latest complete version of each package for download 
    * Only select necessary packages for download; no not attempt to download all available packages
* Open the Cygwin terminal, check for basic git commands
* Ensure that “git version” and similar base commands do not turn out errors. 
* Once the chosen repository is cloned from Git Hub and made your working directory, ensure that you can use executable commands, such as “make” and “git clean” without returning errors
* Run STEPWAT2 as specified in the [README](https://github.com/DrylandEcology/STEPWAT2/blob/master/README.md)
