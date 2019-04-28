Installation from Chocolatey
--------------------------

[![Chocolatey package](https://repology.org/badge/version-for-repo/chocolatey/coq.svg)](https://chocolatey.org/packages/Coq)

With [Chocolatey](https://chocolatey.org), a package manager for Windows, Coq and CoqIDE can be installed as follows:

```
chocolatey install coq -y
```

Internally, the Chocolatey package will defer installation to the binaries from the GitHub release page. Hence, the information below also applies to the Chocolatey package.

Installation from binaries (GitHub releases)
--------------------------

A binary installer for Windows is available at https://github.com/coq/coq/releases/latest.

The installer also includes precompiled .vo files for the standard library. Since version 8.8, this installer also includes the possibility to install additional Coq packages. The installers for 8.8.2 and later includes these packages:

> aactactics, bignums, compcert, coquelicot, equations, extlib, ltac2, mathcomp, menhir, menhirlib, mtac2, quickchick, vst

If your favorite package is missing or you want a package you maintain to be included, please create an issue.

Installation from sources
-------------------------

It is far from an easy task to compile Coq on Windows. Effort is currently under way to make it easier (see [#7157](https://github.com/coq/coq/issues/7157)).

Installation of Coq in a virtualized Linux
------------------------------------------

Some features of Coq are not yet supported under Windows. This includes the native compiler and parallel proof processing in CoqIDE. If you want to take advantage of these features, you are advised to install GNU/Linux in a virtual machine and run CoqIDE from there.

1.  Install VirtualBox for Windows (open source edition).
2.  Allocate a virtual hard disk in VirtualBox (at least 4 GB).
3.  Install Ubuntu inside VirtualBox (there are many tutorials on the internet explaining this).
4.  Run the virtualized Ubuntu.
5.  From the virtualized Ubuntu, find the menu "Install Guest Additions" for smooth integration of keyboard and mouse.
6.  Activate either "Full-screen Mode" or "Seamless Mode" for obtaining a larger display.
7.  Install Coq following the [Installation of Coq on Linux](Installation%20of%20Coq%20on%20Linux) tutorial.

