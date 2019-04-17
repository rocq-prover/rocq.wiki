You can install Coq and CoqIDE either as a package or by compiling it from sources.

## Installation from packages

[![latest packaged version(s)](https://repology.org/badge/latest-versions/coq.svg)](https://repology.org/metapackage/coq/versions)

![Arch package](https://repology.org/badge/version-for-repo/arch/coq.svg) \
![Debian testing package](https://repology.org/badge/version-for-repo/debian_testing/coq.svg)
![Debian stable package](https://repology.org/badge/version-for-repo/debian_stable/coq.svg) \
![Manjaro testing package](https://repology.org/badge/version-for-repo/manjaro_testing/coq.svg)
![Manjaro stable package](https://repology.org/badge/version-for-repo/manjaro_stable/coq.svg) \
![nixpkgs unstable package](https://repology.org/badge/version-for-repo/nix_unstable/coq.svg)
![nixpkgs stable package](https://repology.org/badge/version-for-repo/nix_stable/coq.svg)

Depending on your distribution, your package manager may include an up-to-date Coq package, or a very outdated one.
In any case, you can resort to opam (<https://coq.inria.fr/opam-using.html>) or [[Nix]] to get the latest stable version (or even the development version).

To check that the installation is successful, run the command `coqc -v`.

To check that CoqIDE is correctly installed, run the command:

```
coqide &
```
You may want to change the default [key bindings for CoqIDE](Configuration%20of%20CoqIDE).

To install Proof-General, refer to the [official Proof-General website](https://proofgeneral.github.io/#quick-installation-instructions).

## Installation from sources

This is documented in [`INSTALL`](https://github.com/coq/coq/blob/master/INSTALL).

NOTE: On Ubuntu 18.04, these commands install the required libraries:
```
sudo apt-get install build-essential   # gcc and more
sudo apt-get install ocaml

# only for Coq <8.10
sudo apt-get install camlp5

# needed for coqide (Coq <8.10)
sudo apt-get install liblablgtk2-ocaml
sudo apt-get install liblablgtk2-ocaml-dev
sudo apt-get install libgtk2.0
sudo apt-get install liblablgtk-extras-ocaml-dev
sudo apt-get install libcanberra-gtk-dev

# needed for coqide (Coq >=8.10) (NB cairo might not be packaged at the right version, needs testing)
sudo apt-get install liblablgtksourceview3-ocaml-dev libcairo-ocaml-dev
```
