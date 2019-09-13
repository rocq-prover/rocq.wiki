Installation alternatives
-------------------------

There are two alternatives for installing Coq on Windows:

The simplest is to install the Windows binary directly.

Alternatively, you can run a version of Linux on top of Windows and install Coq inside that environment.  Linux can be installed as a virtual machine in Windows or under WSL (Windows Subsystem for Linux).  A Linux setup may be preferable if you already use one of those environments.

You should consider whether you will want to use OPAM.  The OPAM package manager makes a large number of Coq-related packages available for download.  It will automatically download the dependencies of packages you request.  In most cases beginners won’t need OPAM or additional packages.  OPAM works fine in the Linux setup.  While OPAM is available under Windows, where it relies on the Cygwin package to provide Linux commands, the current 2.x version of OPAM is almost unusable on Windows because of a Cygwin bug.  (https://github.com/ocaml/opam/issues/3785 is an example of the issues.)  If you want to use OPAM then a Linux setup may be easier for you.

WSL provides code that emulates most but not all Linux system calls and features.  In contrast, a Linux virtual machine runs the Linux kernel, so it should be closer in behavior to running Linux standalone (i.e. without Windows).  Running the virtual machine may require more resources than WSL, such as reserving part of DRAM for the virtual machine and sufficient disk space for a complete Linux installation.

Some features of Coq are not yet supported under Windows that should work under a Linux setup. This includes the native compiler and parallel proof processing in CoqIDE.

The most common interfaces to Coq are CoqIDE or emacs with ProofGeneral.  With a Linux setup, you’ll need to use X-Windows to use these.

Compiling Coq from source code on Windows is somewhat complex and not recommended for beginners.  (OPAM, by the way, generally downloads source code for packages and compiles it as part of the package installation process.)  If you want to modify Coq, you will be much happier with a Linux setup.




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

Some features of Coq are not yet supported under Windows. This includes the native compiler and parallel proof processing in CoqIDE. If you want to take advantage of these features, you are advised to install GNU/Linux in a virtual machine and run CoqIDE from there. Alternatively, you may also try the more recent solution of using Coq under WSL (Windows subsystem for Linux), as described in the next section.

1.  Install VirtualBox for Windows (open source edition).
2.  Allocate a virtual hard disk in VirtualBox (at least 4 GB).
3.  Install Ubuntu inside VirtualBox (there are many tutorials on the internet explaining this).
4.  Run the virtualized Ubuntu.
5.  From the virtualized Ubuntu, find the menu "Install Guest Additions" for smooth integration of keyboard and mouse.
6.  Activate either "Full-screen Mode" or "Seamless Mode" for obtaining a larger display.
7.  Install Coq following the [Installation of Coq on Linux](Installation%20of%20Coq%20on%20Linux) tutorial.

Installation of Coq in WSL + (VcXsrv or wsl-alias)
--------------------------------------------------

The *Windows Subsystem for Linux* approach is not the officially supported method, and as such, you should be ready to jump through hoops if this is the approach you choose.

1. Enable WSL and install a Linux distribution (e.g., Ubuntu or Debian) from the [official WSL page](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
1. Open a WSL terminal and make sure that you are logged in as a regular Linux user (**i.e., not root**).
1. Install OPAM's dependencies, e.g. for Ubuntu/Debian:
    ```
    sudo apt-get update
    sudo apt-get install aspcud bubblewrap build-essential curl git m4 tar unzip
    ```
1. Install OPAM 2.0 in WSL, using for instance the [official installation script](https://github.com/ocaml/opam/raw/master/shell/install.sh).
1. Configure OPAM **using the `--disable-sandboxing` flag**:
    ```
    opam init --disable-sandboxing --auto-setup --yes --compiler=ocaml-base-compiler.4.05.0
    eval $(opam env)
    ```
1. Install Coq in WSL using OPAM.

You now have four different strategies to setup a prover front-end such as CoqIDE or Emacs+[ProofGeneral](https://proofgeneral.github.io/#quick-installation-instructions):

* (A) **Install CoqIDE in WSL + some X server for Windows**:
    * Beforehand, install the required Linux package(s) for the GTK library mentioned in [Installation of Coq on Linux](https://github.com/coq/coq/wiki/Installation%20of%20Coq%20on%20Linux#installation-from-sources).
    * Install a Windows port of X server, such as [VcXsrv](https://sourceforge.net/projects/vcxsrv/).
    * Run CoqIDE from WSL after properly setting the `DISPLAY` variable (`DISPLAY=:0 coqide &`).
* (B) **Install a graphical Emacs in WSL + some X server for Windows**:
    * Install GNU Emacs (`sudo apt-get install emacs25`) and ProofGeneral.
    * Install a Windows port of X server such as [VcXsrv](https://sourceforge.net/projects/vcxsrv/).
    * Run Emacs from WSL after properly setting the `DISPLAY` variable (`DISPLAY=:0 emacs &`).
* (C) **Install some TTY-only Emacs in WSL** (no X server required):
    * This more lightweight solution just amounts to: `sudo apt-get install emacs25-nox`
* (D) **Install a (native) graphical Emacs in Windows** (no X server required):
    * For instance, use Vincent Goulet's [Emacs 26 installer](https://vigou3.gitlab.io/emacs-modified-windows/).
    * To handle Windows/WSL path translations, install [wsl-alias](https://github.com/leongrdic/wsl-alias) in WSL.
    * Add this pattern to your *Windows PATH*: `%userprofile%\wsl-alias`
    * Open a Windows terminal (**e.g., `cmd.exe`, but not WSL**) and type the following commands:
        ```
        b wsl-alias add opam opam
        b wsl-alias add ocaml "opam exec -- ocaml"
        b wsl-alias add ocamlc "opam exec -- ocamlc"
        b wsl-alias add ocamlmerlin "opam exec -- ocamlmerlin"
        b wsl-alias add coqtop "opam exec -- coqtop"
        b wsl-alias add coqc "opam exec -- coqc"
        b wsl-alias add coqidetop "opam exec -- coqidetop"
        b wsl-alias list  # to proofread the list
        b                 # with no argument, to enter in WSL mode again
        ```
    * You should now be in the folder `/mnt/c/Users/YOURLOGIN` (Windows personal folder).
    * If you already have a working Emacs configuration (an example is available [here](https://github.com/erikmd/tapfa-init-win64.el/blob/master/.emacs)), put your `.emacs` file in this folder, then launch Emacs from Windows icon.