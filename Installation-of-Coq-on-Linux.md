You can install Coq and CoqIDE either as a package or by compiling it from sources.

## Installation from packages

[![latest packaged version(s)](https://repology.org/badge/latest-versions/coq.svg)](https://repology.org/metapackage/coq/versions)

![Arch package](https://repology.org/badge/version-for-repo/arch/coq.svg) \
![Debian testing package](https://repology.org/badge/version-for-repo/debian_testing/coq.svg)
![Debian stable package](https://repology.org/badge/version-for-repo/debian_stable/coq.svg) \
![Fedora Rawhide package](https://repology.org/badge/version-for-repo/fedora_rawhide/coq.svg) \
![Gentoo package](https://repology.org/badge/version-for-repo/gentoo/coq.svg) \
![Manjaro testing package](https://repology.org/badge/version-for-repo/manjaro_testing/coq.svg)
![Manjaro stable package](https://repology.org/badge/version-for-repo/manjaro_stable/coq.svg) \
![nixpkgs unstable package](https://repology.org/badge/version-for-repo/nix_unstable/coq.svg)
![nixpkgs stable package](https://repology.org/badge/version-for-repo/nix_stable/coq.svg) \
![openSUSE Tumbleweed package](https://repology.org/badge/version-for-repo/opensuse_tumbleweed/coq.svg)

Depending on your distribution, your package manager may include an up-to-date Coq package, or a very outdated one.
In any case, you can resort to opam (<https://coq.inria.fr/opam-using.html>) or [[Nix]] to get the latest stable version (or even the development version).

To check that the installation is successful, run the command `coqc -v`.

To check that CoqIDE is correctly installed, run the command:

```
coqide &
```
You may want to change the default [key bindings for CoqIDE](Configuration%20of%20CoqIDE).

To install Proof-General, refer to the [official Proof-General website](https://proofgeneral.github.io/#quick-installation-instructions).

## Installation from OPAM

This section gives instructions on how to install Coq using
OPAM. If you haven't done it already, start by initializing
OPAM using:

```
opam init
eval $(opam env)
```

Add this Coq repository for releases:

```
opam repo add coq-released https://coq.inria.fr/opam/released
```

Or this one for the development version:

```
opam repo add coq-core-dev https://coq.inria.fr/opam/core-dev
```



You can then install Coq using the default OCaml compiler,
or an optimized version (flambda).

### Using the default OCaml compiler

Create a new switch for the OCaml compiler:

```
opam switch create 4.07.1
eval $(opam env)
```

Install Coq:

```
opam install coq
```

### Using the OCaml compiler with flambda optimizations

Create a new switch for the OCaml compiler:

```
opam switch create 4.07.1+flambda
eval $(opam env)
```

Then, add the correct options to compile Coq using flambda optimizations.

```
opam pin edit coq
```

After answering a question about pinning, this starts a text
editor. In the `build` section, add the following line:

```
"-flambda-opts" "-O3 -unbox-closures"
```

Save and close the file. You might get errors and warnings
that you can ignore. The installation process of Coq then
starts. If it doesn't, you can start it manually by writing:

```
opam install coq
```

## Installation from sources

This is documented in [`INSTALL.md`](https://github.com/coq/coq/blob/master/INSTALL.md).

NOTE: On Ubuntu 18.04, these commands install the required libraries:
```
sudo apt-get install build-essential   # gcc and more
sudo apt-get install ocaml

# only for Coq < 8.10
sudo apt-get install camlp5
```                                                                                        
Still on Ubuntu 18.04, for CoqIDE < 8.10, lablgtk2 is also needed:                                                 
```                                                                                        
sudo apt-get install liblablgtk2-ocaml                                                     
sudo apt-get install liblablgtk2-ocaml-dev                                                 
sudo apt-get install libgtk2.0                                                             
sudo apt-get install liblablgtk-extras-ocaml-dev                                           
sudo apt-get install libcanberra-gtk-dev                                                   
```
For CoqIDE ≥ 8.10, lablgtk3 is needed which can be installed via opam:
```
# To first install gtk3 and gtksourceview3
sudo apt-get install libgtksourceview-3.0-dev

# To install/setup opam
sudo add-apt-repository ppa:avsm/ppa
sudo apt update
sudo apt install opam
opam init
opam switch create 4.05.0     # Use 4.05.0 or later version of OCaml

# To install lablgtk3
opam install ocamlfind lablgtk3 lablgtk3-sourceview3
eval $(opam env)    # If bash, otherwise, see what opam recommends
```
Compilation from the coq source repository should then work.