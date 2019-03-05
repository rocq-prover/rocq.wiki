You can install Coq and CoqIDE either as a package or by compiling it from sources.

## Installation of Coq

[![latest packaged version(s)](https://repology.org/badge/latest-versions/coq.svg)](https://repology.org/metapackage/coq/versions)

![Homebrew package](https://repology.org/badge/version-for-repo/homebrew/coq.svg) \
![MacPorts package](https://repology.org/badge/version-for-repo/macports/coq.svg) \
![nixpkgs unstable package](https://repology.org/badge/version-for-repo/nix_unstable/coq.svg)
![nixpkgs stable package](https://repology.org/badge/version-for-repo/nix_stable/coq.svg)

You can install Coq with Homebrew by simply running

```
brew install coq
```

or using MacPorts by running

```
sudo port install coq
```

or using the [[Nix]] package manager running

```
nix-env -iA nixpkgs.coq
```

or using the opam package manager: see <https://coq.inria.fr/opam-using.html>.

You can check that your installation was successful by running `coqc -v`.

## Installation of CoqIDE

Go to <https://github.com/coq/coq/releases/latest> to download the latest stable Coq installer for macOS.
It includes CoqIDE.

This installer is also available through `brew cask`.

The Nix package mentioned above also includes CoqIDE by default.
As for opam, it can be used to build CoqIDE, as long as you can install the build dependencies first.