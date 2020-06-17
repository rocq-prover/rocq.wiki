This page briefly describes how to get a signed package for mac OS from an unsigned one
(e.g., the DMG artifact built by the CI process).

# Overview

The signature is performed on a macOS system run on Apple hardware operated by a human being.
The signature is derived from a certificate that is held encrypted (aka password-protected) on a VM (referred to as “the VM” in the rest of this document).
The VM is part of the Inria-CI infrastructure.

# Prerequisites

Get the credentials:

  - the Inria-CI password (see: <https://inria-ci.gitlabpages.inria.fr/doc/page/slaves_access_tutorial/#basics>)
  - the Unix password to log in the VM
  - the password of the certificate
  
Make sure to have (SSH) access to the Inria-CI virtual machines (the two following lines are recommended to appear in `~/.ssh/config`, where `<INRIACI-UID>` is the Uid — not the user name — for Inria-CI):

    Host *.ci
    ProxyCommand ssh <INRIACI-UID>@ci-ssh.inria.fr "/usr/bin/nc `basename %h .ci` %p"
    
Get a VNC client. These instructions should work for TigerVNC version 1.10.1.

Check that the coq-osx1 slave is running at https://ci.inria.fr/project/coq/slaves, otherwise start it.

# Log into the VM

Create a SSH tunnel for the port 5900 (caveat: the Inria-CI documentation says to use the ports 3380 and 3389; these are for RDP, not VNC):

    ssh -vvvv <INRIACI-UID>@ci-ssh.inria.fr -L 5900:coq-osx1:5900
    
Run `vncviewer localhost` and give the Inria-CI password. Log in the “ci” user account. Triple-check the keyboard layout. (ppedrot: I had to use the US keyboard layout for the login to work.)

The following instructions may be run either from a terminal through the VNC client or — at your convenience — through a SSH shell. However, the signing procedure requires a graphical client to be open.

# Getting ready

Get the stuff to sign from a trusted source.

On the VM, in the `~/coq/` directory, there is a file `prepare.sh`.

Fix the definition of the `SRCURL` variable in `prepare.sh` and source this file: `. prepare.sh`. This will define a few useful commands.

Run `coq_download`: this will download the sources of Coq according to the `SRCURL` variable (as updated above), unpack them and change the working directory.

Create a `bin` directory and move the application to sign in there (e.g., `mkdir bin; mv ~/CoqIDE_8.11.1.app/ bin/`).

# Sign

Define the `MACOS_CERTIFICATE_PASSWORD` environment variable to hold the password of the signing certificate: `export MACOS_CERTIFICATE_PASSWORD="…"`

Run `coq_sign`.

Warning: if something goes wrong during this step, the machine will be in a broken state. Please clean it carefully: reset the default keychain to its initial value (`security default-keychain -s "login.keychain"`) and remove the temporary keychain (`security delete-keychain macos-build.keychain`).

# Create the final artifact with the signed app in it

Run `coq_post_bundle`: this takes some time and leaves the final result in the `./_build` directory.

Move the result to somewhere convenient: `mv _build/*dmg ~/`.

Check the result (open the DMG, install CoqIDE, run it…).
The signature can be checked with: `codesign -dv --verbose=4 /Applications/CoqIDE_….app/`.

Exfilter the result (e.g. using `scp` from outside the VM).

# Clean

Log out from the VM, close the SSH tunnel, etc.

Log again into the VM and make sure that the `~/.bash_history` file does not contain sensitive data…
