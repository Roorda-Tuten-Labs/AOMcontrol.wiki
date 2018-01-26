### Overview

**AOMcontrol is a program for running vision experiments in a custom built AOSLO.**

[[images/Harmening_2014_fig2.jpg]]

The goal of AOMcontrol is to provide a simple MATLAB interface that allows the user to design experiments in a manner similar to a CRT monitor. Above is a figure from [Harmening et al.](http://roorda.vision.berkeley.edu/Pubs/Harmening_JNeuro_2014.pdf) that illustrates a simple experiment run through AOMcontrol. The retina was imaged and tracked while points of light were targeted to cones of interest and subjects reported whether or not they saw the flashes.

### General information

#### Publications

All of the technology developed by the Roorda lab has been described in peer reviewed publications. Key publications include:

* [AOSLO design](https://www.osapublishing.org/oe/abstract.cfm?URI=OPEX-10-9-405)
* [Stimulus delivery](http://roorda.vision.berkeley.edu/Pubs/Poonja_2005.pdf)
* [High-res eye tracking](https://www.osapublishing.org/oe/abstract.cfm?uri=oe-15-21-13731)
* [Hardware design](https://www.osapublishing.org/oe/abstract.cfm?uri=oe-18-17-17841)
* [Correcting chromatic aberration](https://www.osapublishing.org/boe/abstract.cfm?uri=boe-3-9-2066)
* [Single cone psychophysics](http://roorda.vision.berkeley.edu/Pubs/Harmening_JNeuro_2014.pdf)

#### Versions, releases

Major changes will be offered through [releases](https://github.com/RoordaLab/AOMcontrol/releases), which can be downloaded without needing to install or understand git. The current release is a beta version. Users are encouraged to test their code with this version and report any bugs that can be fixed in the upcoming full release.

#### Platform independence

AOMcontrol was written for a Windows based system with custom hardware. The code has been modified so that it will now run in offline mode (not connected to an AOSLO) on any system (Windows, Mac or Linux).

#### Issue tracking

Issues, bugs and feature requests should be logged in the [Issues tab](https://github.com/RoordaLab/AOMcontrol/issues).

#### Contributing

Those wishing to make changes to the code should download the repository with git and submit a [pull request](https://help.github.com/articles/about-pull-requests/).
